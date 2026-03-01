# show_daily

## Mục đích
Hiển thị hàng chờ `X Content` (Status=Waiting) cho user duyệt: gửi ảnh + caption, kèm Approve/Edit và chọn VN/EN.

## Trigger
Execute Workflow Trigger (được gọi từ workflow chính).

## Input / Output (mức dữ liệu)
**Input chính:** user_id (+ metadata count/len để paging).  
**Output chính:** Gửi nhiều photo message; trả về thống kê success/fail.

## Phụ thuộc
- Telegram credential
- Google Sheets OAuth2
- HTTP Request tải ảnh theo URL `Image`

## Luồng xử lý (high-level)
1) Query `X Content` theo `Status=Waiting`.  
2) Loop từng item:
   - Download ảnh từ URL trong trường `Image`
   - sendPhoto với caption + buttons
3) Aggregate kết quả để trả về (count/max/success/fail).


## Ghi chú vận hành
Workflow này tập trung vào UI/paging. Hành động approve/edit xử lý ở workflow chính dựa vào callback_query.
