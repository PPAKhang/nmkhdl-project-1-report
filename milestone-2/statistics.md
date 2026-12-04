# \# Thống kê và phân tích dữ liệu (Statistics and Analysis)

# 

# \## 1. Tổng quan

# 

# Phần này thống kê kết quả đầu ra của quá trình parsing và chuẩn hóa dữ liệu trong Milestone 2. Phạm vi thống kê là shard Member 5, gồm 5.000 publications được phân công.

# 

# Các số liệu phản ánh số lượng bản ghi được xuất ra các bảng Parquet, không mặc nhiên thể hiện số lượng thực thể duy nhất về mặt ngữ nghĩa.

# 

# \## 2. Mức độ bao phủ Publication và Version

# 

# Bảng `papers` có 5.000 bản ghi, tương ứng với 5.000 paper IDs thuộc shard Member 5.

# 

# Ở cấp source, dữ liệu đầu vào Milestone 1 ghi nhận 7.806 version tasks. Tuy nhiên, số lượng version tasks không đồng nhất với số lượng publications vì một publication có thể có nhiều phiên bản.

# 

# Do đó, cần phân biệt:

# \- Publication: bài báo được định danh bằng paper ID.

# \- Version task: một phiên bản source cần được xử lý.

# \- Parsed output: các bản ghi nội dung được trích xuất từ source.

# 

# \## 3. Tổng quan các bảng dữ liệu

# 

# | Bảng | Số bản ghi | Số tệp |

# |---|---:|---:|

# | Papers | 5.000 | 1 |

# | References | 92.563 | 19 |

# | Elements | 2.170.295 | 435 |

# | Hierarchy | 3.073.796 | 615 |

# | BibTeX | 1.206.910 | 242 |

# | \*\*Tổng\*\* | \*\*6.548.564\*\* | \*\*1.312\*\* |

# 

# `elements` và `hierarchy` chiếm phần lớn số lượng bản ghi. Điều này phù hợp với mục tiêu biểu diễn nội dung tài liệu ở mức chi tiết và quan hệ cấu trúc giữa các thành phần.

# 

# \## 4. Tỷ lệ phân tích thành công (Parsing Success Rate)

# 

# Việc đánh giá parsing success cần phân biệt giữa:

# \- Source có thể được tải và trích xuất ở Milestone 1.

# \- Source có nội dung LaTeX có thể phân tích.

# \- Publication tạo ra được các bảng dữ liệu đầu ra hợp lệ.

# 

# Không sử dụng số lượng bản ghi trong `elements` hoặc `hierarchy` để suy ra trực tiếp tỷ lệ parsing thành công. Chỉ báo cáo tỷ lệ này khi có thống kê trạng thái parsing theo publication hoặc version task.

# 

# \## 5. Thống kê số lượng phần tử (Elements)

# 

# Bảng `elements` có tổng cộng 2.170.295 bản ghi, được phân thành năm loại:

# 

# | Loại phần tử | Số lượng |

# |---|---:|

# | Sentence | 1.812.750 |

# | Formula | 191.335 |

# | Heading | 99.713 |

# | Figure | 51.989 |

# | Document | 7.013 |

# |List	| 4.396 |

# |Item	| 3.099 |

# | \*\*Tổng\*\* | \*\*2.170.295\*\* |

# 

# Sentence là nhóm chiếm số lượng lớn nhất, phản ánh việc phần lớn nội dung tài liệu được biểu diễn dưới dạng các đơn vị văn bản.

# 

# Formula thể hiện các thành phần toán học được nhận diện trong source. Heading biểu diễn các tiêu đề và cấu trúc mục. Figure ghi nhận các thành phần liên quan đến hình minh họa, trong khi Document đại diện cho các thành phần ở cấp tài liệu.

# 

# Các nhóm này có vai trò bổ sung cho nhau trong việc mô tả nội dung và cấu trúc của bài báo khoa học.

# 

# \## 6. Thống kê tài liệu tham khảo (References)

# 

# Bảng `references` có 92.563 bản ghi, được kế thừa từ quy trình thu thập và chuẩn hóa references ở Milestone 1.

# 

# Bảng `bibtex` có 1.206.910 bản ghi được trích xuất từ source. Hai bảng có nguồn gốc và mục đích khác nhau:

# \- `references` lưu thông tin tài liệu tham khảo theo quy trình thu thập metadata.

# \- `bibtex` lưu các bản ghi trích dẫn được tìm thấy trong các tệp BibTeX của source.

# 

# Không nên cộng hai số lượng này để tính tổng số tài liệu tham khảo duy nhất vì có thể tồn tại các bản ghi cùng biểu diễn một tài liệu.

# 

# \## 7. Phân tích kết quả khử trùng lặp (Deduplication)

# 

# Dữ liệu đầu ra được tổ chức thành các bảng riêng để phục vụ việc phân tích và truy xuất. Tuy nhiên, số lượng bản ghi hiện có chưa đủ để kết luận mức độ khử trùng lặp toàn cục.

# 

# Để đánh giá chính xác cần kiểm tra:

# \- Khóa định danh được sử dụng cho từng loại bản ghi.

# \- Phạm vi khử trùng lặp: trong một publication, giữa các phiên bản hay trên toàn shard.

# \- Số bản ghi trước và sau khi khử trùng lặp.

# \- Các trường hợp nội dung giống nhau nhưng có định danh khác nhau.

# 

# Do chưa có đầy đủ số liệu trước và sau deduplication trong báo cáo này, không đưa ra tỷ lệ deduplication định lượng.

# 

# \## 8. Kết luận

# 

# Milestone 2 đã tạo ra năm bảng dữ liệu với tổng cộng 6.548.564 bản ghi từ shard Member 5. Trong đó, `elements` và `hierarchy` cung cấp biểu diễn chi tiết về nội dung và cấu trúc tài liệu; `bibtex` và `references` hỗ trợ các tác vụ liên quan đến trích dẫn và đối sánh tài liệu.

# 

# Các bảng đầu ra tạo nền tảng dữ liệu cho Milestone 3. Những đánh giá sâu hơn về độ chính xác parsing và hiệu quả khử trùng lặp cần dựa trên các phép kiểm định chuyên biệt, thay vì chỉ dựa vào số lượng bản ghi.
