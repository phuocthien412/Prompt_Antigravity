# Context Template (Paste đầu phiên)

> Copy block này, điền nhanh trong 2-3 phút rồi gửi cho AI.

```md
[PROJECT]
- Name:
- Stack:
- Runtime/Version:
- Repo structure (ngắn):

[ROLE VIEW]
- Vai trò đang dùng để đánh giá: (Senior Dev / Tester / DevOps)
- Mục tiêu theo vai trò:

[GOAL]
- Mục tiêu phiên này:
- Định nghĩa hoàn thành (DoD):

[CURRENT STATUS]
- Đã làm:
- Đang lỗi/chưa ổn:
- Blockers:

[TECHNICAL CONTEXT]
- File/Module liên quan:
- API/DB/Service liên quan:
- Log/Error chính:

[QUALITY & TEST]
- Test hiện có: (unit/integration/e2e)
- Test cần thêm cho thay đổi này:
- Risk areas cần regression:

[CI/CD CONTEXT]
- CI tool: (GitHub Actions/GitLab CI/Jenkins/...)
- Pipeline fail/pass hiện tại:
- Environment affected: (dev/staging/prod)
- Yêu cầu release/rollback:

[CONSTRAINTS]
- Deadline:
- Không được thay đổi:
- Performance/Security yêu cầu:

[OUTPUT EXPECTATION]
- Mức chi tiết mong muốn:
- Có cần code đầy đủ hay patch ngắn:
- Có cần test command:
- Có cần checklist release:
```

## Ví dụ điền mẫu

```md
[PROJECT]
- Name: Billing Portal
- Stack: Next.js, Node 24, mongodb, React
- Runtime/Version: pnpm 9
- Repo structure (ngắn): apps/web, packages/ui, packages/api

[ROLE VIEW]
- Vai trò đang dùng để đánh giá: Senior Dev
- Mục tiêu theo vai trò: fix bug đúng gốc + không phá luồng export hiện tại

[GOAL]
- Mục tiêu phiên này: Fix bug export invoice CSV sai timezone
- Định nghĩa hoàn thành (DoD): CSV hiển thị đúng UTC+7, test pass

[CURRENT STATUS]
- Đã làm: locate được hàm formatDate trong packages/api
- Đang lỗi/chưa ổn: server render dùng UTC, client dùng local timezone
- Blockers: chưa rõ nên fix tại API hay UI

[TECHNICAL CONTEXT]
- File/Module liên quan: invoiceService.ts, csvExporter.ts
- API/DB/Service liên quan: GET /invoices/export
- Log/Error chính: không có exception, chỉ sai dữ liệu

[QUALITY & TEST]
- Test hiện có: unit cho invoiceService, chưa có integration cho export
- Test cần thêm cho thay đổi này: test timezone UTC+7 và DST edge case
- Risk areas cần regression: export batch, lịch sử invoice cũ

[CI/CD CONTEXT]
- CI tool: GitHub Actions
- Pipeline fail/pass hiện tại: pass nhưng chưa có test timezone
- Environment affected: staging
- Yêu cầu release/rollback: deploy sau giờ thấp tải, rollback trong 10 phút nếu CSV sai

[CONSTRAINTS]
- Deadline: hôm nay
- Không được thay đổi: schema DB
- Performance/Security yêu cầu: không tăng thời gian export > 10%

[OUTPUT EXPECTATION]
- Mức chi tiết mong muốn: ngắn gọn, actionable
- Có cần code đầy đủ hay patch ngắn: patch ngắn
- Có cần test command: có
- Có cần checklist release: có
```
