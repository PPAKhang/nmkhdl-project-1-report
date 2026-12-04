# Introduction to Data Science — arXiv Project

**Group 18 — Milestone Report**

Báo cáo trình bày quy trình thu thập, phân tích cấu trúc, chuẩn hóa và đối sánh tài liệu tham khảo từ arXiv qua ba milestone.

## Phạm vi báo cáo

Các kết quả định lượng trong phần này được ghi nhận từ shard của Member 5. Đây không phải số liệu tổng hợp của toàn bộ nhóm hoặc toàn bộ 25.000 paper IDs. Những kết quả ở cấp nhóm chỉ được kết luận khi có dữ liệu tổng hợp và bằng chứng kiểm định tương ứng.

## Trạng thái các milestone

- **Milestone 1 — Data collection:** Hoàn thành discovery, source crawling và reference crawling cho shard Member 5 với 5.000 paper IDs.
- **Milestone 2 — Parsing and standardization:** Hoàn thành parsing và xuất các bảng papers, references, elements, hierarchy và bibtex.
- **Milestone 3 — Matching:** Thực hiện manual labeling, automatic labeling, publication-level split, huấn luyện và đánh giá sáu mô hình; hoàn thành xuất và kiểm định prediction dataset.

## Kết quả chính của Member 5

| Hạng mục | Kết quả |
|---|---:|
| Publications | 5.000 |
| References | 92.563 |
| Elements | 2.170.295 |
| Hierarchy records | 3.073.796 |
| BibTeX entries | 1.206.910 |
| Manual labels | 100 |
| Automatic labels | 57.679 |
| Prediction rows (final export) | 58.052 |
| Prediction shards | 12 |

Manual labels và automatic labels là thống kê của quá trình gán nhãn; prediction rows là số bản ghi trong dataset xuất cuối cùng. Hai loại số liệu này không được xem là cùng một đại lượng.

Dataset và các artifact M3 của Member 5 được lưu tại [Hugging Face — Member 5](https://huggingface.co/datasets/HollamickDawn/nmkhdl-project-1-member-5).
