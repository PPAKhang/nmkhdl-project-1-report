# \# Phân tích cấu trúc phân cấp (Hierarchical Parsing)

# 

# \## 1. Tổng quan

# 

# Hierarchical Parsing là quá trình phân tích source LaTeX để nhận diện nội dung và biểu diễn cấu trúc của tài liệu khoa học.

# 

# Khác với việc chỉ trích xuất văn bản thuần túy, phương pháp này hướng đến việc giữ lại thông tin về loại thành phần và quan hệ cấu trúc giữa các phần trong tài liệu.

# 

# Trong Milestone 2, kết quả được tổ chức thành hai bảng chính:

# \- `elements`: lưu các thành phần nội dung được nhận diện.

# \- `hierarchy`: lưu các bản ghi biểu diễn cấu trúc phân cấp.

# 

# \## 2. Nhận diện cấu trúc mã nguồn LaTeX

# 

# Tài liệu khoa học sử dụng LaTeX thường chứa nhiều loại thành phần:

# \- Lệnh cấu trúc như `\\section`, `\\subsection` và `\\chapter`.

# \- Môi trường toán học như `equation`, `align` và các biểu thức inline.

# \- Nội dung văn bản trong các đoạn.

# \- Lệnh chèn hình như `\\includegraphics`.

# \- Các môi trường đặc biệt và lệnh định dạng.

# 

# Quá trình parsing cần nhận diện các thành phần này trong ngữ cảnh source, thay vì coi toàn bộ nội dung là văn bản thông thường.

# 

# \## 3. Xác định đường dẫn biên dịch (Compilation Path)

# 

# Một dự án LaTeX có thể bao gồm nhiều tệp `.tex` và các tệp phụ trợ. Tệp chứa nội dung chính không nhất thiết là tệp đầu tiên được tìm thấy trong archive.

# 

# Vì vậy, việc phân tích cần xác định tệp đầu vào phù hợp và xử lý các quan hệ phụ thuộc giữa các tệp.

# 

# Các vấn đề có thể gặp:

# \- Có nhiều tệp `.tex` trong cùng một archive.

# \- Tệp chính sử dụng `\\input` hoặc `\\include` để gọi nội dung từ tệp khác.

# \- Source thiếu tệp phụ thuộc.

# \- Các lệnh và package tùy chỉnh làm phức tạp việc nhận diện cấu trúc.

# 

# Không phải mọi source archive đều có thể được biên dịch hoàn chỉnh. Do đó, parsing cần được đánh giá dựa trên khả năng trích xuất thực tế, không chỉ dựa vào việc biên dịch thành công.

# 

# \## 4. Phân tích tài liệu LaTeX nhiều tệp (Multi-file Parsing)

# 

# Với tài liệu nhiều tệp, nội dung có thể được phân tán qua nhiều file và thư mục.

# 

# Quá trình xử lý cần xem xét:

# \- Tệp LaTeX chính và các tệp được tham chiếu.

# \- Quan hệ giữa các file thông qua lệnh `\\input` và `\\include`.

# \- Đường dẫn tương đối của các tệp phụ thuộc.

# \- Các trường hợp thiếu file hoặc tham chiếu không hợp lệ.

# 

# Việc xử lý nhiều tệp giúp hạn chế bỏ sót nội dung, nhưng cũng làm tăng độ phức tạp khi xác định thứ tự và quan hệ giữa các thành phần.

# 

# \## 5. Trích xuất cấu trúc phân cấp

# 

# Sau khi nhận diện các thành phần, hệ thống xây dựng biểu diễn cấu trúc tài liệu.

# 

# Về mặt khái niệm, một tài liệu có thể chứa:

# \- Thành phần cấp tài liệu.

# \- Các tiêu đề và mục con.

# \- Các đoạn văn bản.

# \- Công thức và hình minh họa.

# 

# Quan hệ phân cấp cho phép truy xuất một thành phần trong ngữ cảnh của tài liệu thay vì chỉ dựa vào nội dung riêng lẻ.

# 

# Kết quả được lưu trong bảng `hierarchy`, với 3.073.796 bản ghi trên 615 tệp Parquet của shard Member 5.

# 

# Bảng `elements` có 2.170.295 bản ghi trên 435 tệp Parquet, bao gồm:

# \- 1.812.750 sentence.

# \- 191.335 formula.

# \- 99.713 heading.

# \- 51.989 figure.

# \- 7.013 document.

# 

# Hai bảng có số lượng bản ghi khác nhau vì chúng biểu diễn hai khía cạnh khác nhau: thành phần nội dung và quan hệ cấu trúc. Không nên giả định một element tương ứng với đúng một hierarchy record.

# 

# \## 6. Xử lý các phiên bản của tài liệu

# 

# Một publication trên arXiv có thể được cập nhật qua nhiều phiên bản. Source của các phiên bản có thể thay đổi về nội dung, cấu trúc hoặc cách tổ chức tệp.

# 

# Do đó, khi phân tích dữ liệu cần giữ được thông tin nguồn gốc của bản ghi để tránh nhầm lẫn giữa các phiên bản.

# 

# Việc so sánh hoặc khử trùng lặp giữa các phiên bản cần dựa trên định danh và quy tắc xử lý thực tế của pipeline.

# 

# \## 7. Các thách thức và hạn chế trong quá trình phân tích

# 

# Một số khó khăn phổ biến khi phân tích source LaTeX:

# 

# \- Cú pháp và package LaTeX đa dạng.

# \- Các macro do tác giả tự định nghĩa.

# \- Cấu trúc tài liệu nhiều tệp.

# \- Công thức toán học có cú pháp phức tạp.

# \- Nội dung hình ảnh được lưu dưới dạng file bên ngoài.

# \- Source không đầy đủ hoặc không tuân theo cấu trúc thông thường.

# 

# Ngoài ra, số lượng bản ghi trích xuất không tự chứng minh độ chính xác của parser. Đánh giá chính xác cần có tập mẫu kiểm tra thủ công hoặc các phép kiểm định riêng cho từng loại thành phần.

# 

# \## 8. Kết luận

# 

# Quá trình hierarchical parsing tạo ra biểu diễn có cấu trúc từ source LaTeX, cung cấp nền tảng để phân tích nội dung và quan hệ giữa các thành phần tài liệu.

# 

# Trong shard Member 5, kết quả gồm 2.170.295 element records và 3.073.796 hierarchy records. Các bảng này được sử dụng cùng metadata và dữ liệu trích dẫn trong những bước xử lý tiếp theo.
