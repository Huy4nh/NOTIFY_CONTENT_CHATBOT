# Telegram_Link_data (MAIN)

## Mục đích
Workflow chính: nhận message/callback_query từ Telegram, xử lý link → tạo bản tin VN/EN → gửi preview Approve/Edit, và ghi dữ liệu vào Google Sheets.

## Trigger
Telegram Trigger (updates: message + callback_query).

## Input / Output (mức dữ liệu)
**Input chính:** Telegram message text hoặc callback_query.data.  
**Output chính:** Tin nhắn Telegram (text/photo) + cập nhật các sheet queue/content.

## Phụ thuộc
- Telegram credential (bot token)  
- Google Sheets OAuth2 (Spreadsheet `MKT_Data`)  
- Google Gemini credentials (nhiều model/node)  
- External content service (ngrok) để fetch nội dung từ X/FB/YT/...  
- Sub-workflows:
  - `sub-check_user_unlock`
  - `sub-http_request_flow`
  - `sub-clear_trash`
  - `show_daily`


## Luồng xử lý (high-level)
1) Kiểm tra quyền/trạng thái user (gọi `sub-check_user_unlock`).  
2) Nếu message chứa URL → trích xuất link → gọi external service (X/FB/YT/extra).  
3) Chạy Gemini để:
   - Tóm tắt VN theo Telegram HTML
   - Dịch EN
   - Tạo Title
4) Gửi preview VN/EN + inline buttons Approve/Edit.  
5) Nếu Approve → ghi vào Google Sheets (tuỳ nhánh) và cleanup bằng `sub-clear_trash`.  
6) Nếu Edit → lưu vào waiting list và chờ feedback qua `sub-http_request_flow`.  
7) Nếu người dùng yêu cầu xem queue daily → gọi `show_daily`.


## Ghi chú vận hành
- Có node debug/admin dùng `chatId` cố định; khi triển khai production nên rà soát và đổi.
- callback_data là “hợp đồng” giữa UI Telegram và logic xử lý; cần giữ format ổn định khi chỉnh sửa.

