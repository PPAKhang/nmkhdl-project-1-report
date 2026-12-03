# Milestone 3: Matching và dự đoán tài liệu tham khảo

## 1. Mục tiêu

Milestone 3 xây dựng quy trình đối sánh tài liệu tham khảo giữa các mục BibTeX và các bài báo arXiv đã thu thập. Quy trình gồm gán nhãn, chia tập dữ liệu, huấn luyện và đánh giá mô hình, sau đó xuất kết quả dự đoán.

## 2. Phạm vi dữ liệu

Báo cáo này trình bày kết quả shard cá nhân Member 5, gồm 5.000 bài báo thuộc phạm vi đã phân công ở M1.

Dữ liệu đầu vào sử dụng các bảng BibTeX và references được tạo ở M2, kết hợp nhãn thủ công và nhãn tự động.

## 3. Kết quả gán nhãn

| Loại nhãn | Số lượng |
|---|---:|
| Manual labels | 100 |
| Publications được gán nhãn thủ công | 5 |
| Automatic labels | 57.679 |
| Publications được gán nhãn tự động | 600 |
| Automatic matches | 12.079 |
| Tỷ lệ automatic match | 20,94% |

Mỗi publication trong tập manual có 20 nhãn. Hai tập publication manual và automatic không giao nhau.

Tỷ lệ automatic match được tính trên tổng số automatic labels. Đây là tỷ lệ nhãn có đối sánh arXiv, không phải độ chính xác của mô hình.

## 4. Chia tập dữ liệu

Dữ liệu được chia theo publication để tránh các entries thuộc cùng một bài báo xuất hiện ở nhiều partition.

| Partition | Tổng publications | Manual | Automatic |
|---|---:|---:|---:|
| Train | 483 | 3 | 480 |
| Valid | 61 | 1 | 60 |
| Test | 61 | 1 | 60 |

Seed sử dụng: `42`.

## 5. Huấn luyện và lựa chọn mô hình

Quy trình thử nghiệm sáu phương pháp:

- Heuristic ranker
- Pairwise logistic
- Logistic regression với C = 1.0
- Logistic regression với C = 0.2
- Random forest
- Histogram gradient boosting

Mô hình được lựa chọn tự động dựa trên kết quả validation. Kết quả lựa chọn là `pairwise_logistic`.

## 6. Kết quả đánh giá

| Model | Valid MRR@5 | Test MRR@5 |
|---|---:|---:|
| Heuristic ranker | 0,2503 | 0,2590 |
| Pairwise logistic | 0,2505 | 0,2589 |
| Logistic C=1.0 | 0,2505 | 0,2590 |
| Logistic C=0.2 | 0,2505 | 0,2590 |
| Random forest | 0,2505 | 0,2590 |
| Histogram gradient boosting | 0,2504 | 0,2589 |

Các mô hình có kết quả rất gần nhau. Pairwise logistic được chọn theo tiêu chí validation của pipeline, nhưng mức cải thiện so với heuristic ranker rất nhỏ. Vì vậy, chưa có cơ sở để kết luận mô hình học được ưu thế đáng kể.

## 7. Kết quả dự đoán

| Chỉ tiêu | Kết quả |
|---|---:|
| Tổng prediction rows | 57.779 |
| Số Parquet shards | 12 |
| Tổng dung lượng | Khoảng 1,74 MB |
| Kiểm định predictions | Passed |
| Model artifact | `matching_model.pkl` |

Các predictions được lưu thành các Parquet shards trong thư mục `tables/predictions` của data repository cá nhân.

## 8. Artifact

Các artifact M3 được lưu trong Hugging Face Dataset:

- `reports/member-5/manual_labels.json`
- `reports/member-5/auto_labels.json`
- `reports/member-5/split_manifest.json`
- `reports/member-5/m3_eval_report.json`
- `reports/member-5/matching_model.pkl`
- `data/predictions/`

Dataset: [Member 5 — arXiv Project](https://huggingface.co/datasets/HollamickDawn/nmkhdl-project-1-member-5)
