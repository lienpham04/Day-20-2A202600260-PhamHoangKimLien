# Day 16 Submission (Medical VLM Copilot)
## Student: Phạm Hoàng Kim Liên - 2A202600260

## 1. Idea reframed
Original idea: Ứng dụng AI hỗ trợ bác sĩ chẩn đoán hình ảnh.
Reframed: Medical VLM Copilot - Giải pháp B2B SaaS giúp bác sĩ chẩn đoán hình ảnh (Radiologists) giảm 60% thời gian soạn thảo báo cáo X-quang bằng công nghệ Vision-Language Model (VLM) và hệ thống RAG tự học theo văn phong bệnh viện.

## 2. Customer / Segment Card
- **Segment name:** Bác sĩ chẩn đoán hình ảnh tại các bệnh viện công/tư quy mô lớn (Vinmec, Bạch Mai, Chợ Rẫy).
- **Operational context:** Bác sĩ làm việc trong phòng tối, đối diện với 200-300 ca chẩn đoán/ngày. Áp lực thời gian khủng khiếp (chỉ có 2-3 phút cho một ca chụp X-quang phổi/xương).
- **Pain moment:** Kiệt sức (burnout) vì phải gõ đi gõ lại những mô tả bệnh lý lặp đi lặp lại. Dễ sai sót khi mệt mỏi.
- **Why now:** Sự bùng nổ của Multimodal LLM (VLM) cho phép hiểu hình ảnh y tế và sinh văn bản báo cáo chuyên môn với độ chính xác cao mà trước đây các model CNN đơn thuần không làm được.

## 3. Need Map
- **Need #1 - Giảm thời gian gõ báo cáo:** Bác sĩ cần một bản nháp báo cáo chính xác ngay khi mở ảnh, thay vì phải gõ từ đầu.
- **Need #2 - Đồng bộ văn phong chuyên môn:** Mỗi bệnh viện có chuẩn mô tả khác nhau, AI cần nói đúng "ngôn ngữ" của đơn vị đó để bác sĩ không mất công sửa lại văn phong.
- **Need #3 - Minh bạch và kiểm chứng:** Bác sĩ cần biết AI dựa vào vùng nào trên ảnh để đưa ra chẩn đoán (Interactive ROI).

## 4. Strategy Statement
Giúp **các bác sĩ chẩn đoán hình ảnh đang quá tải** vượt qua **áp lực soạn thảo báo cáo thủ công** thông qua **Medical VLM Copilot - trợ lý AI có khả năng nháp báo cáo trong 5 giây và học theo văn phong bệnh viện**, khác với **các công cụ AI chỉ phân loại ảnh đơn thuần (CADe/CADx)** bởi vì **chúng tôi kết hợp khả năng hiểu hình ảnh của VLM với hệ thống RAG cá nhân hóa cho từng bệnh viện**.

## 5. Moat Hypothesis
**Moat mechanism:** RAG-based Data Flywheel.
Càng nhiều bác sĩ hiệu chỉnh báo cáo của AI, hệ thống RAG càng thu thập được nhiều cặp "Ảnh - Báo cáo chuẩn của chuyên gia". Điều này tạo ra rào cản kỹ thuật cực lớn vì model của chúng tôi sẽ ngày càng giống "văn phong chuyên gia" của chính bệnh viện đó, khiến đối thủ khó có thể thay thế.

## 6. TAM / SAM / SOM
- **TAM:** $1.2B (Thị trường AI chẩn đoán hình ảnh toàn cầu).
- **SAM:** $100M (Hệ thống 1,200+ bệnh viện tại Việt Nam).
- **SOM:** $2M (Target 20 bệnh viện lớn trong 2 năm đầu).
