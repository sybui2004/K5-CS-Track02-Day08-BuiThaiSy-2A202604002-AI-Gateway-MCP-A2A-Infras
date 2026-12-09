# Bài tập Agent Runtime — R1, R2, R3

Liên hệ slide **Durable execution** và **Bẫy LangGraph interrupt**; code mẫu
[`04-platform/4e-durable-runtime`](../../04-platform/4e-durable-runtime)
(`idempotency_demo.py`, `langgraph_interrupt.py`).

Ba bài đi theo một mạch:

```
R1  Tự viết durable execution: ghi journal từng bước, crash thì replay
     └─ kẽ hở: chết SAU khi gọi API, TRƯỚC khi ghi journal → gọi API lần hai
R2  Đóng kẽ hở bằng idempotency ledger: ghi ý định trước, đối soát khi retry
R3  Áp dụng với LangGraph: interrupt() chờ người duyệt, checkpoint SQLite, side effect đúng một lần
```

Trong mọi bài, "restart" được mô phỏng bằng cách mở **object mới trên cùng file SQLite**:
những gì chỉ nằm trong RAM sẽ mất, những gì đã ghi xuống DB thì còn.

---

## R1 — Tự viết durable execution (15 điểm)

**File:** `r1-durable-journal/durable.py` · **Tự chấm:** `cd r1-durable-journal && pytest -v`

Đây là ý tưởng cốt lõi bên dưới Temporal, Restate, DBOS. Workflow mẫu `order_workflow` đã viết sẵn:

```python
placed_at   = run.now()
reservation = run.step("reserve_stock",   services.reserve_stock,   order_id)
payment     = run.step("charge_card",     services.charge_card,     order_id)
shipment    = run.step("create_shipment", services.create_shipment, order_id)
```

| TODO | Yêu cầu |
|---|---|
| R1.1 `__init__` | tạo bảng journal nếu chưa có — khoá `(run_id, seq)` |
| R1.2 `step(name, fn, *args)` | bước thứ `seq` **đã có** trong journal: tên khớp → trả kết quả đã lưu, **không gọi `fn`**; tên khác → `NonDeterminismError`. **Chưa có**: gọi `fn`; lỗi → để lỗi bay ra, **không ghi gì**; thành công → ghi JSON, commit, trả về |
| R1.3 `now()` | thời điểm hiện tại, nhưng **đi qua journal** — replay ra đúng giá trị cũ |
| R1.4 `history()` | danh sách `(seq, name)` của run |

Lưu ý: giá trị trả về lần đầu phải **giống hệt** lúc replay (tuple `(1, 2)` qua JSON thành `[1, 2]` — cả hai lần đều phải là `[1, 2]`).

Chạy tay sau khi làm xong: `python durable.py` (mô phỏng crash ở bước `create_shipment` rồi chạy lại).

**Câu hỏi thảo luận**
1. Vì sao code workflow không được gọi `time.time()`, `random()` hay đọc DB trực tiếp mà phải đi qua `step`?
2. Bạn deploy bản mới đổi thứ tự hai bước trong lúc còn run cũ đang dở. Chuyện gì xảy ra? Temporal xử lý bằng cách nào (gợi ý: workflow versioning / patching)?
3. Chỉ ra chính xác thời điểm crash khiến `charge_card` bị gọi **hai lần** dù đã có journal.

**Trả lời**
1. Khi replay, workflow chạy lại từ đầu và phải đi đúng đường cũ. Những lời gọi không tất định (`time.time()`, `random()`, đọc DB) cho giá trị khác lần trước, dẫn tới rẽ nhánh khác, tên bước lệch (`NonDeterminismError`) hoặc dùng dữ liệu khác với dữ liệu đã dùng cho các bước trước. Đi qua `step` thì kết quả lần đầu được ghi vào journal, replay trả lại đúng giá trị cũ, nên workflow là hàm tất định của journal.
2. Run cũ đang dở có journal theo thứ tự cũ (`seq 0 = reserve_stock, seq 1 = charge_card…`). Code mới đổi thứ tự nên ở `seq` đó tên bước không khớp → `NonDeterminismError`, run cũ kẹt/lỗi (tệ hơn: nếu tên trùng thì dùng nhầm kết quả). Temporal xử lý bằng workflow versioning / patching (`workflow.patched("id")`, hoặc Worker Versioning): code mới giữ nhánh cũ cho run đã bắt đầu trước thời điểm patch và dùng nhánh mới cho run mới, hoặc run cũ được ghim vào build cũ cho tới khi hoàn tất.
3. Crash **sau khi API `charge_card` đã trả về thành công (tiền đã bị trừ) và trước khi `step` ghi/commit dòng journal**. Journal không có bản ghi của bước đó, nên khi chạy lại `seq` này "chưa có" và `charge_card` bị gọi lần hai. Đây là kẽ hở at-least-once; R2 đóng nó bằng idempotency key + ledger.

