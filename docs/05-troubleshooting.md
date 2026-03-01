# 05 — Troubleshooting

## Telegram bot không phản hồi
- Kiểm tra n8n public HTTPS + `WEBHOOK_URL`.
- Workflow `Telegram_Link_data` phải Active.
- Kiểm tra bot token.

## Google Sheets lỗi 401/403
- OAuth2 hết hạn → re-auth trong n8n.
- Spreadsheet chưa share quyền.

## Gemini lỗi quota/timeout
- Giảm concurrency, thêm Wait/batch nhỏ hơn.
- Kiểm tra modelName.

## External service (ngrok) đổi domain
- Cập nhật URL trong các node HTTP Request.
- Khuyến nghị host cố định thay vì ngrok.

## Ảnh gửi Telegram thất bại
- URL ảnh không public hoặc hết hạn.
- Quyền share link Drive chưa đúng.
