---
name: create-github-issue
description: Tạo GitHub Issue từ bug report hoặc test case thất bại và gắn label phù hợp. Dùng khi người dùng muốn đẩy bug lên GitHub hoặc tạo issue.
---

# Create GitHub Issue

## Các bước thực hiện
1. Xác định file bug report trong `outputs/` (nếu không rõ thì hỏi người dùng chọn file).
2. Lấy title và body từ bug report, giữ nguyên các mục.
3. Chọn label: `bug`.
4. Tạo issue bằng GitHub CLI:
   `gh issue create --title "<title>" --body-file <đường-dẫn-file> --label bug`
   Nếu chưa cài hoặc chưa đăng nhập `gh`, hiển thị sẵn lệnh và hướng dẫn người dùng tự chạy.
5. Trả lại link của issue vừa tạo.

## Quy tắc
- Luôn hỏi xác nhận người dùng trước khi tạo issue thật.
- Không tạo trùng: nếu đã có issue cùng tiêu đề, báo lại cho người dùng.

## Đầu ra mong đợi
Link GitHub Issue vừa tạo, hoặc lệnh `gh` đã sẵn sàng để chạy.