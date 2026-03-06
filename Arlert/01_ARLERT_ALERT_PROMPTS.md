# ARLERT — Alerting / Monitoring / Incident Prompt Kit

> Bộ prompt cho giai đoạn sau deploy: cảnh báo, theo dõi, phản ứng sự cố, và học sau sự cố.

## 1) Alert Rule Design Prompt

```md
Thiết kế alert rules cho dịch vụ: {{SERVICE}}

Context:
- Critical user flows: {{FLOWS}}
- SLO/SLI hiện tại: {{SLO_SLI}}
- Error budget: {{ERROR_BUDGET}}

Yêu cầu output:
1) Danh sách alert theo mức độ Critical/High/Medium
2) Mỗi alert có: metric, threshold, duration, no-data behavior
3) Owner + channel nhận cảnh báo (Slack/Email/Pager)
4) Cách giảm false-positive
```

## 2) Post-Deploy Monitoring Prompt

```md
Vừa deploy phiên bản: {{VERSION}}
Hãy tạo kế hoạch monitoring 60 phút đầu:

- Metric cần theo dõi theo thứ tự ưu tiên
- Ngưỡng rollback tạm thời
- Checkpoint 5-15-30-60 phút
- Tiêu chí kết luận: ổn định / cần rollback
```

## 3) Alert Triage Prompt

```md
Có alert mới:
- Alert name: {{ALERT_NAME}}
- Current value: {{VALUE}}
- Threshold: {{THRESHOLD}}
- Related release: {{RELEASE_INFO}}

Hãy:
1) Đánh giá mức khẩn cấp
2) Khoanh vùng service/module nghi vấn
3) Đề xuất 3 bước xử lý đầu tiên trong 15 phút
4) Quyết định escalate hay tự xử lý
```

## 4) On-call Incident Commander Prompt

```md
Bạn đóng vai Incident Commander cho sự cố: {{INCIDENT}}

Yêu cầu:
1) Tạo timeline cập nhật mỗi 15 phút
2) Chia vai: IC, Comms, Investigator, Fix Owner
3) Quyết định containment action nhanh nhất
4) Checklist khôi phục dịch vụ an toàn
```

## 5) Incident Communication Prompt

```md
Soạn thông báo sự cố cho:
- Nội bộ team kỹ thuật
- Stakeholder sản phẩm
- Người dùng cuối (nếu cần)

Input:
- Impact: {{IMPACT}}
- ETA fix: {{ETA}}
- Workaround: {{WORKAROUND}}

Output cần ngắn, rõ, không gây hoảng loạn.
```

## 6) Runbook Builder Prompt

```md
Tạo runbook cho alert: {{ALERT_NAME}}

Bắt buộc có:
- Mô tả ý nghĩa alert
- Cách xác minh false alarm
- Bước xử lý theo mức độ
- Điều kiện rollback/escalate
- Lệnh/đường dẫn log/dashboard cần mở
```

## 7) Alert Noise Reduction Prompt

```md
Các alert sau đang noisy:
{{NOISY_ALERT_LIST}}

Hãy đề xuất:
1) Điều chỉnh threshold/window
2) Grouping/suppression strategy
3) Alert cần xóa hoặc hạ mức
4) Cách đo hiệu quả giảm noise sau 1 tuần
```

## 8) Post-Incident Learning Prompt

```md
Viết post-incident learning cho sự cố: {{INCIDENT_ID}}

Format:
- What happened
- Customer impact
- Root cause
- Detection gap
- Response gap
- Action items (owner + deadline)
```

## 9) Reliability Backlog Prompt

```md
Từ các incident 30 ngày gần nhất, hãy đề xuất reliability backlog:
- Top 5 hạng mục giảm rủi ro cao nhất
- Effort ước lượng (S/M/L)
- Ưu tiên theo impact x effort
- Hạng mục nào nên vào sprint kế tiếp
```
