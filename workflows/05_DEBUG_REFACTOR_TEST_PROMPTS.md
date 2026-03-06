# Debug / Refactor / Test Prompt Kit

## A. Debug Prompt (chuẩn)

```md
Bug report:
- Symptom: {{SYMPTOM}}
- Expected: {{EXPECTED}}
- Actual: {{ACTUAL}}
- Environment: {{ENV}}
- Logs/Error: {{ERROR}}

Hãy làm theo thứ tự:
1) Tái hiện lỗi
2) Nêu 3 giả thuyết root cause (xếp theo xác suất)
3) Chỉ ra cách kiểm chứng từng giả thuyết
4) Chốt nguyên nhân có bằng chứng
5) Đề xuất patch nhỏ nhất + verify
```

## B. Refactor Prompt (an toàn)

```md
Refactor target: {{TARGET}}
Mục tiêu đo được:
- {{METRIC_1}}
- {{METRIC_2}}

Ràng buộc:
- Không đổi behavior public
- Không đổi API trừ khi có phê duyệt
- Ưu tiên readability + maintainability

Output cần có:
- Trước/Sau ngắn gọn
- File thay đổi
- Regression risk
- Danh sách test cần chạy
```

## C. Test Strategy Prompt

```md
Hãy tạo test strategy cho thay đổi này: {{CHANGE}}

Yêu cầu:
1) Unit test cases quan trọng nhất
2) Integration test nếu cần
3) Edge cases dễ bỏ sót
4) Test data tối thiểu
5) Tiêu chí pass/fail
```

## D. Prompt viết test nhanh

```md
Dựa trên code hiện tại, hãy thêm test cho:
{{TEST_TARGET}}

Ưu tiên:
- Case critical path
- Case lỗi phổ biến
- Case biên

Không viết test dư thừa, giữ test ngắn và rõ intent.
```

## E. Prompt xử lý flaky test

```md
Một test đang flaky.
Hãy:
1) Phân loại nguyên nhân khả dĩ (timing, shared state, network, random...)
2) Đề xuất cách cô lập flaky
3) Sửa test theo hướng deterministic
4) Đưa checklist chống flaky về sau
```

## F. Prompt post-mortem mini

```md
Viết post-mortem ngắn cho bug này:
- Root cause
- Why escaped
- Fix đã làm
- Preventive actions (3 mục)
```

## Ghi chú phạm vi

- File này chỉ tập trung vào: debug, refactor, test-level tactics.
- Các prompt về release gate, CI/CD và governance tester xem tại `workflows/06_SENIOR_DEV_TESTER_CICD_PROMPTS.md`.
