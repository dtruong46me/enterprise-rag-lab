# Proposal: RAG hỏi đáp trên báo cáo thường niên

Trạng thái: bản nháp. Chi tiết về dữ liệu và cách chấm nằm ở [challenge.md](challenge.md).

## 1. Vấn đề

Báo cáo thường niên dài hàng trăm trang, nhiều bảng số, và mỗi công ty trình bày một kiểu. Tìm thủ công một con số thì chậm. Hỏi thẳng LLM thì dễ nhận về con số nghe hợp lý nhưng sai, và không có nguồn để kiểm tra.

Dự án xây một hệ thống trả lời đúng kiểu dữ liệu, kèm trang nguồn, và từ chối trả lời khi tài liệu không có thông tin.

## 2. Mục tiêu

| Chỉ số (đủ 100 câu Round 2) | Không RAG | Mục tiêu | Hạng 1 |
|---|---|---|---|
| Score | 100,9 | **≥ 115** | 123,7 |
| G, độ chính xác đáp án | 60% | ≥ 75% | 81,8% |
| Đúng ở 17 câu `number` có giá trị | 0% | ≥ 50% | 59% |
| Đúng ở 45 câu `N/A` | 100% | ≥ 90% | 91% |

Hai dòng cuối phải đạt cùng lúc. Nếu chỉ nhìn Score, một hệ thống lạm dụng `N/A` vẫn có vẻ tốt.

**Ngoài phạm vi:** giao diện web, phân quyền người dùng, tiếng Việt, fine-tune model, toàn bộ 46 GB báo cáo.

## 3. Giải pháp

```mermaid
flowchart LR
    subgraph A[Nạp dữ liệu, chạy một lần]
        PDF --> Parse[Parse theo trang] --> Chunk[Chia chunk] --> Index[(Index + metadata)]
    end
    subgraph B[Trả lời]
        Q[Câu hỏi + kind] --> Route[Tìm công ty] --> Ret[Retrieve] --> Page[Lấy cả trang] --> Rerank --> LLM[LLM, output theo schema] --> Val[Kiểm tra] --> Out[submission.json]
    end
    Index --> Ret
```

| Bước | Lựa chọn ban đầu | Lý do |
|---|---|---|
| Parse | Docling, giữ bảng dạng Markdown và số trang vật lý | Con số chủ yếu nằm trong bảng; cần số trang để trích dẫn |
| Chunk | 300 token, chồng 50, không vượt ranh giới trang | Mỗi chunk thuộc đúng một trang |
| Tìm công ty | So khớp tên trong câu hỏi với `subset.csv`, rồi lọc theo SHA1 | Câu hỏi luôn nêu tên công ty, nên thu hẹp được từ 100 xuống 1 tài liệu |
| Retrieve | Vector search; thử thêm BM25 | BM25 có thể giúp với thuật ngữ như "Tier 1 capital ratio" |
| Lấy cả trang | Tìm bằng chunk, đưa LLM cả trang | Giữ tiêu đề bảng, đơn vị và năm |
| Rerank | LLM chấm độ liên quan, giữ khoảng 10 trang | Giảm nhiễu |
| Trả lời | Prompt riêng cho từng `kind`, structured output gồm lập luận, giá trị, trang | Đúng định dạng và dễ tìm lỗi |
| Kiểm tra | Chỉ nhận trang có trong context; chuẩn hóa đơn vị (nghìn, triệu) | Tránh trích dẫn bịa và sai bậc độ lớn |

**Câu so sánh:** tách thành một câu hỏi con cho mỗi công ty, sau đó so sánh các con số. Công ty báo cáo bằng tiền tệ khác thì bị loại, không quy đổi. Trang nguồn của cả 5 công ty vẫn phải giữ trong `references`, vì đáp án chấm cả 5 nhóm.