---

## R2 — Idempotency ledger & đối soát (15 điểm)

**File:** `r2-idempotency-ledger/ledger.py` · **Tự chấm:** `cd r2-idempotency-ledger && pytest -v`

`PaymentAPI` (đã viết sẵn) giống Stripe: nhớ idempotency key **24 giờ**, có `find_by_reference(key)` để đối soát.

| TODO | Yêu cầu |
|---|---|
| R2.1 `make_key(workflow_id, step)` | **tất định** — retry ra đúng key cũ; khác bước / khác workflow → khác key |
| R2.2–R2.5 `Ledger` | bảng `ledger(key, payload, status, result)` trong SQLite; `get`, `put_pending`, `mark_done` |
| R2.6 `issue_refund_once(...)` | hoàn tiền **đúng một lần** cho mỗi key, theo bảng dưới |

| Ledger đang có | Làm gì |
|---|---|
| chưa có key | `put_pending` (**trước** khi gọi API) → `api.refund(..., idempotency_key=key)` → `mark_done` |
| key có, payload khác | `IdempotencyConflict`, không gọi API |
| `done` | trả `result` đã lưu, không gọi API |
| `pending` (lần trước chết giữa chừng) | `find_by_reference(key)`: thấy → `mark_done` + trả về; không thấy → gọi API rồi `mark_done` |

Test mô phỏng: worker chết **sau** khi API đã hoàn tiền rồi retry sau 3 ngày (API đã quên key);
mạng lỗi **trước** khi gọi API; mở lại ledger từ file như process mới.

**Câu hỏi thảo luận**
1. Vì sao phải ghi `pending` **trước** khi gọi API? Nếu ghi sau thì crash ở đâu làm hỏng?
2. API của đối tác không có `find_by_reference`. Bạn còn cách nào để đối soát?
3. Vì sao "cùng key, khác số tiền" phải là lỗi chứ không lặng lẽ trả kết quả cũ?

**Trả lời**
1. Ghi `pending` ghi lại **ý định** trước khi có tác dụng phụ. Nếu ghi sau thì crash giữa lúc API đã hoàn tiền và lúc ghi ledger sẽ không để lại dấu vết nào: retry thấy "chưa có key", gọi API lần nữa, và nếu API đã quên key (sau 24h) thì khách bị hoàn hai lần. Có `pending`, retry biết "lần trước có thể đã chạy" và phải đối soát (`find_by_reference`) trước khi gọi lại.
2. Các cách thay thế: (a) tự đối soát qua API tra cứu giao dịch theo mã tham chiếu/metadata (đặt `order_id`/key vào trường reference), hoặc liệt kê giao dịch trong khoảng thời gian rồi lọc; (b) nhận webhook/callback và đối chiếu bằng sao kê, báo cáo cuối ngày (batch reconciliation); (c) chuyển bước thành thao tác tự nhiên idempotent (set trạng thái thay vì cộng thêm); (d) nếu không đối soát được thì chọn an toàn: không tự retry, chuyển cho người duyệt thủ công; (e) hợp đồng với đối tác bổ sung idempotency key hoặc API tra cứu.
3. Cùng key nghĩa là "cùng một thao tác". Khác số tiền là dấu hiệu bug hoặc key bị tái sử dụng sai (đụng key giữa hai thao tác khác nhau). Trả lặng lẽ kết quả cũ sẽ báo "đã hoàn 5.000.000" trong khi người gọi muốn 8.000.000 mà không ai biết, lỗi bị che. Ném `IdempotencyConflict` làm lỗi lộ ra ngay; đây cũng là hành vi của Stripe (trả lỗi khi tham số khác với yêu cầu gốc).

