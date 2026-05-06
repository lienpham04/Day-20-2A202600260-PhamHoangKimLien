# Checkpoint 4: Dependency Map & Critical Path
**Dự án: Medical VLM Copilot**

## 1. External Dependencies

| Dependency | Tier | Fallback Strategy |
|---|---|---|
| **OpenAI / Foundation VLM** | 🔴 Tier 1 | Switch sang Anthropic Claude hoặc Gemini 1.5 Pro qua abstraction layer (đã code & test sẵn). |
| **Bệnh viện (HIS/PACS API)** | 🟡 Tier 2 | Dùng giải pháp "Smart Upload" thủ công (drag & drop file DICOM) làm phương án dự phòng. |
| **HIPAA / Data Privacy** | 🔴 Tier 1 | Triển khai mô hình Local LLM (Llama 3 / Qwen) trên server riêng của bệnh viện. |

## 2. Critical Path

**Critical Path Sequence:** 
`DICOM Data Pipeline → Data Anonymization → VLM Fine-tuning → UI Integration → Pilot Launch`

*Lưu ý: DICOM Data Pipeline là task blocking quan trọng nhất. Launch sẽ trễ tương ứng nếu task này không hoàn thành đúng hạn.*
