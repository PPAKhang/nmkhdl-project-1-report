# Introduction to Data Science — arXiv Project

**Group 18 — Milestone report**

Báo cáo ghi nhận quy trình thu thập, phân tích cấu trúc, chuẩn hóa và đối sánh tài liệu tham khảo từ arXiv qua ba milestone.

## Phạm vi báo cáo

Các kết quả được trình bày theo từng shard thành viên. Số liệu Member 5 không đại diện cho toàn bộ 25.000 paper IDs của nhóm.

## Trạng thái các milestone

- **Milestone 1 — Data collection:** Hoàn thành discovery, source crawling và reference crawling cho shard Member 5 với 5.000 paper IDs.
- **Milestone 2 — Parsing and standardization:** Đã hoàn thành parsing và xuất các bảng papers, references, elements, hierarchy và bibtex.
- **Milestone 3 — Matching:** Đã thực hiện manual labeling, automatic labeling, publication-level split, huấn luyện và đánh giá sáu mô hình; đã xuất và kiểm định prediction dataset.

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
| Prediction rows | 57.779 |
| Prediction shards | 12 |

Dataset và các artifact M3 được lưu tại [Hugging Face — Member 5](https://huggingface.co/datasets/HollamickDawn/nmkhdl-project-1-member-5).

## Quy ước báo cáo

Mọi số liệu phải truy nguyên được về manifest, summary, validation report hoặc log. Không suy diễn các trường còn thiếu, không biến kết quả shard cá nhân thành kết quả toàn nhóm và cần phân biệt rõ kết quả thực nghiệm với kết luận về chất lượng mô hình.