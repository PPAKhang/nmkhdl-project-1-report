# \# Thảo luận và đánh giá (Discussion)

# 

# \## 1. Tổng quan kết quả

# 

# Milestone 2 tập trung xử lý source LaTeX và tổ chức dữ liệu thành các bảng có cấu trúc phục vụ những bước phân tích tiếp theo.

# 

# Đối với shard Member 5, kết quả đầu ra gồm:

# 

# | Bảng | Số bản ghi |

# |---|---:|

# | papers | 5.000 |

# | references | 92.563 |

# | elements | 2.170.295 |

# | hierarchy | 3.073.796 |

# | bibtex | 1.206.910 |

# | \*\*Tổng\*\* | \*\*6.548.564\*\* |

# 

# Dữ liệu được lưu trong 1.312 tệp Parquet, với tổng dung lượng cục bộ được ghi nhận khoảng 415,43 MB.

# 

# Kết quả cho thấy dữ liệu từ nhiều publication đã được tổ chức thành các nhóm riêng biệt, bao gồm metadata, nội dung tài liệu, cấu trúc và thông tin tham khảo.

# 

# \## 2. Ý nghĩa của các bảng dữ liệu

# 

# Năm bảng đầu ra phục vụ những mục đích khác nhau:

# 

# \- `papers`: cung cấp thông tin ở cấp publication.

# \- `references`: lưu dữ liệu tham chiếu thu thập từ nguồn bên ngoài.

# \- `elements`: biểu diễn các thành phần nội dung được trích xuất.

# \- `hierarchy`: biểu diễn cấu trúc phân cấp của tài liệu.

# \- `bibtex`: lưu các entry tham khảo được trích xuất từ source.

# 

# Việc tách riêng các bảng giúp các bước phân tích sau này có thể sử dụng dữ liệu phù hợp với từng mục đích mà không phải xử lý lại toàn bộ source LaTeX.

# 

# Đặc biệt, `elements` và `hierarchy` bổ sung thông tin cấu trúc cho dữ liệu publication, trong khi `references` và `bibtex` cung cấp hai nguồn thông tin tham khảo khác nhau.

# 

# \## 3. Phân bố thành phần nội dung

# 

# Theo thống kê hiện có, các loại element gồm:

# 

# | Loại | Số bản ghi |

# |---|---:|

# | sentence | 1.812.750 |

# | formula | 191.335 |

# | heading | 99.713 |

# | figure | 51.989 |

# | document | 7.013 |

# | \*\*Tổng các loại đã thống kê\*\* | \*\*2.162.800\*\* |

# 

# Sentence chiếm phần lớn trong các thành phần được thống kê. Formula, heading và figure cung cấp thêm thông tin về nội dung khoa học và cách tổ chức tài liệu.

# 

# Tuy nhiên, tổng số theo các loại đã thống kê thấp hơn tổng số bản ghi của bảng `elements` là 7.495. Chênh lệch này cần được kiểm tra lại từ dữ liệu đầu ra và logic thống kê trước khi đưa ra kết luận rằng các loại trên đã bao phủ toàn bộ elements.

# 

# \## 4. Những điểm đạt được

# 

# Milestone 2 đạt được một số kết quả chính:

# 

# \- Hoàn thành xử lý dữ liệu cho 5.000 publication thuộc shard Member 5.

# \- Tạo được các bảng dữ liệu riêng biệt cho metadata, references, elements, hierarchy và BibTeX.

# \- Lưu trữ kết quả bằng định dạng Parquet.

# \- Tổ chức dữ liệu thành nhiều tệp để thuận tiện cho việc truy xuất và xử lý.

# \- Tạo nền tảng dữ liệu có cấu trúc cho các bước gán nhãn và xây dựng mô hình ở Milestone 3.

# 

# \## 5. Hạn chế và vấn đề cần lưu ý

# 

# \### 5.1. Độ đa dạng của source LaTeX

# 

# Source LaTeX giữa các publication không đồng nhất. Cách sử dụng package, macro tự định nghĩa và cấu trúc nhiều tệp có thể ảnh hưởng đến khả năng trích xuất nội dung.

# 

# Vì vậy, không nên mặc định rằng mọi thành phần trong tài liệu đều được nhận diện chính xác.

# 

# \### 5.2. Chất lượng dữ liệu trích xuất

# 

# Số lượng bản ghi lớn không đồng nghĩa với độ chính xác tuyệt đối. Một số thành phần có thể bị thiếu, sai định dạng hoặc chưa được diễn giải đầy đủ.

# 

# Muốn đánh giá chất lượng cần kiểm tra mẫu đầu ra và đối chiếu với source gốc.

# 

# \### 5.3. Sự khác biệt giữa các bảng

# 

# `references` và `bibtex` được tạo từ những nguồn xử lý khác nhau. Số lượng bản ghi giữa hai bảng không thể dùng trực tiếp để kết luận về tỷ lệ trích xuất thành công.

# 

# Tương tự, số lượng bản ghi trong `elements` và `hierarchy` cũng không nhất thiết phải bằng nhau vì chúng biểu diễn những khía cạnh dữ liệu khác nhau.

# 

# \### 5.4. Hạn chế về benchmark

# 

# Chưa có số đo đầy đủ về thời gian chạy, CPU, RAM và throughput. Do đó, báo cáo mới đánh giá được quy mô dữ liệu đầu ra, chưa đủ cơ sở để so sánh hiệu năng tính toán giữa các cấu hình hoặc phương pháp khác nhau.

# 

# \## 6. Hướng cải thiện

# 

# Một số hướng cải thiện có thể thực hiện:

# 

# \- Kiểm tra ngẫu nhiên source và kết quả parsing để đánh giá độ chính xác.

# \- Thống kê các loại element chưa được phân loại hoặc chưa được ghi nhận.

# \- Kiểm tra tính nhất quán giữa các bảng và các trường định danh.

# \- Bổ sung benchmark thời gian chạy và tài nguyên hệ thống.

# \- Cải thiện xử lý source LaTeX nhiều tệp và các macro tùy chỉnh.

# \- Xây dựng quy trình kiểm tra dữ liệu tự động trước khi xuất bản.

# 

# \## 7. Kết luận

# 

# Milestone 2 đã chuyển dữ liệu source LaTeX của 5.000 publication thành các bảng dữ liệu có cấu trúc, với tổng cộng 6.548.564 bản ghi.

# 

# Đây là bước trung gian quan trọng giữa quá trình thu thập dữ liệu ở Milestone 1 và quá trình gán nhãn, xây dựng mô hình ở Milestone 3.

# 

# Mặc dù đã tạo được tập dữ liệu có quy mô lớn và tổ chức rõ ràng, chất lượng parsing, độ bao phủ của các loại element và hiệu năng tính toán vẫn cần được kiểm tra sâu hơn.
