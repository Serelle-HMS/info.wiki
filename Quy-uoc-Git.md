# Quy ước Git

Các mục **Nhánh**, **Commit** và **Pull request** đã được nhóm trưởng duyệt ngày 25/11/2026. Các mục còn lại (Xung đột, Việc không làm) vẫn là **đề xuất**, nhóm duyệt trước khi bắt đầu code.

## Nhánh

- `main` luôn ở trạng thái chạy được. Không commit trực tiếp vào `main`.
- Mỗi công việc làm trên một nhánh riêng, tách ra từ `main`.

| Loại nhánh | Cách đặt tên | Ví dụ |
|---|---|---|
| Chức năng | `feature/<mã Jira của việc nhỏ>-<mô tả ngắn>` | `feature/SCRUM-34-dat-kham-theo-ngay-giao-dien` |
| Sửa lỗi | `fix/<mã Jira của việc nhỏ>-<mô tả ngắn>` | `fix/SCRUM-57-loi-gui-email` |
| Tài liệu | `docs/<mô tả ngắn>` | `docs/cap-nhat-wiki` |

Mã Jira dùng trong tên nhánh là mã của **việc nhỏ** (Subtask) mà mình nhận, không phải mã của cả chức năng (Story). Mỗi người làm trên một nhánh riêng cho việc nhỏ của mình. Ví dụ P4 có hai việc nhỏ: `SCRUM-34` (giao diện) và `SCRUM-35` (máy chủ), hai người làm hai nhánh khác nhau.

Mô tả ngắn viết thường, không dấu, nối bằng dấu gạch ngang.

## Commit

Mẫu: `<loại>(<phạm vi>): <mô tả ngắn> [<mã Jira>]`

| Loại | Dùng khi |
|---|---|
| `feat` | Thêm chức năng |
| `fix` | Sửa lỗi |
| `docs` | Sửa tài liệu |
| `refactor` | Sắp xếp lại mã, không đổi hành vi |
| `test` | Thêm hoặc sửa kiểm thử |
| `chore` | Việc vặt như cấu hình, cập nhật thư viện |

Commit nhỏ, mỗi commit làm một việc.

## Pull request

1. Mở pull request vào `main` khi công việc xong.
2. Tiêu đề và mô tả ghi rõ mã Jira của việc nhỏ.
3. Cần ít nhất 1 thành viên khác duyệt. Không tự duyệt pull request của mình.
4. Sau khi được duyệt, gộp bằng squash merge, rồi xóa nhánh.
5. Chuyển ticket trên Jira sang trạng thái tương ứng.

## Xung đột

Trước khi mở pull request, cập nhật nhánh của mình theo `main` mới nhất và tự xử lý xung đột. Nếu xung đột liên quan đến phần của người khác, trao đổi với người đó trước khi sửa.

## Việc không làm

- Không đẩy ép (force push) lên `main`.
- Không đưa mật khẩu, khóa bí mật hoặc file cấu hình riêng tư lên repo.
