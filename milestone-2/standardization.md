# \# Chuẩn hóa dữ liệu (Data Standardization)

# 

# \## 1. Mục tiêu

# 

# Sau khi trích xuất từ source LaTeX, dữ liệu cần được tổ chức theo định dạng thống nhất để thuận tiện cho việc lưu trữ, truy vấn và phân tích.

# 

# Trong Milestone 2, quá trình chuẩn hóa hướng đến:

# \- Thống nhất cách tổ chức các bảng dữ liệu.

# \- Giữ liên kết giữa nội dung được trích xuất và publication nguồn.

# \- Tách biệt các loại dữ liệu có mục đích khác nhau.

# \- Hạn chế sai lệch khi sử dụng dữ liệu ở các bước tiếp theo.

# 

# \## 2. Chuẩn hóa định dạng lưu trữ

# 

# Các bảng đầu ra được lưu dưới định dạng Parquet.

# 

# Parquet là định dạng lưu trữ dạng cột, phù hợp với dữ liệu có cấu trúc và hỗ trợ đọc dữ liệu theo từng cột khi phân tích.

# 

# Kết quả của Member 5 gồm:

# 

# | Bảng | Số bản ghi | Số tệp Parquet |

# |---|---:|---:|

# | papers | 5.000 | 1 |

# | references | 92.563 | 19 |

# | elements | 2.170.295 | 435 |

# | hierarchy | 3.073.796 | 615 |

# | bibtex | 1.206.910 | 242 |

# | \*\*Tổng\*\* | \*\*6.548.564\*\* | \*\*1.312\*\* |

# 

# Các bảng được phân chia thành nhiều tệp Parquet đối với những tập dữ liệu lớn. Cách tổ chức này giúp tránh phải lưu toàn bộ dữ liệu trong một tệp duy nhất.

# 

# \## 3. Chuẩn hóa các nhóm dữ liệu

# 

# Dữ liệu được chia thành các bảng theo chức năng:

# 

# \- `papers`: thông tin publication.

# \- `references`: dữ liệu tham chiếu được thu thập từ nguồn bên ngoài.

# \- `elements`: các thành phần nội dung được trích xuất từ tài liệu.

# \- `hierarchy`: thông tin cấu trúc phân cấp.

# \- `bibtex`: các mục tài liệu tham khảo được trích xuất từ source.

# 

# Việc tách các nhóm dữ liệu giúp tránh trộn lẫn metadata, nội dung tài liệu và thông tin tham khảo trong cùng một bảng.

# 

# Cần phân biệt `references` và `bibtex`: hai bảng có nguồn gốc và mục đích xử lý khác nhau, vì vậy không thể xem chúng là hai bản sao của cùng một tập dữ liệu.

# 

# \## 4. Chuẩn hóa nội dung văn bản và công thức

# 

# Source LaTeX có thể chứa văn bản thông thường, lệnh định dạng, ký hiệu toán học và các môi trường công thức.

# 

# Khi xử lý những thành phần này, cần phân biệt nội dung thực tế với cú pháp điều khiển của LaTeX.

# 

# Một số vấn đề cần lưu ý:

# \- Ký tự đặc biệt có thể được biểu diễn bằng lệnh LaTeX.

# \- Công thức toán học có thể chứa nhiều môi trường lồng nhau.

# \- Lệnh định dạng không nhất thiết là nội dung văn bản cần hiển thị.

# \- Một số macro chỉ có thể được diễn giải chính xác khi có định nghĩa tương ứng.

# 

# Không nên mặc định rằng mọi công thức đều đã được chuyển thành dạng hiển thị hoặc mọi lệnh LaTeX đều đã được loại bỏ hoàn toàn.

# 

# \## 5. Chuẩn hóa thông tin BibTeX

# 

# BibTeX cung cấp thông tin tham khảo dưới dạng các entry có cấu trúc.

# 

# Các entry có thể chứa những trường như:

# \- `author`

# \- `title`

# \- `year`

# \- `journal`

# \- `booktitle`

# \- `publisher`

# \- `doi`

# 

# Không phải entry nào cũng có đầy đủ tất cả các trường trên. Vì vậy, khi phân tích dữ liệu cần chấp nhận các trường tùy chọn hoặc bị thiếu.

# 

# Trong shard Member 5, bảng `bibtex` có 1.206.910 bản ghi trên 242 tệp Parquet.

# 

# Số lượng bản ghi này không đồng nghĩa với số lượng tài liệu tham khảo duy nhất, vì một tài liệu có thể xuất hiện trong nhiều publication hoặc nhiều entry.

# 

# \## 6. Khả năng liên kết dữ liệu

# 

# Các bảng cần duy trì thông tin định danh nguồn để có thể liên kết dữ liệu giữa các nhóm.

# 

# Ví dụ về mục đích liên kết:

# \- Từ publication truy xuất các thành phần nội dung.

# \- Từ publication truy xuất dữ liệu tham khảo.

# \- Từ một element xác định vị trí của nó trong cấu trúc tài liệu.

# \- Từ BibTeX truy xuất thông tin của entry tham khảo.

# 

# Khi sử dụng dữ liệu, cần kiểm tra schema thực tế và các trường định danh tương ứng. Không nên tự giả định tên khóa hoặc quan hệ khóa ngoại khi chưa xác nhận từ dữ liệu đầu ra.

# 

# \## 7. Những giới hạn cần lưu ý

# 

# Chuẩn hóa định dạng không đồng nghĩa với việc toàn bộ dữ liệu đã hoàn toàn sạch hoặc chính xác.

# 

# Một số vấn đề vẫn có thể tồn tại:

# \- Thiếu trường metadata.

# \- Entry BibTeX không đầy đủ.

# \- Ký hiệu LaTeX chưa được diễn giải hoàn chỉnh.

# \- Nội dung trùng lặp giữa các publication.

# \- Sai lệch do source không đầy đủ hoặc cú pháp không chuẩn.

# 

# Vì vậy, việc chuẩn hóa cần được kết hợp với kiểm tra schema, tính đầy đủ và tính nhất quán của dữ liệu.

# 

# \## 8. Kết luận

# 

# Milestone 2 tổ chức dữ liệu trích xuất thành năm bảng Parquet với tổng cộng 6.548.564 bản ghi.

# 

# Việc phân chia theo nhóm chức năng và định dạng lưu trữ thống nhất tạo điều kiện thuận lợi cho các bước phân tích, gán nhãn và xây dựng mô hình ở Milestone 3.
