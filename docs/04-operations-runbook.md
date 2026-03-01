# 04 — Operations Runbook

## 4.1 Bật/tắt dịch vụ
- n8n self-host: `docker compose up -d` / `docker compose down`
- n8n cloud: bật/tắt workflow trong UI

## 4.2 Backup
- Nếu dùng Postgres: backup volume `postgres_data` định kỳ.
- Backup thêm:
  - Export workflows JSON (repo đã chứa)
  - Google Sheets (Make a copy / export)

## 4.3 Monitor
- Execution logs trong n8n: filter theo workflow + error.
- External service: cần log + healthcheck riêng.
- Telegram webhook: kiểm tra bot nhận update bình thường.

## 4.4 Release process (khuyến nghị)
- Tạo môi trường staging cho n8n
- Chỉnh sửa workflow → test → export JSON → PR/Review → merge
