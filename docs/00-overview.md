# 00 — Tổng quan kiến trúc

## 0.1 Mục tiêu
Notify_chatbot là hệ thống “news-editor bot” chạy trên n8n:
- Nhận **link** từ người dùng Telegram.
- Trích xuất nội dung link → tóm tắt theo format Telegram.
- Tạo song ngữ (VN/EN) và tiêu đề.
- Cho duyệt/chỉnh sửa ngay trên Telegram.
- Lưu mọi thứ vào Google Sheets để quản lý.

Ngoài luồng xử lý link trực tiếp, hệ thống có luồng **daily crawling** để lấy bài mới từ danh sách profile 𝕏 và đưa vào queue duyệt.

## 0.2 Components
- n8n instance
- Telegram Bot credential (parse_mode=HTML)
- Google Sheets Spreadsheet: `1M1OwL1cfxiWes70wT4e8lkikNHkN4vehHVUxcZysErk`
- Google Gemini models (Gemini Pro / Gemini 2.5… tùy node)
- External content service: `https://unified-wahoo-daring.ngrok-free.app` (trích xuất nội dung + tạo ảnh)
- Webhook waiting service: `https://n8nbbo.xyz/webhook-waiting`

## 0.3 Bản đồ workflow (Mermaid)
```mermaid
flowchart TD
  A[Telegram Trigger: Telegram_Link_data] --> B[sub-check_user_unlock]
  A --> C[Link classifier + extractor]
  C --> D[HTTP fetch content (X/FB/YT/...) via external service]
  D --> E[Gemini: summarize VN + translate EN + title]
  E --> F[Send preview + inline buttons Approve/Edit]
  F -->|Edit| G[sub-http_request_flow: ghi feedback vào waiting list]
  F -->|Approve| H[Update Sheets: Custom Data/X Content/Edit...]
  H --> I[sub-clear_trash: cleanup queue]

  J[Schedule Trigger: daily_crawing] --> K[Read X Profile Link]
  K --> L[Fetch X content + summarize + create image]
  L --> M[Append to X Content (Status=Waiting)]
  A --> N[show_daily: hiển thị queue Waiting]
```

## 0.4 Quy ước trạng thái (Status)
Một số sheet có cột `Status` dùng như state machine:
- `Waiting`: đang chờ duyệt
- (tuỳ triển khai) `Approved/Done/Posted`: đã xử lý

Chi tiết trong `docs/02-google-sheets-schema.md`.
