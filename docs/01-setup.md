# 01 — Setup & Deploy

## 1.1 Yêu cầu
- n8n (self-host hoặc n8n cloud)
- Telegram Bot token (tạo bằng @BotFather)
- Google account có quyền Spreadsheet + Drive
- Google Gemini API Key (hoặc credentials tương ứng trong n8n)
- External content service đang chạy (ngrok/host riêng)

## 1.2 Deploy n8n (khuyến nghị Docker Compose)
1) Copy `.env.example` thành `.env` và điền thông số.
2) Chạy:
```bash
docker compose up -d
```

> Lưu ý: Telegram webhook yêu cầu **URL public HTTPS**.  
> Hãy set `WEBHOOK_URL=https://<domain>/` và cấu hình reverse proxy (Nginx/Caddy) nếu cần.

## 1.3 Tạo credentials trong n8n
Tạo theo nhóm:

### A) Telegram
- Type: **Telegram API**
- Điền: Bot Token
- Parse mode sẽ set ở từng node (HTML)

### B) Google Sheets
- Type: **Google Sheets OAuth2**
- Authorize bằng Google account có quyền Spreadsheet

### C) Google Gemini / PaLM
- Type: **Google (PaLM/Gemini)**
- Điền API Key (hoặc OAuth tùy node)
- Đảm bảo các model name tương thích (VD: `models/gemini-pro-latest`, `models/gemini-2.5-pro`).

### D) Google Drive (chỉ dùng ở daily_crawing)
- Type: **Google Drive OAuth2**
- Dùng để upload ảnh vào folder Drive rồi lấy link

## 1.4 Import workflows
Import theo thứ tự khuyến nghị (xem README).  
Trong n8n: **Workflows → Import from File**.

Sau import:
- Mở từng workflow → Fix credential mapping (n8n thường yêu cầu chọn lại credential).
- Kiểm tra lại các node bị “disabled” (nếu có) để biết đó là tính năng tạm tắt.

## 1.5 Activate & test
1) Bật `Telegram_Link_data` (Active).
2) Bật `daily_crawing` (Active) nếu cần chạy định kỳ.
3) Test:
- Gửi 1 URL vào Telegram bot → nhận preview VN/EN + buttons Approve/Edit.
- Bấm Edit → gửi feedback → bot tạo lại nội dung (tuỳ luồng).
- Bấm Approve → kiểm tra Google Sheets có ghi dữ liệu.

## 1.6 Checklist bàn giao
- [ ] n8n host chạy ổn định + backup DB
- [ ] Telegram bot webhook hoạt động
- [ ] Google credentials không hết hạn
- [ ] External content service có SLA/monitoring
- [ ] Spreadsheet permissions cho team công ty
