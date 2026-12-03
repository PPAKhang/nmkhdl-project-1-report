# Huấn luyện và đánh giá mô hình

## 1. Các mô hình

Pipeline thử nghiệm heuristic ranker, pairwise logistic, hai cấu hình logistic regression, random forest và histogram gradient boosting.

## 2. Chỉ số đánh giá

MRR@5 đo thứ hạng nghịch đảo của kết quả đúng trong năm ứng viên đầu tiên. Hit rate@5 đo tỷ lệ truy vấn có kết quả đúng xuất hiện trong top 5.

## 3. Kết quả

| Model | Valid MRR@5 | Test MRR@5 |
|---|---:|---:|
| Heuristic ranker | 0,2503 | 0,2590 |
| Pairwise logistic | 0,2505 | 0,2589 |
| Logistic C=1.0 | 0,2505 | 0,2590 |
| Logistic C=0.2 | 0,2505 | 0,2590 |
| Random forest | 0,2505 | 0,2590 |
| Histogram gradient boosting | 0,2504 | 0,2589 |

Pipeline chọn `pairwise_logistic`. Tuy nhiên, chênh lệch giữa các mô hình rất nhỏ, do đó kết quả chưa chứng minh được ưu thế rõ rệt của mô hình học máy so với baseline heuristic.

Báo cáo đánh giá đầy đủ được lưu trong `m3_eval_report.json`.
