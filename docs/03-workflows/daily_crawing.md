# daily_crawing

## Mục đích
Chạy định kỳ (mặc định mỗi 24h) để crawl bài mới từ profile 𝕏, tóm tắt VN/EN, tạo ảnh và lưu vào `X Content` với `Status=Waiting`.

## Trigger
Schedule Trigger (hoursInterval=24).

## Input / Output (mức dữ liệu)
**Input chính:** Danh sách profile từ sheet `X Profile Link` (cột `Link Profile`).  
**Output chính:** Append row vào `X Content` (Title, VN/EN content, Image link, metrics...).

## Phụ thuộc
- Google Sheets OAuth2  
- Google Gemini (tóm tắt/dịch/tạo title)  
- External service:
  - POST `/X/content` (raw posts)
  - POST `/img` (tạo ảnh)
- Google Drive OAuth2 (upload ảnh) + folderId cấu hình trong node Upload


## Luồng xử lý (high-level)
1) Đọc `X Profile Link`.  
2) Với mỗi profile → gọi `/X/content`.  
3) Lọc trùng dựa trên link đã có trong `X Content`.  
4) Với post mới:
   - Tóm tắt VN → dịch EN → tạo Title
   - Tạo ảnh → upload Google Drive → lấy link ảnh
   - Append vào `X Content` với `Status=Waiting`.


## Ghi chú vận hành
Nếu ngrok đổi domain hoặc API external đổi contract, cần update các node HTTP Request.
