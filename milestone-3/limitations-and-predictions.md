# Prediction và hạn chế

## 1. Prediction output

Pipeline xuất 57.779 prediction rows thành 12 Parquet shards. Kết quả kiểm định dữ liệu được ghi nhận là hợp lệ (`is_valid=True`), không có errors hoặc warnings.

## 2. Artifact lưu trữ

Model, labels, split manifest và evaluation report được lưu trong thư mục `reports/member-5/` trên Hugging Face Dataset. Prediction shards nằm trong `data/predictions/`.

## 3. Hạn chế

- Tập manual chỉ gồm 5 publications, nên chưa đủ rộng để đại diện cho toàn bộ miền dữ liệu.
- Automatic labels có tỷ lệ match 20,94%; chất lượng nhãn tự động có thể ảnh hưởng đến quá trình huấn luyện.
- MRR@5 giữa các mô hình gần như tương đương; chưa có bằng chứng về cải thiện đáng kể.
- Kết quả là của shard Member 5, không đại diện cho toàn bộ 25.000 publications của nhóm.
- Các kết quả đánh giá cần được diễn giải cùng cách tạo nhãn và định nghĩa ground truth; không đồng nhất nhãn không có đối sánh arXiv với lỗi xếp hạng của mô hình.
