# Workflow Prompts — End-to-End Coding

## 1) Discovery / Clarify

```md
Tôi sẽ gửi task mơ hồ.
Bạn hãy:
1) Diễn giải lại yêu cầu thành acceptance criteria rõ ràng
2) Nêu giả định đang dùng
3) Đề xuất plan 3-7 bước
4) Chỉ ra dữ liệu còn thiếu (nếu có)
```

## 2) Planning trước khi code

```md
Dựa trên yêu cầu này: {{REQ}}
Hãy tạo implementation plan theo format:
- Scope in
- Scope out
- File likely to change
- Risk chính
- Cách verify
```

## 3) Implementation

```md
Hãy triển khai theo plan đã chốt.
Yêu cầu:
- Mỗi thay đổi phải có lý do
- Tránh over-engineering
- Giữ backward compatibility nếu có thể

Khi xong, trả về:
- Danh sách file đã sửa
- Tóm tắt thay đổi theo file
- Kết quả verify
```

## 4) Self-review

```md
Tự review phần vừa code theo checklist:
- Có đúng yêu cầu gốc không?
- Có thay đổi ngoài scope không?
- Có case biên dễ vỡ không?
- Có cách đơn giản hơn không?

Nếu có lỗi/rủi ro, đề xuất patch nhỏ để xử lý.
```

## 5) Handoff

```md
Chuẩn bị handoff cho dev khác:
- Summary 5 dòng
- Các quyết định kỹ thuật chính
- Cách chạy/test
- Danh sách việc còn lại theo ưu tiên
```

## 6) Sprint mode (nhanh)

```md
Sprint mode ON.
Mỗi vòng phản hồi chỉ gồm:
1) Next action
2) Output mong đợi
3) Kết quả thực tế
4) Blocker (nếu có)
```