Thiết kế này dựa trên [giải pháp thắng cuộc của Ilya Rice](https://github.com/IlyaRice/RAG-Challenge-2) (Docling, chunk 300/50, chọn tài liệu theo tên công ty, lấy cả trang, LLM rerank, structured output). Bản đạt 123,7 không dùng bước chuyển bảng thành text; bản v.5 có dùng thì đạt 120,3. Do đó bước này không nằm trong thiết kế ban đầu.

## 4. Đánh giá

**Chia dữ liệu.** 100 câu được chia thành 50 câu dev và 50 câu test, cân bằng theo `kind` và theo việc đáp án có phải `N/A` hay không. Chỉ xem lỗi và sửa prompt trên dev. Chỉ chạy test ở cuối mỗi mốc. 8 câu so sánh dùng chung nhiều công ty nên xếp hết vào một phía.

**Chỉ số ghi lại ở mỗi lần chạy:**

| Lớp | Chỉ số | Trả lời câu hỏi |
|---|---|---|
| Retrieval | Recall@k theo trang, trên các câu có trang chuẩn | Có tìm thấy trang đúng không? |
| Đáp án | G theo `kind`, tách `N/A` và có giá trị | Có trả lời đúng không? |
| Bịa | Tỷ lệ câu `N/A` mà hệ thống vẫn đưa ra giá trị | Có biết từ chối không? |
| Từ chối nhầm | Tỷ lệ câu có giá trị mà hệ thống trả `N/A` | Có từ chối quá nhiều không? |
| Trích dẫn | R | Có đúng nguồn không? |
| Vận hành | Thời gian và chi phí mỗi câu | Có dùng được trong thực tế không? |

Recall@k tách lỗi tìm kiếm khỏi lỗi của LLM, nên là chỉ số xem đầu tiên khi có câu sai.

**Thí nghiệm**, mỗi lần chỉ đổi một yếu tố:

1. `pdftotext` so với Docling
2. Vector so với BM25 so với kết hợp
3. Đưa chunk so với đưa cả trang
4. Có và không có rerank
5. Hai LLM khác nhau trên cùng context

Với 50 câu dev, chênh lệch 1–2 câu có thể là ngẫu nhiên. Nên so từng câu đổi từ sai sang đúng và ngược lại, thay vì chỉ so tổng điểm.

## 5. Các mốc

| Mốc | Việc cần làm | Hoàn thành khi |
|---|---|---|
| M0. Bộ chấm | Tải dữ liệu, gói lại script chấm, thêm chỉ số tách nhóm | Tái tạo được 100,9 (không RAG) và 123,7 (hạng 1) |
| M1. Baseline | `pdftotext`, vector search, một LLM | Có submission hợp lệ cho 100 câu và Recall@k |
| M2. Retrieval | Docling, lấy cả trang, BM25, rerank | Recall@10 trên dev ≥ 85% |
| M3. Trả lời | Prompt theo `kind`, kiểm tra đơn vị, câu so sánh | Đạt mục tiêu ở mục 2 |
| M4. Báo cáo | Bảng thí nghiệm, phân tích câu sai | Người khác chạy lại được từ README |

M0 đi trước vì mọi quyết định sau đó đều dựa vào điểm số.

## 6. Rủi ro

| Rủi ro | Cách xử lý |
|---|---|
| Sai đơn vị (báo cáo ghi "in thousands") | Lấy cả trang; bắt LLM trả riêng đơn vị và hệ số |
| Lệch số trang 1 đơn vị | Lưu `page_index` từ 0 ngay khi parse; test với một trang đã biết |
| Lạm dụng `N/A` | Theo dõi tỷ lệ từ chối nhầm |
| Quá khớp với 100 câu | Chia dev/test; không viết luật riêng cho từng câu |
| Đáp án chuẩn sai | Ghi lại câu nghi ngờ; không sửa đáp án khi báo cáo Score |
| Parse chậm (14.454 trang) | Lưu kết quả parse; phát triển trên 20 PDF ở `samples/` trước |

## 7. Cần quyết định

1. **LLM và embedding:** dùng API hay chạy local? Lựa chọn này quyết định chi phí và phần cứng. Đề xuất: dùng API cho M1–M3, sau đó thử model local như một thí nghiệm.
2. **Máy parse PDF:** có GPU không? Nếu không, đo tốc độ Docling trên 20 PDF mẫu trước khi parse cả bộ.
3. **Ngân sách API và thời hạn:** chưa có, nên proposal này chưa gắn ngày cho các mốc.
