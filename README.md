# Vibe Coding Prompt Pack (ChatGPT + Antigravity)

Bộ này giúp bạn làm việc với AI code theo kiểu **vibing nhưng có kỷ luật**: đi nhanh, đúng trọng tâm, vẫn kiểm soát được chất lượng.

## Mục tiêu

- Tạo 1 bộ prompt lớn dùng lại được cho nhiều dự án.
- Dùng tốt cho cả **ChatGPT** và **Antigravity**.
- Có template rõ ràng cho: khởi tạo task, implement, debug, refactor, test, handoff.
- Bổ sung góc nhìn **Senior Dev**, **Tester/QA** và **CI/CD** để ship ổn định.

## Cấu trúc

- `prompts/01_SYSTEM_PROMPT_MASTER.md`: Prompt lõi dài, đóng vai “luật chơi” cho AI.
- `prompts/02_CHATGPT_SETUP.md`: Cách nhét prompt vào ChatGPT + preset mẫu.
- `prompts/03_ANTIGRAVITY_SETUP.md`: Biến thể tối ưu cho Antigravity.
- `workflows/04_WORKFLOW_PROMPTS.md`: Prompt theo vòng đời làm việc.
- `workflows/05_DEBUG_REFACTOR_TEST_PROMPTS.md`: Prompt chuyên debug, refactor, test.
- `workflows/06_SENIOR_DEV_TESTER_CICD_PROMPTS.md`: Prompt nâng cao cho dev senior, tester và CI/CD.
- `Arlert/01_ARLERT_ALERT_PROMPTS.md`: Prompt alerting, monitoring, incident response sau deploy.
- `templates/06_CONTEXT_TEMPLATE.md`: Mẫu context để dán đầu mỗi phiên.
- `templates/07_PROJECT_KICKSTART_PROMPT.md`: Prompt khởi động dự án mới cực nhanh.

## Cách dùng nhanh (2 phút)

1. Mở `prompts/01_SYSTEM_PROMPT_MASTER.md`, copy vào Custom Instructions/System.
2. Chọn nền tảng bạn dùng:
   - ChatGPT: đọc `prompts/02_CHATGPT_SETUP.md`
   - Antigravity: đọc `prompts/03_ANTIGRAVITY_SETUP.md`
3. Trước mỗi task, điền `templates/06_CONTEXT_TEMPLATE.md`.
4. Chọn prompt theo giai đoạn trong `workflows/`.
5. Khi chuyển task mới, bắt đầu lại với context mới để tránh trôi scope.
6. Khi chuẩn bị release, dùng thêm prompt trong `06_SENIOR_DEV_TESTER_CICD_PROMPTS.md`.
7. Sau deploy, dùng `Arlert/01_ARLERT_ALERT_PROMPTS.md` để theo dõi và xử lý alert/sự cố.

## Phân tách để tránh trùng

- `05_DEBUG_REFACTOR_TEST_PROMPTS.md`: chỉ cho debug/refactor/test tactics.
- `06_SENIOR_DEV_TESTER_CICD_PROMPTS.md`: review cấp senior, QA governance, CI/CD và release gate.
- `Arlert/01_ARLERT_ALERT_PROMPTS.md`: alerting, on-call, incident, reliability backlog.

## Nguyên tắc vàng

- Mỗi lần chỉ 1 mục tiêu chính.
- Yêu cầu AI luôn nêu: kế hoạch ngắn, file sẽ sửa, và cách verify.
- Không merge code khi chưa có checklist verify tối thiểu.
- Khi prompt dài, ưu tiên format có mục, bullet, tiêu chí pass/fail rõ.

## Gợi ý mở rộng

- Tạo thêm thư mục `snippets/` cho prompt theo stack riêng (Next.js, FastAPI, Flutter...).
- Tạo `retrospective.md` để lưu các prompt hoạt động tốt nhất.
