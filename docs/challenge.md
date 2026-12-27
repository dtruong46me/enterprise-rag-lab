# Bài toán: Enterprise RAG Challenge, Round 2

Nguồn: [trustbit/enterprise-rag-challenge](https://github.com/trustbit/enterprise-rag-challenge), commit `a4abdb9`. Các số ghi *(tự đo)* được tính từ file trong repo đó, không phải số do ban tổ chức công bố.

## 1. Mục tiêu của cuộc thi

Đo xem một hệ thống hỏi đáp trên tài liệu doanh nghiệp trả lời đúng đến đâu và bịa bao nhiêu. Công nghệ sử dụng là tùy chọn. Hệ thống phải:

1. Nạp một bộ báo cáo thường niên dạng PDF.
2. Nhận danh sách câu hỏi và trả lời đúng kiểu dữ liệu yêu cầu.
3. Chỉ ra trang PDF chứng minh câu trả lời.
4. Trả lời `N/A` khi tài liệu không có thông tin.

Repo gốc chỉ có dữ liệu, bộ sinh câu hỏi và script chấm. Nó **không có** hệ thống RAG mẫu.

## 2. Dữ liệu

| Bộ | PDF | Câu hỏi | Đáp án | Nên dùng để |
|---|---|---|---|---|
| `round2/` | 100 | 100 | Có | Đánh giá chính |
| `round2/samples/` | 20 | 40 | Không | Thử pipeline |
| `round1/` | 20 | 40 | Có | Tham khảo (kiểu câu hỏi và cách chấm khác) |

Bộ `round2/`:

- 505 MB, 14.454 trang; ngắn nhất 11 trang, trung vị 123, dài nhất 1.043 *(tự đo)*.
- Khoảng 48 triệu ký tự, ước tính 12 triệu token nếu tính 4 ký tự/token *(tự đo)*.
- 296 trang gần như không có text (dưới 50 ký tự). Đó có thể là trang trống, ảnh hoặc bản scan, cần kiểm tra trước khi quyết định dùng OCR *(tự đo)*.
- Tiền tệ chính: USD 70, AUD 10, EUR 10, GBP 8, CAD 2.
- Tên file là mã SHA1. `subset.csv` ánh xạ SHA1 sang tên công ty, ngành và tiền tệ.

### Link và vị trí file

Dữ liệu nằm ngay trong repo của cuộc thi, không cần đăng ký hay tải từ nơi khác.

| File | Nội dung |
|---|---|
| [`round2/pdfs/`](https://github.com/trustbit/enterprise-rag-challenge/tree/main/round2/pdfs) | 100 PDF, tên file là `<sha1>.pdf` |
| [`round2/questions.json`](https://github.com/trustbit/enterprise-rag-challenge/blob/main/round2/questions.json) | 100 câu hỏi (input) |
| [`round2/answers.json`](https://github.com/trustbit/enterprise-rag-challenge/blob/main/round2/answers.json) | Đáp án và trang chứng minh, chỉ dùng để chấm |
| [`round2/subset.csv`](https://github.com/trustbit/enterprise-rag-challenge/blob/main/round2/subset.csv) | SHA1, tên công ty, ngành, tiền tệ của 100 PDF |
| [`round2/submissions/`](https://github.com/trustbit/enterprise-rag-challenge/tree/main/round2/submissions) | 167 bài nộp của các đội |
| [`round2/samples/`](https://github.com/trustbit/enterprise-rag-challenge/tree/main/round2/samples) | 20 PDF và 40 câu hỏi để thử |
| [`rank.py`](https://github.com/trustbit/enterprise-rag-challenge/blob/main/rank.py) | Script chấm |

`round2/dataset.json` chỉ là **metadata** của 7.747 báo cáo, không phải PDF. Toàn bộ 46 GB PDF gốc không được ban tổ chức chia sẻ; dự án này không cần đến chúng.

### Tải về

Chạy ở thư mục gốc của `enterprise-rag-lab`. Các lệnh này chỉ tải phần cần cho Round 2 (khoảng 0,9 GB trên đĩa):

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/trustbit/enterprise-rag-challenge data/enterprise-rag-challenge
```

```bash
git -C data/enterprise-rag-challenge sparse-checkout set --no-cone '/*.py' '/round2/*.json' '/round2/*.csv' '/round2/pdfs/'
```

PDF sẽ nằm ở `data/enterprise-rag-challenge/round2/pdfs/`. Thư mục `data/` đã có trong `.gitignore`. Muốn có thêm `samples/` và `submissions/` thì clone cả repo (khoảng 1,3 GB).

## 3. Câu hỏi

Câu hỏi được sinh tự động từ template trong `main.py`.

| Kiểu | Số câu | Trong đó đáp án là `N/A` | Ví dụ |
|---|---|---|---|
| `number` | 58 | 41 | *What was the Gross margin (%) for INMUNE BIO INC. …?* |
| `boolean` | 24 | 0 | *Did Downer EDI Limited announce a share buyback plan …?* |
| `name` | 9 | 1 | *Which of the companies had the lowest total assets in EUR …?* |
| `names` | 9 | 3 | *Which leadership positions changed at Datalogic …?* |

- **45/100 câu có đáp án `N/A`.** Nhiều câu cố tình không hợp lý, ví dụ hỏi thị phần phòng vé của một công ty đào tạo.
- 8 câu yêu cầu so sánh 5 công ty, nên phải đọc nhiều tài liệu.
- 92 câu còn lại chỉ hỏi về một công ty và nêu rõ tên. Có thể chọn đúng tài liệu trước khi tìm kiếm.

## 4. Input và output

**Input**: PDF và `questions.json`:

```json
[
  {
    "text": "Did Liberty Broadband Corporation announce a share buyback plan in the annual report? If there is no mention, return False.",
    "kind": "boolean"
  }
]
```

**Output**: một file submission:

```json
{
  "team_email": "you@example.com",
  "submission_name": "baseline-v1",
  "signature": "local-baseline-v1",
  "time": "2025-02-27, 13:00:00",
  "answers": [
    {
      "question_text": "Did Liberty Broadband Corporation announce a share buyback plan in the annual report? If there is no mention, return False.",
      "kind": "boolean",
      "value": true,
      "references": [
        { "pdf_sha1": "446545ae548543d8744f8d885ff75face3424ba4", "page_index": 6 }
      ]
    }
  ]
}
```

| Kiểu | Định dạng `value` |
|---|---|
| `number` | Số thuần: `122333`. Không dùng `122k` hay `122,333` |
| `name` | Một chuỗi |
| `names` | Danh sách chuỗi |
| `boolean` | `true` hoặc `false` |
| Mọi kiểu | `"N/A"` (viết hoa) khi không đủ thông tin |

- `page_index` **đếm từ 0** theo trang vật lý của PDF. Trang thứ 7 có `page_index` là 6. Không dùng số in ở chân trang.
- `question_text` phải khớp nguyên văn vì script chấm ghép câu theo trường này.
- `signature` và `time` không có trong schema ở README gốc, nhưng `rank.py` bắt buộc phải có.

## 5. Cách chấm

`rank.py` so submission với `round2/answers.json`. Mỗi câu có hai điểm, đều từ 0 đến 1.

**G, đúng đáp án:**

| Kiểu | Điều kiện được điểm |
|---|---|
| `number` | Sai lệch dưới 1% |
| `name`, `boolean` | Khớp chuỗi, không phân biệt hoa thường |
| `names` | Jaccard: số tên trùng / tổng số tên khác nhau của cả hai bên |
| `N/A` | Cả hai bên cùng là `N/A` |

**R, đúng trang nguồn:** bắt đầu từ 1, trừ 0,1 cho mỗi trang trích dẫn sai, trừ 0,25 cho mỗi nhóm bằng chứng bị thiếu, không xuống dưới 0. Câu so sánh có 5 nhóm bằng chứng, mỗi công ty một nhóm.

```
Score = G + R / 2        (100 câu, tối đa 100 + 50 = 150)
```

`G` là độ chính xác câu trả lời theo %. Ví dụ đội thắng cuộc có G = 81,8 và R = 83,8, nên Score = 123,7.

### Chạy script chấm

`rank.py` cần `pandas`, `pydantic`, `rich`. Đặt file submission vào `round2/submissions/` rồi chạy ở thư mục gốc của repo cuộc thi:

```bash
python rank.py
```

Lệnh này in bảng xếp hạng và ghi đè `round2/ranking.csv`.

## 6. Mốc so sánh

| Hệ thống | G | R | Score |
|---|---|---|---|
| Luôn trả lời `N/A` *(tự đo)* | 45,0 | 81,8 | 85,9 |
| `N/A`, riêng boolean luôn `False` *(tự đo)* | 54,0 | 81,8 | 94,9 |
| **`N/A`, riêng boolean luôn `True`** *(tự đo)* | 60,0 | 81,8 | **100,9** |
| Hạng 10 trên leaderboard các đội | 67,0 | 82,8 | 108,4 |
| Hạng 1 (Ilia Ris, o3-mini) | 81,8 | 83,8 | 123,7 |

**Không đọc tài liệu nào vẫn được 100,9 điểm.** Vì vậy không nên chỉ báo cáo Score. Phải tách kết quả theo câu có đáp án và câu `N/A`.

Độ chính xác G theo nhóm *(tự đo)*:

| Nhóm | Số câu | Hạng 1 | Trung bình 20 submission đầu bảng |
|---|---|---|---|
| `number`, đáp án `N/A` | 41 | 98% | 91% |
| `number`, có giá trị | 17 | **59%** | **50%** |
| `boolean` | 24 | 88% | 78% |
| `name`, có giá trị | 8 | 88% | 78% |
| `names`, có giá trị | 6 | 47% | 36% |

Phần khó nhất là trích đúng con số và danh sách tên. (Một đội có thể có nhiều submission trong nhóm 20.)

## 7. Lưu ý

1. **`ranking.csv` trong repo gốc đã cũ.** File này ghi hạng 1 là 122,2 vì có một câu bị tính là thiếu ở mọi đội. Chạy lại `rank.py` cho 123,7, khớp với `leaderboard.png` *(tự đo)*.
2. **Đáp án chưa hoàn hảo**, chính ban tổ chức cũng nói vậy. Có 3 câu không submission nào trong 20 submission đầu bảng được điểm. Khi sai những câu này, nên mở PDF kiểm tra lại.
3. **Script chấm sai với số 0 và số âm.** Điều kiện `abs(pred - actual) < 0.01 * actual` không bao giờ đúng khi `actual ≤ 0`. 100 câu hiện tại không bị ảnh hưởng, nhưng cần sửa nếu tự thêm câu hỏi (ví dụ công ty lỗ).
4. **Các cột `has_*` trong `subset.csv` không nên đưa vào hệ thống.** Bộ sinh câu hỏi dùng chúng để chọn công ty. Dùng chúng để trả lời là rò rỉ thông tin.
5. **Cả 8 câu so sánh đều hỏi "lowest" bằng EUR, và 7 câu có đáp án là Datalogic.** Làm đúng nhóm này chưa chứng minh hệ thống so sánh tốt.
6. **100 câu là ít.** Với độ chính xác 80%, khoảng tin cậy 95% rộng khoảng ±8 điểm %. Chênh lệch 2–3 câu giữa hai phiên bản chưa đủ để kết luận.
