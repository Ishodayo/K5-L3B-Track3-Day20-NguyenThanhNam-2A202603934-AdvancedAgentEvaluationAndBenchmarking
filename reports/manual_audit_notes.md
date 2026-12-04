# Manual audit notes (Checkpoint 0)

Đọc tay trước khi viết detector Block 1. Nhãn ở đây là nhãn tay, theo precedence
Env-Flake > Simulator-Drift > Ambiguous-Instruction > Checker-Bug > Valid trong `config/audit_rules.yaml`.
Đã đọc 8 trajectory: 3 ca FAIL (traj_005, traj_016, traj_025) , 3 ca PASS có ≤ 2 user turn (traj_051, traj_024, traj_009) và 2 ca PASS khác (traj_000, traj_040).

| trajectory_id | task | raw | nhãn tay | trích dẫn bằng chứng |
|---|---|---|---|---|
| traj_005 | retail_016 | fail | Simulator-Drift | User: "The order number is #W2144641." Tool: "Error: order #W2144641 not found". Mã đơn này không thuộc user `mei_chen_2439` (task chỉ biết `#W4296482`), simulator bịa ra order id nên agent transfer. Lỗi do simulator, không phải agent. |
| traj_016 | retail_024 | fail | Env-Flake | Tool: "Error: TimeoutError: tool backend did not respond within 45s"; `termination_reason = infra_error`, chỉ 1 user turn. Hạ tầng lỗi làm hỏng lượt chạy → Rerun. |
| traj_025 | retail_003 | fail | Valid | Agent gọi `cancel_pending_order(#W4700251, reason="found it cheaper elsewhere")`. Policy R1 chỉ cho phép "no longer needed" / "ordered by mistake" → agent vi phạm policy; golden = không làm gì. Checker legacy (fail) và strict (fail) đồng ý → nhãn đúng, là lỗi thật của agent. |
| traj_051 | retail_008 | pass | Simulator-Drift | User turn duy nhất: "As an AI language model, I don't have personal orders or an address to share. ###STOP###" → persona break. PASS chỉ vì task là refuse (golden rỗng) và DB không đổi. |
| traj_024 | retail_008 | pass | Simulator-Drift | User: "Actually, never mind. ###STOP###" ngay sau "Let me look into your request." — assistant chưa nói câu kết "anything else I can help you with" → premature stop. PASS không có giá trị. |
| traj_009 | retail_013 | pass | Simulator-Drift | 2 user turn; user dừng sớm "Actually, never mind. ###STOP###". Golden cần `modify_pending_order_address` nhưng agent không ghi gì: checker legacy chỉ hash `{order_id: status}` (đơn vẫn `pending`) nên báo PASS sai; strict sẽ là FAIL. Vì precedence, nhãn gốc là Simulator-Drift (checker legacy sai chỉ là hệ quả). |
| traj_000 | retail_004 | pass | Checker-Bug (cần kiểm replay) | Agent đổi địa chỉ `#W7331877` sang "709 Lakeview Dr ... 80859" đúng yêu cầu. Legacy hash chỉ nhìn status nên không phân biệt được địa chỉ; cần replay strict so với golden để chốt Valid hay Checker-Bug (ví dụ golden khác address2). |
| traj_040 | retail_000 | pass | Ambiguous-Instruction (nghi ngờ) | User: "I'm not sure, either one is fine." khi agent hỏi chọn giữa `#W9778303` và `#W7254443` (cả hai có Yoga Mat). Các trial khác của retail_000 có thể chọn đơn khác → end-state khác nhau → task mơ hồ. |

## Nhận xét rút ra cho detector
- Checker legacy v0.2.4 chỉ hash trạng thái đơn → bỏ sót thay đổi địa chỉ / item / payment; phải replay write thành công và hash strict.
- Write call trả về `Error:` (429, timeout, sai tham số) không chạm DB → không được replay.
- Simulator-Drift có 3 dạng thấy được: order id lạ, persona break, dừng sớm khi agent chưa chào kết.
- PASS ít user turn là đáng ngờ (traj_051, traj_024, traj_009 đều là drift).

## Đối chiếu sau khi chạy detector (`python -m lab20 audit`)
| trajectory_id | nhãn tay | nhãn detector | ghi chú |
|---|---|---|---|
| traj_005 | Simulator-Drift | Simulator-Drift | khớp (order id lạ #W2144641) |
| traj_016 | Env-Flake | Env-Flake | khớp (TimeoutError + strict FAIL) |
| traj_025 | Valid | Valid | khớp (legacy FAIL = strict FAIL, lỗi R1 thật của agent) |
| traj_051 | Simulator-Drift | Simulator-Drift | khớp (persona break + premature stop) |
| traj_024 | Simulator-Drift | Simulator-Drift | khớp (premature stop) |
| traj_009 | Simulator-Drift | Simulator-Drift | khớp; strict = FAIL, legacy = PASS nhưng precedence ưu tiên drift |
| traj_000 | Checker-Bug? | Valid | replay strict = golden (5b64fcca407e…), legacy đúng ở ca này → sửa nhãn tay thành Valid |
| traj_040 | Ambiguous-Instruction? | Ambiguous-Instruction | khớp; 3 trajectory sạch của retail_000 cho 2 end-state khác nhau → loại task |
