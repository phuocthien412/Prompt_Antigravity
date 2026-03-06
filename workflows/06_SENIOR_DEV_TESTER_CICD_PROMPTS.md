# Senior Dev + Tester + CI/CD Prompt Kit

## 1) Senior Dev Architecture Review

```md
Đứng ở vai trò Senior Dev, hãy review giải pháp này:
{{SOLUTION}}

Yêu cầu output:
1) Architecture fit với yêu cầu nghiệp vụ
2) Trade-off chính (performance, complexity, maintainability)
3) Technical debt có thể phát sinh
4) Khuyến nghị triển khai theo mức ưu tiên P0/P1/P2
```

## 2) Senior Dev Code Review Gate

```md
Hãy review changeset như một Senior Reviewer:
{{CHANGESET}}

Checklist:
- Correctness
- Security cơ bản
- Error handling
- Readability/maintainability
- Backward compatibility

Output:
- Blocking issues
- Non-blocking suggestions
- Quyết định: Approve / Request Changes
```

## 3) Senior Dev Delivery Plan

```md
Tôi cần ship feature: {{FEATURE}}
Hãy chia kế hoạch delivery theo 3 pha:
1) Build
2) Stabilize
3) Release

Mỗi pha cần có:
- Mục tiêu
- Deliverables
- Risk chính
- Tiêu chí hoàn thành
```

## 4) Tester Test Plan Builder

```md
Đứng ở vai trò tester, tạo test plan cho: {{FEATURE_OR_FIX}}

Bao gồm:
1) Scope test (in/out)
2) Test matrix theo module
3) Priority test case (P0/P1/P2)
4) Test data cần chuẩn bị
5) Entry/Exit criteria
```

## 5) Tester Bug Report Enhancer

```md
Chuẩn hóa bug report sau:
{{RAW_BUG_NOTE}}

Format đầu ra:
- Title
- Environment
- Steps to reproduce
- Expected / Actual
- Severity / Priority
- Attachments cần bổ sung
```

## 6) Tester UAT Prompt

```md
Tạo checklist UAT cho release: {{RELEASE_SCOPE}}

Yêu cầu:
- Các scenario nghiệp vụ cốt lõi
- Điều kiện pass/fail từng scenario
- Dữ liệu test cho user thật
- Mẫu ghi nhận feedback nhanh
```

## 7) Tester Regression Gate Prompt

```md
Từ thay đổi này: {{CHANGE}}
Hãy tạo regression gate cho tester gồm:
- Test areas bắt buộc retest
- Cases có rủi ro cao
- Smoke test tối thiểu trước release
- Exit criteria rõ ràng (pass/fail)
```

## 8) CI/CD Pipeline Design Prompt

```md
Thiết kế pipeline CI/CD cho dự án:
- Stack: {{STACK}}
- Branching model: {{BRANCH_MODEL}}
- Environments: {{ENV_LIST}}

Pipeline cần có:
1) Lint + Unit Test
2) Build
3) Security scan cơ bản
4) Deploy staging
5) Manual/Auto approval cho production

Output thêm:
- Trigger rules theo branch
- Cache strategy
- Artifact strategy
```

## 9) CI/CD Release Readiness Prompt

```md
Đánh giá release readiness cho phiên bản: {{VERSION}}

Kiểm tra:
- Pipeline pass rate
- Open bugs theo severity
- Test coverage khu vực thay đổi
- Migration/rollback readiness

Kết luận:
- Go / No-Go
- Điều kiện bắt buộc trước khi Go
```

## 10) CI/CD Release Quality Gate Prompt

```md
Bạn là người giữ quality gate trước release.
Hãy đánh giá thay đổi này: {{CHANGESET}}

Output bắt buộc:
1) Must-pass checks (lint/test/build/security)
2) Risk level: Low/Medium/High + lý do
3) Go/No-Go recommendation
4) Checklist trước khi merge/release
```

## 11) CI/CD Triage Lỗi Pipeline Prompt

```md
CI đang fail với thông tin:
- Pipeline: {{PIPELINE_NAME}}
- Stage fail: {{STAGE}}
- Error log: {{ERROR_LOG}}
- Commit range: {{COMMITS}}

Hãy:
1) Phân loại lỗi (test flake, env, code regression, config)
2) Chỉ ra nguyên nhân khả dĩ nhất
3) Đề xuất fix nhanh nhất để khôi phục pipeline xanh
4) Nêu fix gốc để tránh tái diễn
```

## 12) CI/CD Rollback Playbook Prompt

```md
Tạo rollback playbook cho release: {{RELEASE}}

Yêu cầu:
1) Trigger rollback conditions
2) Các bước rollback cụ thể
3) Data consistency checks
4) Communication template cho team/stakeholder
5) Post-rollback verification
```

## 13) Hotfix Flow Prompt

```md
Xây quy trình hotfix production tối giản nhưng an toàn.

Bao gồm:
- Nhánh hotfix và quy tắc merge back
- CI checks tối thiểu bắt buộc
- Người approve
- Cách verify sau deploy
- Post-incident note bắt buộc
```

## 14) Alerting Handoff Prompt (Arlert)

```md
Tôi cần nối kết phần release với alerting.
Hãy tạo handoff checklist sang bộ Arlert gồm:
- Alert rules cần bật cho feature này
- SLO/SLI theo dõi sau deploy
- Ngưỡng cảnh báo và owner nhận cảnh báo
- Runbook link cho từng alert quan trọng

Tham chiếu prompt chi tiết ở: Arlert/01_ARLERT_ALERT_PROMPTS.md
```