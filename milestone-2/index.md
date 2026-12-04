# \# Milestone 2: Phân tích cấu trúc và chuẩn hóa dữ liệu

# 

# \## 1. Giới thiệu

# 

# Milestone 2 tập trung phân tích nội dung và cấu trúc của các tài liệu arXiv đã thu thập trong Milestone 1. Mục tiêu là chuyển dữ liệu source LaTeX thành các bảng dữ liệu có cấu trúc, phục vụ việc thống kê, truy vấn và xây dựng hệ thống đối sánh tài liệu tham khảo ở Milestone 3.

# 

# Phạm vi báo cáo trong chương này là shard Member 5 của Nhóm 18, gồm 5.000 paper IDs. Các kết quả không đại diện cho toàn bộ 25.000 paper IDs của nhóm.

# 

# \## 2. Mục tiêu

# 

# Các mục tiêu chính của Milestone 2:

# 

# \- Phân tích nội dung tài liệu từ source LaTeX đã thu thập.

# \- Nhận diện các thành phần trong tài liệu như câu, công thức, tiêu đề, hình và thông tin tài liệu.

# \- Xây dựng cấu trúc phân cấp để biểu diễn quan hệ giữa các thành phần.

# \- Trích xuất và chuẩn hóa thông tin BibTeX.

# \- Tổ chức kết quả thành các bảng dữ liệu có schema thống nhất.

# \- Kiểm tra số lượng bản ghi và tính hợp lệ của dữ liệu đầu ra.

# 

# \## 3. Phạm vi xử lý dữ liệu

# 

# Đầu vào của Milestone 2 được kế thừa từ Milestone 1, bao gồm:

# 

# \- Danh sách metadata của 5.000 publications.

# \- Source LaTeX đã thu thập và lưu trong corpus.

# \- Dữ liệu references đã được chuẩn hóa.

# \- Các tệp BibTeX có trong source archive.

# 

# Quá trình xử lý tạo ra năm nhóm bảng dữ liệu chính: `papers`, `references`, `elements`, `hierarchy` và `bibtex`.

# 

# \## 4. Quy trình xử lý tổng quát

# 

# Quy trình Milestone 2 có thể khái quát thành các bước:

# 

# 1\. Đọc metadata và xác định source đầu vào của từng publication.

# 2\. Phân tích source LaTeX để nhận diện nội dung và cấu trúc tài liệu.

# 3\. Trích xuất các thành phần nội dung và thông tin tham khảo.

# 4\. Xây dựng các bản ghi biểu diễn cấu trúc phân cấp.

# 5\. Chuẩn hóa và tổ chức dữ liệu thành các bảng đầu ra.

# 6\. Kiểm tra số lượng bản ghi và tính hợp lệ của các bảng.

# 

# Các kết quả được lưu dưới dạng Parquet và chia thành nhiều tệp để thuận tiện cho việc lưu trữ, đọc và xử lý dữ liệu có kích thước lớn.

# 

# \## 5. Kết quả tổng quan

# 

# Kết quả xử lý của shard Member 5:

# 

# | Bảng dữ liệu | Số bản ghi | Số tệp Parquet |

# |---|---:|---:|

# | `papers` | 5.000 | 1 |

# | `references` | 92.563 | 19 |

# | `elements` | 2.170.295 | 435 |

# | `hierarchy` | 3.073.796 | 615 |

# | `bibtex` | 1.206.910 | 242 |

# | \*\*Tổng cộng\*\* | \*\*6.548.564\*\* | \*\*1.312\*\* |

# 

# Các bảng dữ liệu có vai trò khác nhau:

# 

# \- `papers`: lưu thông tin ở cấp publication.

# \- `references`: lưu thông tin các tài liệu tham khảo đã được chuẩn hóa từ Milestone 1.

# \- `elements`: lưu các thành phần nội dung được nhận diện trong tài liệu.

# \- `hierarchy`: biểu diễn cấu trúc phân cấp và quan hệ giữa các thành phần.

# \- `bibtex`: lưu các bản ghi BibTeX được trích xuất từ source.

# 

# \## 6. Cấu trúc báo cáo

# 

# Các phần tiếp theo trình bày chi tiết:

# 

# \- \*\*Hierarchical Parsing:\*\* phân tích cấu trúc tài liệu và xây dựng quan hệ phân cấp.

# \- \*\*Standardization:\*\* chuẩn hóa nội dung và các bản ghi dữ liệu.

# \- \*\*Dataset Structure:\*\* mô tả các bảng đầu ra, schema và cách tổ chức dữ liệu.

# \- \*\*Statistics and Analysis:\*\* thống kê số lượng và phân tích phân bố dữ liệu.

# \- \*\*Performance Evaluation:\*\* đánh giá hiệu năng dựa trên những phép đo có dữ liệu xác nhận.

# \- \*\*Discussion and Conclusion:\*\* tổng kết kết quả, hạn chế và khả năng sử dụng dữ liệu cho Milestone 3.

# 

# \## 7. Phạm vi và giới hạn diễn giải

# 

# Các số lượng trong chương này là số bản ghi đầu ra đã ghi nhận, không đồng nghĩa với số lượng thành phần duy nhất về mặt ngữ nghĩa. Một publication có thể tạo ra nhiều elements, hierarchy records và BibTeX entries.

# 

# Số lượng bản ghi cũng không tự nó chứng minh độ chính xác của quá trình parsing. Việc đánh giá chất lượng cần xét thêm schema, tính hợp lệ, quan hệ giữa các bảng và những trường hợp source không thể phân tích đầy đủ.

# 

# Các chỉ số runtime, RAM cực đại và thời gian trung bình trên mỗi publication chỉ được báo cáo khi có log hoặc kết quả benchmark tương ứng.
