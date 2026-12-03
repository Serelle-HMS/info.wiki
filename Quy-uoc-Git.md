# Quy ước Git

Trang này quy định cách làm việc với Git và GitHub trên repo `web`. Tên nhánh, mô tả commit và tiêu đề pull request viết bằng **tiếng Anh**. Mã Jira dùng trong mọi quy ước là mã của **việc nhỏ** (Subtask) mà mình nhận, không phải mã của cả chức năng (Story).

## Nhánh

- `main` luôn ở trạng thái chạy được. Không commit trực tiếp vào `main`.
- Mỗi việc nhỏ làm trên một nhánh riêng, tách ra từ `main`. Mỗi người làm trên nhánh của việc nhỏ mình nhận.

Mẫu tên nhánh: `<loại>/<mã Jira của việc nhỏ>-<mô tả ngắn bằng tiếng Anh>`

| Loại nhánh | Cách đặt tên | Ví dụ |
|---|---|---|
| Chức năng | `feature/<mã Jira>-<mô tả ngắn>` | `feature/SE-34-booking-by-date-ui` |
| Sửa lỗi | `fix/<mã Jira>-<mô tả ngắn>` | `fix/SE-57-email-sending-error` |
| Tài liệu | `docs/<mô tả ngắn>` | `docs/update-wiki` |

Phần mô tả ngắn viết bằng tiếng Anh, chữ thường, các từ nối bằng dấu gạch ngang.

Ví dụ P4 có hai việc nhỏ: `SE-34` (giao diện) và `SE-35` (máy chủ). Hai người nhận hai việc làm trên hai nhánh khác nhau.

### Nguyên tắc tạo nhánh

- Tạo nhánh mới khi bắt đầu một việc nhỏ trên Jira, tách từ `main` mới nhất.
- Mỗi việc nhỏ chỉ một nhánh. Không làm hai việc nhỏ trên cùng một nhánh.
- Tạo nhánh `fix/` khi sửa một lỗi có ticket riêng.
- Tạo nhánh `docs/` khi chỉ sửa tài liệu hoặc wiki.
- Không tạo nhánh mới khi chỉnh sửa theo góp ý trong pull request đang mở. Sửa tiếp trên nhánh đó.

## Commit

Mẫu: `<loại>(<phạm vi>): <mô tả ngắn bằng tiếng Anh> [<mã Jira>]`

Ví dụ: `feat(booking): add booking by date [SE-34]`

| Loại | Dùng khi |
|---|---|
| `feat` | Thêm chức năng |
| `fix` | Sửa lỗi |
| `docs` | Sửa tài liệu |
| `refactor` | Sắp xếp lại mã, không đổi hành vi |
| `test` | Thêm hoặc sửa kiểm thử |
| `chore` | Việc vặt như cấu hình, cập nhật thư viện |

Commit nhỏ, mỗi commit làm một việc.

### Nguyên tắc commit

- Commit khi hoàn thành một thay đổi nhỏ có ý nghĩa và ứng dụng vẫn chạy được, ví dụ xong một biểu mẫu hoặc một API.
- Commit trước khi chuyển sang phần việc khác trên cùng nhánh, và trước khi kết thúc ngày làm việc để không mất công.
- Không dồn cả ngày làm việc vào một commit.
- Không commit file không liên quan đến việc đang làm, ví dụ file cấu hình riêng hoặc thư mục sinh ra khi chạy ứng dụng.

## Pull request

1. Mở pull request vào `main` khi việc nhỏ đã xong.
2. Tiêu đề viết bằng tiếng Anh, theo mẫu của commit, ví dụ `feat(booking): add booking by date [SE-34]`. Tiêu đề và mô tả ghi rõ mã Jira của việc nhỏ.
3. Cần ít nhất 1 thành viên khác duyệt **và CI (`Lint, Typecheck, Build, Test & Migration`) chạy xanh**. Không tự duyệt pull request của mình.
4. Sau khi được duyệt và CI qua, gộp bằng squash merge, rồi xóa nhánh.
5. Chuyển ticket trên Jira sang trạng thái tương ứng.

### Nguyên tắc mở pull request

- Mở khi việc nhỏ đã đáp ứng đủ tiêu chí chấp nhận trong ticket và người làm đã tự chạy thử.
- Mở sau khi đã cập nhật nhánh theo `main` mới nhất và không còn xung đột (xem mục Xung đột).
- Mỗi pull request chỉ chứa một việc nhỏ.
- Mỗi người chỉ sửa trong thư mục module hoặc màn hình của việc mình nhận; nếu cần sửa file dùng chung (`rules.ts`, `types.ts`, `app.ts`, `schema.prisma`), phải **ghi rõ trong mô tả pull request**.
- Chưa xong mà cần góp ý sớm thì mở ở trạng thái Draft và ghi rõ trong mô tả.

## Xung đột

Trước khi mở pull request, cập nhật nhánh của mình theo `main` mới nhất và tự xử lý xung đột. Nếu xung đột liên quan đến phần của người khác, trao đổi với người đó trước khi sửa.

## Các điều cấm

- Không đẩy ép (force push) lên `main`.
- Không đưa mật khẩu, khóa bí mật hoặc file cấu hình riêng tư lên repo.
