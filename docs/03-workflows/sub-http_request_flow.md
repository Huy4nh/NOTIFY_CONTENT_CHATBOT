# sub-http_request_flow

## Mục đích
Xử lý các tình huống cần chờ tin nhắn tiếp theo từ user (feedback sau khi bấm Edit, /continue...). Ghi feedback vào sheet queue phù hợp.

## Trigger
Execute Workflow Trigger.

## Input / Output (mức dữ liệu)
**Input chính:** message/callback_query + id item đang chờ.  
**Output chính:** Update `waiting list`/`waiting list daily`/`waiting edit daily`, xoá message feedback, update `error` khi cần.

## Phụ thuộc
- Google Sheets OAuth2
- Telegram credential
- HTTP Request tới webhook-waiting service

## Luồng xử lý (high-level)
1) Xác định sheet queue theo context (direct/daily/edit daily).  
2) Nếu feedback:
   - appendOrUpdate (id, feedback, mess_id)
   - delete message feedback của user
3) Nếu `/continue`: điều phối hiển thị batch tiếp theo.
4) Nếu lỗi: ghi `error` (feature/detail) để debug.


## Ghi chú vận hành
Đây là workflow nhạy cảm với thay đổi callback_data và schema của các sheet queue.
