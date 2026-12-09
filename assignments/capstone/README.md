# Bài tổng hợp (cộng 20 điểm) — Agent hoàn tiền A2A sống qua restart

**File:** `durable_refund_agent.py` · **Tự chấm:** `pytest -v` (trong thư mục này)

Nên làm sau A2 và R2.

## Bối cảnh

Agent hoàn tiền của demo [`04-platform/4d-a2a/refund_agent.py`](../../04-platform/4d-a2a/refund_agent.py)
chạy tốt — cho tới khi process bị restart (deploy, autoscale, OOM) trong lúc một khoản lớn đang chờ duyệt:

1. `InMemoryTaskStore` mất sạch → người duyệt gửi `approve` vào task cũ: **TaskNotFoundError**
2. `PENDING` (dict trong RAM) mất → kể cả còn task, agent cũng quên đơn nào, bao nhiêu tiền
3. `issue_refund` không có idempotency key → nếu bước hoàn tiền bị chạy lại, khách được hoàn hai lần

Code nghiệp vụ trong `durable_refund_agent.py` đã có sẵn. Việc của bạn là làm nó **bền**:

| TODO | Yêu cầu |
|---|---|
| C1 `open_task_store(db_path)` | `DatabaseTaskStore` trên SQLite: `create_async_engine(f"sqlite+aiosqlite:///{db_path}")`, trả `(store, engine)` |
| C2 `PendingApprovals` | bảng `pending_approvals(task_id, order_id, amount)` trong cùng file DB; `add`, `get`, `remove` |
| C3 `_issue_refund` | `payments.refund(order_id, amount, idempotency_key=f"{task_id}:issue_refund")` |

## Test kiểm tra gì

Mỗi `with agent_process(world)` trong test là **một process agent**: module được nạp lại (mọi biến toàn cục mất),
app mới mở lại **cùng file DB** trên **cùng cổng**. Chỉ API thanh toán (thế giới bên ngoài) sống qua restart.

| Test | Kịch bản |
|---|---|
| `test_small_refund` | khoản nhỏ hoàn ngay, đúng idempotency key |
| `test_task_survives_restart` | restart xong, `get_task` vẫn thấy task đang `INPUT_REQUIRED` |
| `test_approve_after_restart` | gửi yêu cầu → restart → `approve` → `COMPLETED`, hoàn đúng đơn, đúng tiền, một lần |
| `test_reject_after_two_restarts` | restart hai lần rồi `reject` → `REJECTED`, không hoàn |
| `test_second_approve_is_refused_and_does_not_pay_twice` | `approve` lần hai sau restart bị SDK từ chối, không hoàn thêm |
| `test_parallel_approvals_are_kept_apart` | hai khoản chờ duyệt song song, duyệt một, từ chối một |

Chạy tay: `python durable_refund_agent.py` (cổng 9301, DB `refund_agent.db`), tắt bằng Ctrl+C rồi chạy lại —
file DB vẫn còn (đã có trong `.gitignore`).

## Câu hỏi thảo luận

1. Sau bài này agent đã sống qua restart. Nó đã chạy được **2 replica** sau load balancer chưa? Còn thiếu gì?
2. Trạng thái chờ duyệt đang nằm ở hai nơi (task store của A2A và bảng `pending_approvals`). Có cách nào chỉ dùng một nơi? Đánh đổi là gì?
3. Nếu bên trong agent là một graph LangGraph (R3), bạn nối `task_id` của A2A với `thread_id` của LangGraph thế nào?

### Trả lời

1. Chưa. Còn thiếu:
   - **Kho dùng chung**: SQLite là file cục bộ của một node; hai replica cần DB chia sẻ (Postgres...) cho cả task store lẫn `pending_approvals`.
   - **Tranh chấp**: hai replica cùng nhận `approve` cho một task có thể cùng hoàn tiền. Cần khoá/CAS khi chuyển trạng thái, hoặc dựa hoàn toàn vào idempotency key (đã có nhưng cần ledger/đối soát như R2 vì API chỉ nhớ key 24h).
   - **Trạng thái trong RAM còn lại**: các lượt đang thực thi (`execute` chạy dở trên replica chết), hàng đợi sự kiện/streaming không được chuyển sang replica khác; cần cơ chế nhận lại task mồ côi (lease/heartbeat).
   - **Agent Card/URL**: card trỏ tới URL của load balancer, không phải của từng replica; health check và graceful shutdown để deploy không cắt giữa chừng.
2. Có thể, bằng cách chỉ giữ ở task store: lưu `order_id`/`amount` vào metadata của task (hoặc trong tin nhắn trạng thái `INPUT_REQUIRED`) rồi đọc lại khi nhận `approve`. Lợi: một nguồn sự thật, không lệch trạng thái giữa hai nơi, không phải ghi hai bảng nhất quán. Đánh đổi: trộn dữ liệu nghiệp vụ vào lược đồ/định dạng của SDK (phụ thuộc phiên bản SDK, khó truy vấn "mọi khoản đang chờ duyệt", khó báo cáo và dọn dẹp), còn bảng riêng cho phép index, query, kiểm toán và độc lập với cách SDK serialize. Ngược lại, giữ hai nơi cần ghi cùng transaction hoặc chấp nhận có thể lệch (có task mà không có pending, hoặc ngược lại), nên cần đối soát.
3. Dùng ánh xạ tất định, không cần bảng tra: `thread_id = task.id` (hoặc `f"{tenant}:{task.id}"` để khỏi đụng giữa các bên, giống `thread_config` ở R3). Lượt đầu tạo graph chạy tới `interrupt()` thì task chuyển `INPUT_REQUIRED`; lượt `approve`/`reject` đến cùng `task.id` nên gọi `graph.invoke(Command(resume=quyết_định), config)` với `thread_id` đó. Checkpoint của LangGraph (SqliteSaver/Postgres) giữ trạng thái graph, task store của A2A giữ trạng thái giao thức, hai bên cùng khoá theo một id. Idempotency key khi hoàn tiền dùng chính `"<thread_id>:refund"` nên cũng trùng với `task.id`. Khi graph kết thúc thì map kết quả sang trạng thái A2A: `refunded` → `COMPLETED`, `rejected` → `REJECTED`, `invalid` → `FAILED`/`REJECTED` tuỳ ngữ nghĩa.
