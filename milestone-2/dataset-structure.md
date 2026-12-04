# \# Cấu trúc dữ liệu đầu ra (Dataset Structure)

#

# \## 1. Tổng quan

#

# Sau quá trình parsing và chuẩn hóa, Milestone 2 tạo ra năm nhóm bảng dữ liệu chính: `papers`, `references`, `elements`, `hierarchy` và `bibtex`.

#

# Các bảng được lưu dưới định dạng Apache Parquet và chia thành nhiều tệp. Cách tổ chức này giúp giảm chi phí đọc dữ liệu, hỗ trợ xử lý theo từng phần và phù hợp với tập dữ liệu có số lượng bản ghi lớn.

#

# Phạm vi thống kê trong chương này là shard Member 5 với 5.000 publications.

#

# \## 2. Bảng Papers

#

# Bảng `papers` chứa thông tin ở cấp publication.

#

# \- Số bản ghi: 5.000.

# \- Số tệp Parquet: 1.

# \- Đơn vị dữ liệu: một bản ghi tương ứng với một paper ID trong shard.

#

# Bảng này đóng vai trò dữ liệu nền để liên kết publication với các thành phần nội dung, references và BibTeX được trích xuất trong những bảng khác.

#

# \## 3. Bảng References

#

# Bảng `references` lưu thông tin các tài liệu tham khảo đã được thu thập và chuẩn hóa từ Milestone 1.

#

# \- Số bản ghi: 92.563.

# \- Số tệp Parquet: 19.

#

# Bảng này hỗ trợ truy xuất references theo publication và cung cấp dữ liệu đầu vào cho tác vụ đối sánh tài liệu tham khảo ở Milestone 3.

#

# Cần phân biệt bảng này với `bibtex`: references được xây dựng từ quy trình thu thập metadata, còn BibTeX được trích xuất trực tiếp từ source.

#

# \## 4. Bảng Elements

#

# Bảng `elements` lưu các thành phần nội dung được nhận diện trong tài liệu.

#

# \- Số bản ghi: 2.170.295.

# \- Số tệp Parquet: 435.

#

# Các loại element đã ghi nhận:

#

# | Kind | Số lượng |

# |---|---:|

# | Sentence | 1.812.750 |

# | Formula | 191.335 |

# | Heading | 99.713 |

# | Figure | 51.989 |

# | Document | 7.013 |

#

# Mỗi bản ghi đại diện cho một thành phần nội dung được trích xuất. Việc phân loại theo `kind` giúp các bước xử lý sau có thể lựa chọn và phân tích từng loại thành phần phù hợp.

#

# \## 5. Bảng Hierarchy

#

# Bảng `hierarchy` biểu diễn cấu trúc phân cấp được xây dựng trong quá trình phân tích tài liệu.

#

# \- Số bản ghi: 3.073.796.

# \- Số tệp Parquet: 615.

#

# Bảng này bổ sung thông tin quan hệ giữa các thành phần, cho phép biểu diễn cấu trúc tài liệu thay vì chỉ lưu các phần tử độc lập.

#

# Khi sử dụng bảng hierarchy, cần dựa trên các khóa liên kết thực tế trong schema để xác định publication, phần tử cha và phần tử con. Không suy diễn quan hệ chỉ từ thứ tự bản ghi trong Parquet.

#

# \## 6. Bảng BibTeX

#

# Bảng `bibtex` lưu các bản ghi BibTeX được trích xuất từ source.

#

# \- Số bản ghi: 1.206.910.

# \- Số tệp Parquet: 242.

#

# Các bản ghi này cung cấp thông tin trích dẫn ở dạng có cấu trúc, hỗ trợ việc phân tích và đối chiếu metadata giữa nội dung source và dữ liệu references.

#

# Số lượng BibTeX entries không đồng nghĩa với số lượng tài liệu duy nhất, vì một tài liệu có thể được trích dẫn ở nhiều publication hoặc xuất hiện qua nhiều phiên bản.

#

# \## 7. Cơ chế định danh phần tử (Element ID)

#

# Các bảng dữ liệu cần có cơ chế định danh để truy xuất và liên kết bản ghi. Khi phân tích hoặc kết hợp dữ liệu, cần sử dụng đúng các khóa được định nghĩa trong schema thực tế.

#

# Đặc biệt:

# \- Không sử dụng vị trí dòng trong tệp Parquet làm định danh lâu dài.

# \- Không giả định element ID là duy nhất trên toàn bộ hệ thống nếu chưa kiểm tra phạm vi duy nhất.

# \- Khi liên kết các bảng, cần kiểm tra kiểu dữ liệu và tính duy nhất của khóa.

#

# \## 8. Khử trùng lặp nội dung giữa các phiên bản

#

# Một publication có thể có nhiều phiên bản source. Vì vậy, các thành phần nội dung giống hoặc gần giống nhau có thể xuất hiện ở nhiều phiên bản.

#

# Việc đánh giá deduplication cần phân biệt:

# \- Trùng lặp trong cùng một phiên bản.

# \- Trùng lặp giữa các phiên bản của một publication.

# \- Trùng lặp giữa các publications khác nhau.

#

# Không thể kết luận dữ liệu đã được khử trùng lặp hoàn toàn chỉ dựa trên số lượng bản ghi đầu ra. Cần kiểm tra khóa, thuật toán và thống kê trước/sau xử lý tương ứng.

#

# \## 9. Tổ chức và lưu trữ dữ liệu

#

# Các bảng được chia thành nhiều Parquet shards. Cách chia này hỗ trợ:

# \- Đọc dữ liệu theo từng phần.

# \- Giảm nhu cầu nạp toàn bộ dữ liệu vào bộ nhớ.

# \- Phân phối và xử lý dữ liệu trên các môi trường khác nhau.

# \- Lưu trữ các bảng lớn theo cấu trúc thống nhất.

#

# Tổng cộng, năm bảng của shard Member 5 có 6.548.564 bản ghi và 1.312 tệp Parquet.

#

# Các dữ liệu lớn như source archive, corpus và Parquet được lưu ngoài code repository theo quy ước của dự án. Dataset và artifact được chia sẻ qua kho dữ liệu riêng.
