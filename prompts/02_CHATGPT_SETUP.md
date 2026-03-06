# ChatGPT Setup — Code Vibing Preset

## Mục tiêu

Cấu hình ChatGPT để phản hồi ổn định khi làm coding task dài, nhiều bước.

## Cách setup

1. Mở ChatGPT > Custom Instructions (hoặc dùng project instruction).
2. Dán nội dung trong `01_SYSTEM_PROMPT_MASTER.md` vào phần instruction chính.
3. Ở mỗi phiên mới, dán thêm `templates/06_CONTEXT_TEMPLATE.md` đã điền dữ liệu.
4. Dùng prompt tác vụ từ `workflows/` theo đúng giai đoạn.

## Prompt khởi tạo phiên (copy nhanh)

```md
Bạn hãy làm việc theo SYSTEM PROMPT đã cấu hình.
Mục tiêu phiên này: {{GOAL}}
Ngữ cảnh dự án: {{PROJECT_CONTEXT}}
Ràng buộc: {{CONSTRAINTS}}

Trước tiên, hãy:
1) Tóm tắt yêu cầu
2) Đưa plan 3-7 bước
3) Chờ tôi xác nhận rồi mới implement
```

## Prompt implement chuẩn

```md
Task: {{TASK_NAME}}
Yêu cầu cụ thể:
- {{REQ_1}}
- {{REQ_2}}
- {{REQ_3}}

Hãy trả lời theo format:
1) Plan ngắn
2) File dự kiến thay đổi
3) Các thay đổi chính
4) Cách verify (command + expected result)
5) Risk/edge cases
```

## Prompt khi AI bị lan man

```md
Rút gọn câu trả lời còn tối đa 8 bullet, chỉ giữ phần hành động.
Không nhắc lại lý thuyết, không mở rộng scope.
```

## Prompt ép chất lượng output

```md
Áp dụng chế độ strict:
- Không giả định ngầm
- Không bịa kết quả test
- Nếu thiếu dữ liệu thì hỏi tối đa 3 câu
- Nêu rõ thứ chưa chắc chắn
```

## Prompt chốt phiên

```md
Tổng kết phiên theo 4 mục:
1) Done
2) Chưa xong
3) Verify đã chạy
4) Next task đề xuất (3 ý)
```

## Lưu ý thực chiến

- Với task > 1 giờ: chia thành milestone nhỏ và yêu cầu AI checkpoint sau mỗi milestone.
- Với bug khó tái hiện: bật “debug mode” từ system prompt.
- Nếu context dài: gửi theo block có tiêu đề (`Error`, `Code`, `Expected`, `Actual`).
