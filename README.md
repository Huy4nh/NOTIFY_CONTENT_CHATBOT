# Notify_chatbot (n8n) — Tài liệu bàn giao

Dự án **Notify_chatbot** là hệ thống tự động hóa trên **n8n** để:
- Nhận tin nhắn Telegram có **link (URL)**, đọc nội dung link và tạo **bản tin ngắn** (VN/EN) bằng **Google Gemini**.
- Cho người dùng **Approve / Edit** ngay trên Telegram (inline buttons).
- Lưu dữ liệu vào **Google Sheets** làm “database”.
- Có luồng **daily crawling**: định kỳ lấy bài mới từ danh sách profile 𝕏 (Twitter/X), tóm tắt + tạo ảnh và đưa vào hàng chờ duyệt.

Repo này chứa:
- `workflows/`: Các workflow export dạng JSON (import trực tiếp vào n8n).
- `docs/`: Tài liệu vận hành/bàn giao chi tiết.

---

## 1) Danh sách workflow (import theo thứ tự khuyến nghị)

> Khuyến nghị import **sub-workflow trước**, sau đó import workflow chính để tránh mất liên kết Execute Workflow.

1. `workflows/sub-check_user_unlock.json`
2. `workflows/sub-clear_trash.json`
3. `workflows/show_daily.json`
4. `workflows/sub-http_request_flow.json`
5. `workflows/daily_crawing.json`
6. `workflows/Telegram_Link_data.json` (workflow chính)

---

## 2) Thành phần hệ thống

- **n8n**: Orchestrator, chạy các workflow.
- **Telegram Bot**: Nhận message/callback_query và gửi bản tin + inline buttons.
- **Google Gemini**: LLM tạo tóm tắt, dịch EN, tạo tiêu đề.
- **Google Sheets**: Lưu trữ dữ liệu/queue/user state (Spreadsheet ID: `1M1OwL1cfxiWes70wT4e8lkikNHkN4vehHVUxcZysErk`).
- **External content service** (endpoint ngrok): dùng để fetch nội dung từ link (𝕏/FB/YT/...), tạo ảnh… (base URL hiện tại: `https://unified-wahoo-daring.ngrok-free.app`).
- **Webhook waiting service**: endpoint `https://n8nbbo.xyz/webhook-waiting` dùng trong một số luồng chờ/điều phối.

---

## 3) Quick start (mức tổng quan)

1. Deploy n8n (khuyến nghị Docker Compose: `docker-compose.yml`).
2. Trên n8n, tạo **Credentials**:
   - Telegram API (Bot Token)
   - Google Sheets OAuth2
   - Google Gemini / PaLM (API Key)
   - (Tuỳ chọn) Google Drive OAuth2 (upload ảnh)
3. Import workflow theo mục (1), sau đó gán lại credentials cho từng node nếu cần.
4. Bật (Active) workflow:
   - `Telegram_Link_data` (bắt webhook Telegram)
   - `daily_crawing` (Schedule Trigger)
5. Test: gửi 1 URL vào Telegram bot → nhận preview VN/EN + nút Approve/Edit.

Xem hướng dẫn chi tiết trong `docs/01-setup.md`.

---

## 4) Tài liệu chi tiết

- `docs/00-overview.md` — kiến trúc + luồng tổng quan
- `docs/01-setup.md` — triển khai + cấu hình credentials + import
- `docs/02-google-sheets-schema.md` — schema Google Sheets
- `docs/03-workflows/` — mô tả chi tiết từng workflow
- `docs/04-operations-runbook.md` — runbook vận hành
- `docs/05-troubleshooting.md` — xử lý sự cố thường gặp
