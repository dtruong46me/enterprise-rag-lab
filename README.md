# enterprise-rag-lab

Hệ thống RAG trả lời câu hỏi trên báo cáo thường niên (PDF) của doanh nghiệp, kèm trích dẫn trang nguồn, và biết trả lời `N/A` khi tài liệu không có thông tin.

Dự án dùng dữ liệu, câu hỏi, đáp án và cách chấm của [Enterprise RAG Challenge, Round 2](https://github.com/trustbit/enterprise-rag-challenge).

> **Trạng thái:** đang lên kế hoạch, chưa có code.

## Tóm tắt

| | |
|---|---|
| **Input** | 100 PDF (14.454 trang) và 100 câu hỏi, mỗi câu có kiểu `number`, `name`, `names` hoặc `boolean` |
| **Output** | File JSON: mỗi câu gồm một giá trị và danh sách trang nguồn |
| **Ground truth** | Có, 100 câu do ban tổ chức soát thủ công |
| **Điểm** | `Score = G + R/2`, tối đa 150 (G: đúng đáp án, R: đúng trang) |
| **Mốc so sánh** | Không cần RAG: 100,9. Đội thắng cuộc: 123,7 |
| **Mục tiêu** | Score ≥ 115 trên đủ 100 câu |

## Dữ liệu

- PDF: [round2/pdfs](https://github.com/trustbit/enterprise-rag-challenge/tree/main/round2/pdfs)
- Câu hỏi: [round2/questions.json](https://github.com/trustbit/enterprise-rag-challenge/blob/main/round2/questions.json)
- Đáp án: [round2/answers.json](https://github.com/trustbit/enterprise-rag-challenge/blob/main/round2/answers.json)

Lệnh tải và mô tả từng file: [docs/challenge.md](docs/challenge.md#link-và-vị-trí-file).

## Tài liệu

- [Mô tả bài toán](docs/challenge.md): dữ liệu, câu hỏi, input/output, cách chấm và các điểm cần lưu ý
- [Proposal](docs/proposal.md): phạm vi, kiến trúc, kế hoạch đánh giá, các mốc, rủi ro

## Giấy phép

Code trong repo này dùng giấy phép MIT. Repo của cuộc thi dùng Apache 2.0.
