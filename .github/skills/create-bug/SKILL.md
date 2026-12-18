---
name: create-bug
description: Chuyển mô tả lỗi thô của người dùng thành bug report chuẩn gồm tiêu đề, môi trường, bước tái hiện, kết quả thực tế/mong đợi, severity. Dùng khi người dùng báo lỗi, viết bug report hoặc log bug.
---

# Create Bug Report

## Các bước thực hiện
1. Đọc mô tả lỗi. Nếu thiếu bước tái hiện, môi trường hoặc kết quả mong đợi, hỏi lại người dùng.
2. Viết tiêu đề theo mẫu: `[Module] Hiện tượng lỗi khi <hành động>`.
3. Xác định Severity (Critical/Major/Minor/Trivial) và Priority (High/Medium/Low), kèm giải thích 1 dòng.
4. Điền đầy đủ template bên dưới.
5. Lưu vào `outputs/bug-<tên-ngắn>.md`.

## Template
**Title:**
**Environment:** OS, Browser/version, URL
**Preconditions:**
**Steps to Reproduce:**
1. ...
**Actual Result:**
**Expected Result:**
**Severity / Priority:** (kèm lý do)
**Attachments:** (screenshot, log nếu có)

## Quy tắc
- Mỗi bug report chỉ mô tả một lỗi.
- Bước tái hiện phải đủ để người khác làm lại, không dùng từ chủ quan như "chậm", "lạ".
- Không suy đoán nguyên nhân gốc nếu chưa có bằng chứng.

## Đầu ra mong đợi
Một file Markdown bug report hoàn chỉnh theo template.