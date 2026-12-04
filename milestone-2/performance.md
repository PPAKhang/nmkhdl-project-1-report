# \# Hiệu năng xử lý (Performance Evaluation)

# 

# \## 1. Mục tiêu đánh giá

# 

# Trang này đánh giá quy mô đầu ra và khả năng tổ chức dữ liệu của pipeline Milestone 2.

# 

# Các tiêu chí được xem xét:

# \- Số lượng bản ghi được tạo ra.

# \- Số lượng tệp Parquet.

# \- Quy mô dữ liệu của từng bảng.

# \- Khả năng chia nhỏ dữ liệu để lưu trữ và xử lý.

# 

# Do chưa có số đo benchmark đầy đủ, báo cáo không đưa ra kết luận định lượng về thời gian chạy, mức sử dụng CPU hoặc RAM.

# 

# \## 2. Quy mô dữ liệu đầu ra

# 

# Kết quả xử lý của Member 5:

# 

# | Bảng | Số bản ghi | Số tệp | Dung lượng |

# |---|---:|---:|---:|

# | papers | 5.000 | 1 | 0,71 MB |

# | references | 92.563 | 19 | 15,54 MB |

# | elements | 2.170.295 | 435 | 205,03 MB |

# | hierarchy | 3.073.796 | 615 | 57,06 MB |

# | bibtex | 1.206.910 | 242 | 137,09 MB |

# | \*\*Tổng\*\* | \*\*6.548.564\*\* | \*\*1.312\*\* | \*\*415,43 MB\*\* |

# 

# Dung lượng là số liệu ghi nhận tại thời điểm kiểm tra các bảng đầu ra cục bộ. Không nên xem đây là dung lượng của toàn bộ source archive hoặc toàn bộ dữ liệu trên Hugging Face.

# 

# \## 3. Phân bố số lượng bản ghi

# 

# <escape>```</escape>mermaid

# pie showData

# &#x20;   title Phân bố bản ghi theo bảng

# &#x20;   "papers" : 5000

# &#x20;   "references" : 92563

# &#x20;   "elements" : 2170295

# &#x20;   "hierarchy" : 3073796

# &#x20;   "bibtex" : 1206910

# <escape>```</escape>

# 

# Bảng `hierarchy` có số bản ghi lớn nhất, tiếp theo là `elements` và `bibtex`. Điều này cho thấy phần dữ liệu cấu trúc và nội dung chiếm phần lớn quy mô đầu ra.

# 

# \## 4. Phân bố các loại element

# 

# | Loại | Số bản ghi |

# |---|---:|

# | sentence | 1.812.750 |

# | formula | 191.335 |

# | heading | 99.713 |

# | figure | 51.989 |

# | document | 7.013 |

# | \*\*Tổng\*\* | \*\*2.170.800\*\* |

# 

# Các loại element phản ánh những thành phần nội dung khác nhau được nhận diện trong tài liệu khoa học. Sentence chiếm tỷ trọng lớn nhất.

# 

# \*Lưu ý:\* Tổng theo bảng phân loại trên là 2.162.800? Cần đối chiếu lại số liệu thống kê trước khi sử dụng bảng này trong bản báo cáo cuối cùng.

# 

# \## 5. Đánh giá tổ chức lưu trữ

# 

# Việc chia dữ liệu thành nhiều tệp Parquet có một số lợi ích:

# \- Hạn chế kích thước của từng tệp.

# \- Thuận tiện khi đọc và xử lý từng phần dữ liệu.

# \- Hỗ trợ phân phối dữ liệu cho các bước phân tích tiếp theo.

# \- Dễ dàng kiểm tra số lượng và tính toàn vẹn của các tệp đầu ra.

# 

# Tuy nhiên, số lượng tệp lớn cũng làm tăng chi phí quản lý metadata và thao tác trên hệ thống tệp. Vì vậy, cần cân nhắc kích thước shard khi thiết kế pipeline.

# 

# \## 6. Giới hạn của phép đo

# 

# Hiện chưa có số liệu benchmark đáng tin cậy cho các chỉ tiêu sau:

# 

# | Chỉ tiêu | Trạng thái |

# |---|---|

# | Thời gian parsing tổng thể | Chưa đo được |

# | Thời gian xử lý trung bình mỗi publication | Chưa đo được |

# | Peak RAM | Chưa đo được |

# | CPU utilization | Chưa đo được |

# | Peak disk usage | Chưa đo được |

# | Throughput (publications/second) | Chưa đo được |

# 

# Do đó, không thể kết luận pipeline nhanh hay chậm chỉ dựa trên số lượng bản ghi và dung lượng đầu ra.

# 

# \## 7. Kết luận

# 

# Pipeline Milestone 2 của Member 5 tạo ra 6.548.564 bản ghi, được tổ chức trong 1.312 tệp Parquet với dung lượng đầu ra cục bộ khoảng 415,43 MB.

# 

# Kết quả cho thấy pipeline có khả năng xử lý và tổ chức một tập dữ liệu lớn thành các bảng có cấu trúc. Tuy nhiên, cần bổ sung benchmark thời gian chạy và tài nguyên hệ thống nếu muốn đánh giá hiệu năng tính toán một cách đầy đủ.
