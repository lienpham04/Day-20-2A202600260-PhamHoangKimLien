# Day 17 Submission (Medical VLM Copilot)
## Student: Phạm Hoàng Kim Liên - 2A202600260

## 1. MVP Boundary Sheet
- **In-Scope:**
  - AI Draft Reporting (X-Ray): Tự động nháp báo cáo X-quang lồng ngực/xương.
  - Interactive ROI: Click vào mô tả text -> highlight vùng tổn thương tương ứng.
  - Smart Upload: Xử lý file DICOM và map dữ liệu lâm sàng.
- **Out-of-Scope:** 
  - Chẩn đoán CT/MRI (Phức tạp hơn, để sau).
  - Tích hợp trực tiếp vào máy chụp (Hardware dependency).

## 2. PRD Skeleton
- **Problem:** Bác sĩ mất quá nhiều thời gian cho việc soạn thảo báo cáo hành chính, giảm thời gian tập trung vào các ca bệnh khó.
- **User Story:** "Là một bác sĩ CĐHA, tôi muốn nhận được một bản nháp báo cáo X-quang đầy đủ trong 5 giây sau khi mở ảnh để tôi chỉ việc kiểm tra và ký tên, giúp tôi giảm 60% thời gian xử lý mỗi ca."
- **AI Fallback:** Nếu Confidence < 70%, AI sẽ hiển thị cảnh báo: "Dấu hiệu không rõ ràng, yêu cầu bác sĩ kiểm tra kỹ vùng [X]".

## 3. Hypothesis Table
- **Hypothesis:** "Nếu bác sĩ dùng AI nháp báo cáo, thời gian xử lý trung bình sẽ giảm từ 3 phút xuống còn dưới 1.5 phút."
- **Success Metric:** Time-per-case giảm ≥ 50%. Tỷ lệ chấp nhận bản nháp ≥ 85%.

## 4. PMF Scorecard
- **Aha Moment:** Khi bác sĩ vừa mở ảnh DICOM lên, một bản nháp báo cáo chuyên sâu đã hiện sẵn ở cột bên phải với đầy đủ các mô tả giải phẫu chính xác.
- **Actionable Metric:** % báo cáo AI được ký duyệt mà không cần sửa quá 30% nội dung.

## 5. AI Critique Log
- AI chỉ ra rằng việc tích hợp RAG vào văn phong y tế rất khó vì dữ liệu y tế nhạy cảm.
- Giải pháp: Sử dụng Private Cloud và kỹ thuật Anonymization trước khi đưa vào Vector DB.
