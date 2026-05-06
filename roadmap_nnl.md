# Checkpoint 2: Roadmap Now/Next/Later
**Dự án: Medical VLM Copilot**

## NOW
**Vấn đề:** Bác sĩ chẩn đoán hình ảnh đang bị quá tải (chỉ có 2-3 phút/ca), dẫn đến nguy cơ sai sót cao và tốn quá nhiều thời gian cho việc nhập liệu lâm sàng thủ công.
**Đang giải quyết:** Tự động hóa quy trình nhập liệu bằng AI Scanner (Laser effect) và hệ thống VLM dự thảo báo cáo X-quang sơ bộ trong 5 giây để bác sĩ chỉ việc kiểm duyệt và ký tên.

## NEXT
**Vấn đề:** Bác sĩ gặp khó khăn trong việc đối chiếu nhanh các phát hiện trong báo cáo của AI với hình ảnh thực tế, đồng thời AI chưa thích nghi được với văn phong/quy chuẩn riêng của từng bệnh viện.
**Sẽ làm:** Triển khai tính năng Interactive ROI (hover text để highlight vùng tổn thương trên ảnh) và xây dựng hệ thống RAG để AI "học" từ các bản hiệu chỉnh thực tế của bác sĩ.

## LATER
**Vấn đề:** Quy trình chẩn đoán hình ảnh hiện tại vẫn tách biệt, chưa tận dụng được tối đa các kênh giao tiếp rảnh tay (voice) và dữ liệu bệnh sử đa phương thức.
**Có thể làm:** Nghiên cứu trợ lý giọng nói AI (Voice AI) chuyên dụng cho phòng tối và tính năng hội chẩn đa phương thức (Multimodal analysis). *(Lưu ý: Có thể loại bỏ nếu RICE score không cải thiện).*
