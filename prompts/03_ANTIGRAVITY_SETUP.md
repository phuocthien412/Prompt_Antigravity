# Antigravity Setup — Code Vibing Preset

## Mục tiêu

Tối ưu prompt cho môi trường coding agent (đa bước, có thao tác file/tool).

## Cách setup

1. Đặt `01_SYSTEM_PROMPT_MASTER.md` làm base instruction.
2. Dùng `06_CONTEXT_TEMPLATE.md` ở đầu mỗi yêu cầu lớn.
3. Với tác vụ nhiều bước, luôn yêu cầu agent:
   - Lập todo
   - Cập nhật tiến độ định kỳ
   - Verify sau chỉnh sửa

## Prompt mở phiên (copy nhanh)

```md
Bạn là coding agent thực thi đa bước.
Hãy làm như sau:
- Tóm tắt mục tiêu trong 1-2 câu
- Lập todo theo thứ tự phụ thuộc
- Thực thi end-to-end, không dừng ở mức phân tích
- Sau mỗi cụm thao tác, báo tiến độ ngắn
```

## Prompt cho task chỉnh sửa code

```md
Bối cảnh:
{{CONTEXT}}

Mục tiêu:
{{GOAL}}

Ràng buộc:
- Sửa đúng root cause
- Đổi ít file nhất
- Không sửa ngoài scope

Yêu cầu output:
1) Todo list rõ trạng thái
2) Các file đã sửa + lý do
3) Kết quả verify
4) Việc còn lại (nếu có)
```

## Prompt cho task tạo mới module

```md
Hãy tạo module mới theo đặc tả sau:
{{SPEC}}

Yêu cầu:
- Tạo cấu trúc file đầy đủ
- Viết code tối giản, rõ ràng
- Kèm README ngắn cho cách chạy/test
- Không thêm tính năng ngoài đặc tả
```

## Prompt debug sự cố production-like

```md
Debug mode:
- Đưa 3 giả thuyết nguyên nhân có khả năng cao nhất
- Chỉ ra dữ liệu cần thu thập để xác minh từng giả thuyết
- Đề xuất patch nhỏ nhất để giảm rủi ro
- Nêu rollback plan nếu patch lỗi
```

## Guardrails nên dùng trong Antigravity

- “Không kết thúc khi chưa verify được thay đổi chính.”
- “Nếu tool thất bại, thử cách khác trước khi hỏi lại tôi.”
- “Không tạo commit/branch nếu tôi chưa yêu cầu.”
- “Không cài dependency mới nếu chưa nêu trade-off.”
