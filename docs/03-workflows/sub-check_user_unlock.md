# sub-check_user_unlock

## Mục đích
Kiểm tra trạng thái user trong sheet `user`. Nếu user bị lock hoặc chưa activate sub-bot thì gửi hướng dẫn và chặn luồng.

## Trigger
Execute Workflow Trigger.

## Input / Output (mức dữ liệu)
**Input chính:** message.from.id hoặc callback_query.from.id.  
**Output chính:** Tin nhắn hướng dẫn + Stop and Error khi không đạt điều kiện; append user nếu chưa tồn tại.

## Phụ thuộc
- Google Sheets OAuth2
- Telegram credential

## Luồng xử lý (high-level)
1) Lookup user theo id.  
2) Nếu chưa có → append user mới (direct=0, daily=0...).  
3) Switch theo unlock:
   - lock → gửi hướng dẫn (Daily Bot/Direct Bot) → Stop
   - unlock → return để workflow chính tiếp tục


## Ghi chú vận hành
Sub-bot links hiện hardcode; nên cập nhật theo bot của công ty khi bàn giao.