---

## R3 — LangGraph: duyệt hoàn tiền qua restart (20 điểm)

**File:** `r3-langgraph-approval/approval_graph.py` · **Tự chấm:** `cd r3-langgraph-approval && pytest -v`

```
                       ┌── amount <= 0 ───────────────────────────► END  status "invalid"
  START ─► validate ───┼── amount <= THRESHOLD ─► refund ─────────► END  status "refunded"
                       └── lớn hơn ─► notify ─► approval ─┬ approve ─► refund
                                                          └ khác ────► reject ─► END  status "rejected"
```

| Yêu cầu | Chi tiết |
|---|---|
| Tên node | đúng `validate`, `notify`, `approval`, `refund`, `reject` (test kiểm tra `next == ("approval",)`) |
| `thread_config(user_id, handle)` | `{"configurable": {"thread_id": "<user_id>:<handle>"}}` — hai người cùng handle không đụng nhau |
| `approval` | `interrupt({"order_id": …, "amount": …})`; quyết định `"approve"` (không phân biệt hoa thường, bỏ khoảng trắng) → duyệt; còn lại → từ chối |
| Side effect | `notifier.send` và `payments.refund` chạy **đúng một lần** dù resume, restart |
| `refund` | gửi `idempotency_key = "<thread_id>:refund"` (lấy `thread_id` từ `config`) và trả `{"status": "refunded", "refund_id": …}` |

Nhớ bẫy trong `langgraph_interrupt.py`: khi resume, **node chứa `interrupt()` chạy lại từ đầu**.

Test mô phỏng restart bằng `SqliteSaver` mới trên cùng file DB, và một ca worker chết **ngay trong node `refund`**
sau khi API đã hoàn tiền — graph được chạy tiếp bằng `graph.invoke(None, config)`.

**Câu hỏi thảo luận**
1. Đặt `notifier.send` ngay trước `interrupt()` trong node `approval` thì test nào hỏng, vì sao?
2. Checkpoint của LangGraph lưu **sau** mỗi node. Vậy ai bảo vệ việc hoàn tiền khi worker chết giữa node `refund`?
3. So sánh cách R1 (journal theo bước) và LangGraph (checkpoint theo node) chia ranh giới "đã xong".

**Trả lời**
1. Test notify chỉ-một-lần sẽ hỏng (`notifier.send` gọi nhiều hơn một lần). Khi resume, LangGraph chạy lại node `approval` từ đầu để `interrupt()` trả về quyết định; mọi code trước `interrupt()` chạy lại, nên thông báo được gửi lần đầu (khi dừng chờ) và lần nữa (khi resume), có thể thêm lần nữa sau mỗi restart. Vì vậy `notify` được tách thành node riêng chạy và được checkpoint xong **trước** node `approval`.
2. Không ai trong LangGraph: checkpoint chỉ ghi khi node kết thúc. Node `refund` đã gọi API xong nhưng chết trước khi checkpoint thì khi chạy tiếp (`graph.invoke(None, config)`) node chạy lại. Chính **idempotency key** `"<thread_id>:refund"` gửi cho API bảo vệ: lần chạy lại dùng cùng key nên API trả kết quả cũ thay vì hoàn tiền lần hai (nếu cần bền hơn hết 24h thì thêm ledger/đối soát như R2).
3. R1: ranh giới là từng `step` (mỗi lời gọi bên ngoài được ghi ngay sau khi xong), mịn, nhiều dòng journal, nhưng vẫn có kẽ hở giữa "API xong" và "ghi journal". LangGraph: ranh giới là cả node (mọi thứ trong node là một đơn vị, checkpoint chỉ sau khi node xong), thô hơn: node nhiều side effect có thể chạy lại một nửa, và node có `interrupt()` chạy lại từ đầu. Hệ quả là trong LangGraph mỗi node nên chứa tối đa một side effect, hoặc dùng idempotency key; ở cả hai thì exactly-once thực chất = at-least-once + idempotency.
