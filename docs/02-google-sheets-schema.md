# 02 — Google Sheets schema

Spreadsheet ID: `1M1OwL1cfxiWes70wT4e8lkikNHkN4vehHVUxcZysErk`

Các tab/sheet được workflow sử dụng (tên sheet theo Google Sheets):

## user

**Mục đích:** Lưu trạng thái đăng ký/khóa của user Telegram (unlock, direct, daily).

**Cột được workflow ghi/đọc (theo mapping trong workflow):**

| Column | Ghi chú |
|---|---|
| `daily` | |
| `direct` | |
| `id` | |
| `unlock` | |
| `user` | |

**Workflow thường filter theo cột:** `id`

## waiting list

**Mục đích:** Queue chờ xử lý (luồng direct): lưu request edit/approve + feedback.

**Cột được workflow ghi/đọc (theo mapping trong workflow):**

| Column | Ghi chú |
|---|---|
| `feedback` | |
| `id` | |
| `mess_id` | |
| `title` | |
| `user_id` | |

**Workflow thường filter theo cột:** `id`, `title`, `user_id`

## waiting list daily

**Mục đích:** Queue chờ xử lý (luồng daily): lưu request edit/approve + feedback.

**Cột được workflow ghi/đọc (theo mapping trong workflow):**

| Column | Ghi chú |
|---|---|
| `feedback` | |
| `id` | |
| `mess_id` | |
| `user_id` | |

**Workflow thường filter theo cột:** `id`, `user_id`

## waiting edit daily

**Mục đích:** Queue edit riêng cho daily (bản chỉnh sửa theo feedback).

**Cột được workflow ghi/đọc (theo mapping trong workflow):**

| Column | Ghi chú |
|---|---|
| `feedback` | |
| `id` | |
| `mess_id` | |
| `title` | |
| `user_id` | |

**Workflow thường filter theo cột:** `id`, `user_id`

## X Profile Link

**Mục đích:** Danh sách profile 𝕏 để daily_crawing crawl.

**Cột:** workflow chỉ đọc (không có mapping cột trực tiếp trong JSON).


## X Content

**Mục đích:** Kho nội dung crawl từ 𝕏 (raw + summary + image), có Status=Waiting để duyệt.

**Cột được workflow ghi/đọc (theo mapping trong workflow):**

| Column | Ghi chú |
|---|---|
| `Author` | |
| `Date` | |
| `En_Content` | |
| `Image` | |
| `Likes` | |
| `Link` | |
| `Raw_data` | |
| `Replies` | |
| `Retweets` | |
| `Status` | |
| `Title` | |
| `VN_Content` | |
| `Views` | |

**Workflow thường filter theo cột:** `Status`, `Title`

## Custom Data

**Mục đích:** Kho nội dung thủ công / nội dung đã duyệt (tuỳ workflow).

**Cột được workflow ghi/đọc (theo mapping trong workflow):**

| Column | Ghi chú |
|---|---|
| `Date` | |
| `EN_Content` | |
| `ID` | |
| `Image` | |
| `Link` | |
| `Status` | |
| `Topic` | |
| `VN_Content` | |
| `row_number` | |

**Workflow thường filter theo cột:** `Status`, `Topic`

## Edit

**Mục đích:** Lưu các phiên bản nội dung sau khi chỉnh sửa (VN/EN) theo feedback.

**Cột được workflow ghi/đọc (theo mapping trong workflow):**

| Column | Ghi chú |
|---|---|
| `EN_Content` | |
| `Image` | |
| `Topic` | |
| `VN_Content` | |
| `link` | |
| `title` | |
| `version` | |

**Workflow thường filter theo cột:** `=title`, `title`, `version`

## error

**Mục đích:** Log lỗi theo user/feature/detail để theo dõi và retry.

**Cột được workflow ghi/đọc (theo mapping trong workflow):**

| Column | Ghi chú |
|---|---|
| `detail` | |
| `feature` | |
| `id` | |
| `row_number` | |
| `status` | |
| `user_id` | |
| `username` | |

**Workflow thường filter theo cột:** `detail`, `id`, `user_id`
