---
name: create-test-case
description: Tạo test case chi tiết (positive, negative, boundary) từ mô tả chức năng, user story hoặc màn hình ứng dụng. Dùng khi người dùng yêu cầu viết test case, thiết kế kiểm thử hoặc test scenario.
---

# Create Test Case

## Khi nào dùng
Khi người dùng cung cấp một chức năng, user story hoặc URL và muốn có test case.

## Các bước thực hiện
1. Tóm tắt chức năng cần test trong 1-2 câu. Nếu thiếu thông tin quan trọng, hỏi lại tối đa 3 câu.
2. Xác định các nhóm test: Positive, Negative, Boundary, UI/UX, Validation.
3. Với mỗi nhóm, viết test case theo đúng template bên dưới.
4. Gán mức ưu tiên (High/Medium/Low) cho từng test case.
5. Lưu kết quả vào `outputs/test-cases-<tên-chức-năng>.md`.

## Template mỗi test case
| Trường | Nội dung |
|---|---|
| ID | TC_<MODULE>_<số thứ tự 3 chữ số>, ví dụ TC_LOGIN_001 |
| Title | Ngắn gọn, bắt đầu bằng "Verify ..." |
| Priority | High / Medium / Low |
| Preconditions | Điều kiện trước khi thực hiện |
| Test Steps | Đánh số 1, 2, 3 |
| Test Data | Dữ liệu cụ thể |
| Expected Result | Kết quả mong đợi, kiểm chứng được |

## Quy tắc
- Tối thiểu 3 positive, 3 negative, 2 boundary.
- Không viết bước mơ hồ như "nhập dữ liệu hợp lệ"; phải ghi dữ liệu cụ thể.
- Mỗi test case chỉ kiểm tra một mục đích.
- Không bịa hành vi của hệ thống; nếu chưa chắc, ghi rõ giả định.

## Đầu ra mong đợi
Một file Markdown gồm: tiêu đề chức năng, bảng tổng hợp (ID, Title, Priority), sau đó là chi tiết từng test case.