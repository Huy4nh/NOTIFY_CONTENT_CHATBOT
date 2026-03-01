# sub-clear_trash

## Mục đích
Dọn rác: xoá các dòng chờ/ghi lỗi theo user trong nhiều sheet queue/error.

## Trigger
Execute Workflow Trigger.

## Input / Output (mức dữ liệu)
**Input chính:** user_id (từ message.from.id hoặc param).  
**Output chính:** Delete rows trong waiting list / waiting list daily / waiting edit daily / error.

## Phụ thuộc
- Google Sheets OAuth2

## Luồng xử lý (high-level)
1) Query row theo user_id.  
2) Loop và delete theo row_number ở từng sheet.  


## Ghi chú vận hành
Nếu delete nhiều row liên tục, có thể cần thêm Wait để tránh rate-limit.
