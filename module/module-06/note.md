# Module 06 - Dịch vụ cơ sở dữ liệu trên AWS

## Module 06-01 - Database Concepts review

- Database / Cơ sở dữ liệu là một hệ thống các thông tin có cấu trúc / bán cấu trúc, được lưu trữ trên các thiết bị lưu trữ nhằm thõa mãn yêu cầu khai thác thông tin đồng thời của nhiều người sử dụng hay nhiều chương trình ứng dụng chạy cùng một lúc với những mục đích khác nhau.

- Session / Phiên là khoảng thời gian tính từ thời gian bắt đầu kết nối vào hệ thống CSDL (time start) và thời gian kết thúc (time end) là khoảng thời gian bạn ngắt kết nối.

- Primary Key / Khóa chính là một cột trong bảng cơ sở dữ liệu quan hệ đặc biệt (hoặc kết hợp các cột) được chỉ định để xác định duy nhất mỗi bản ghi trong bảng.

- Foreign Key / Khóa ngoại là một cột hoặc nhóm cột trong bảng cơ sở dữ liệu quan hệ cung cấp liên kết giữa dữ liệu trong hai bảng. Nó hoạt động như một tham chiếu chéo giữa các bảng vì nó tham chiếu đến khóa chính của một bảng khác, do đó thiết lập liên kết giữa chúng.

- Index / Chỉ mục cơ sở dữ liệu là một cấu trúc dữ liệu cải thiện tốc độ của các hoạt động truy xuất dữ liệu (read) trên bảng cơ sở dữ liệu tuy nhiên sẽ làm tăng chi phí ghi thêm (write) và không gian lưu trữ (storage) để duy trì cấu trúc dữ liệu chỉ mục.

- Các chỉ mục được sử dụng để định vị dữ liệu một cách nhanh chóng mà không cần phải tìm kiếm mọi hàng trong bảng cơ sở dữ liệu mỗi khi truy cập bảng cơ sở dữ liệu. Chỉ mục có thể được tạo bằng cách sử dụng một hoặc nhiều cột của bảng cơ sở dữ liệu

- Partitions / Phân vùng là quá trình cơ sở dữ liệu trong đó các bảng rất lớn được chia ra và lưu trữ dưới dạng nhiều phần nhỏ hơn. Bằng cách tách một bảng lớn thành các bảng nhỏ hơn, riêng lẻ, các truy vấn chỉ truy cập một phần dữ liệu có thể chạy nhanh hơn vì có ít dữ liệu hơn để quét.

- Execution Plan - Query Plan / Kế hoạch thực thi truy vấn - Kế hoạch truy vấn là một chuỗi các bước được sử dụng để truy cập dữ liệu trong hệ quản trị cơ sở dữ liệu quan hệ SQL. ... Khi một truy vấn được gửi đến cơ sở dữ liệu, trình tối ưu hóa truy vấn sẽ đánh giá một số phương án có thể khác nhau, chính xác để thực hiện truy vấn và trả về những gì nó cho là tùy chọn tốt nhất.

- Database Log là một phần quan trọng trong thiết kế giải pháp cơ sở dữ liệu sẵn có của bạn vì nhật ký cơ sở dữ liệu giúp bạn có thể khôi phục sau khi bị lỗi và chúng giúp đồng bộ hóa cơ sở dữ liệu chính và phụ. Tất cả các cơ sở dữ liệu đều có hệ thống log được liên kết với chúng.

- Buffers / Bộ đệm là một vùng lưu trữ tạm thời trong bộ nhớ chính. Nó cho phép lưu trữ dữ liệu tạm thời khi di chuyển từ nơi này sang nơi khác. Bộ đệm cơ sở dữ liệu lưu trữ một bản sao của các khối đĩa. Thường được dùng để tăng tốc độ truy xuất ( đọc dữ liệu từ buffer) cũng như tốc độ ghi (ghi dữ liệu vào buffer, sau đó buffer sync vào vùng lưu trữ CSDL).

- RDBMS (SQL) Hệ quản trị cơ sở dữ liệu (DBMS) kết hợp mô hình dữ liệu-quan hệ, thường bao gồm giao diện lập trình ứng dụng Ngôn ngữ truy vấn có cấu trúc (SQL - Structured Query Language).

- Cơ sở dữ liệu được tổ chức và truy cập theo mối quan hệ giữa các mục dữ liệu. Trong cơ sở dữ liệu quan hệ, mối quan hệ giữa các mục dữ liệu được thể hiện bằng các bảng. Sự phụ thuộc lẫn nhau giữa các bảng này được thể hiện bằng các giá trị dữ liệu.

- NOSQL Cơ sở dữ liệu NoSQL (hay còn gọi là "không chỉ SQL") thường không phải dạng bảng và lưu trữ dữ liệu khác với bảng quan hệ. Cơ sở dữ liệu NoSQL có nhiều loại dựa trên mô hình dữ liệu của chúng.

- Các loại chính là tài liệu (document), khóa-giá trị (key-value), wide-column và graph - biểu đồ. Chúng cung cấp các lược đồ linh hoạt và mở rộng quy mô dễ dàng với lượng lớn dữ liệu và tải lượng người dùng cao.

![alt text](image/1.png)

- OLTP - Online Transaction Processing - Hệ thống OLTP nắm bắt và duy trì dữ liệu giao dịch trong cơ sở dữ liệu. Mỗi giao dịch liên quan đến các bản ghi cơ sở dữ liệu riêng lẻ được tạo thành từ nhiều trường hoặc cột.

- Ví dụ bao gồm hoạt động ngân hàng và thẻ tín dụng hoặc quét thanh toán bán lẻ. Trong OLTP, trọng tâm là xử lý nhanh, vì cơ sở dữ liệu OLTP được đọc, ghi và cập nhật thường xuyên. Nếu một giao dịch không thành công, logic hệ thống tích hợp đảm bảo tính toàn vẹn của dữ liệu.

- OLAP - Online Analytical Processing - OLAP áp dụng các truy vấn phức tạp cho một lượng lớn dữ liệu lịch sử, được tổng hợp từ cơ sở dữ liệu OLTP và các nguồn khác, cho các dự án khai thác dữ liệu, phân tích và kinh doanh thông minh. Trong OLAP, trọng tâm là thời gian phản hồi cho các truy vấn phức tạp này. Mỗi truy vấn liên quan đến một hoặc nhiều cột dữ liệu được tổng hợp từ nhiều hàng.

- Ví dụ bao gồm hiệu suất tài chính hàng năm hoặc xu hướng tạo khách hàng tiềm năng tiếp thị. Cơ sở dữ liệu và kho dữ liệu (data warehouse) OLAP cung cấp cho các nhà phân tích khả năng sử dụng các công cụ báo cáo tùy chỉnh để biến dữ liệu thành thông tin.

![alt text](image/2.png)


---

## Module 06-02 - Amazon RDS & Amazon Aurora

### Amazon RDS

Là cơ sở dữ liệu được quản lý trên AWS, chúng ta chỉ truy cập và quản lý ở mức RDBMS, không thể truy cập và quản lý ở mức hệ điều hành. Bao gồm Aurora, MySQL, Postgres SQL, MSSQL, Oracle, Maria.

Amazon RDS cung cấp các tính năng :

1. Tự động sao lưu. (cả log và database - max 35 ngày)

2. Tạo bản sao chỉ đọc ( Read Replica ) phục vụ cho các Read workload. (reporting)

3. Read Replica có thể được tách ra và chuyển thành một Primary node.

4. Chạy với cơ chế tự động fail over, Primary / Standby, hay còn gọi là cơ chế Multi- AZ

5. RDS thường được sử dụng cho các ứng dụng OLTP.

6. RDS cung cấp tính năng mã hóa dữ liệu at rest và in transit.

7. RDS cũng được bảo vệ bởi tính năng tường lửa giống như EC2 (Security Group và NACL)

8. Thay đổi quy mô (Thay đổi instance size).

9. Tự động tăng dung lượng lưu trữ (Storage Auto scaling).

![alt text](image/3.png)

![alt text](image/9.png)

## Amazon Aurora

- Amazon Aurora là một công cụ cơ sở dữ liệu quan hệ được tối ưu lại hạ tầng lưu trữ bên dưới, cho hiệu năng đọc ghi song song cao. Nền tảng RDBMS có 2 lựa chọn là MySQL và PostgreSQL.

- Aurora cũng là một RDBMS thuộc Amazon RDS nên thừa hưởng các tính năng của RDS.

- Ngoài ra Amazon Aurora cung cấp các tính năng :

- Back Track - Phục hồi lại DB về thời điểm trước đó.

- Clone - Tạo bản sao.

- Global Database - 1 Master và Multi Read nằm ở các Region khác nhau.

- Multi Master - Cơ sở dữ liệu Multi Master.

![alt text](image/4.png)

![alt text](image/5.png)

![alt text](image/6.png)

## Module 06-03 - Redshift - Elasticache

### Amazon Redshift

- Amazon Redshift là dịch vụ Data warehouse được quản lý bởi AWS. Lõi là Postgre SQL nhưng được tối ưu cho OLAP.

- Redshift sử dụng kiến trúc Massively-Parallel Processing (MPP) Database, dữ liệu được chia ( partition ) và lưu trữ tại các Compute node (bao gồm cả compute / storage). Leader node nhận vai trò điều phối và tổng hợp truy vấn.

- Redshift lưu trữ dữ liệu dưới dạng columnar storage, phù hợp cho ứng dụng OLAP.

- Redshift sử dụng SQL và các driver JDBC, ODBC thông dụng.

- Hỗ trợ những tính năng để tối ưu hóa chi phí (Transient cluster, Redshift spectrum)

![alt text](image/7.png)

### Amazon Elasticache

- Amazon ElastiCache là một dịch vụ được quản lý bởi AWS giúp tạo ra các cluster caching engines. Hiện ElastiCache hỗ trợ 2 engine là Redis và Memcached.

- Amazon ElastiCache sẽ trách nhiệm phát hiện và thay thế các node bị failed.

- Amazon ElastiCache thường được đặt trước lớp CSDL để cache dữ liệu, giảm tải cho lớp CSDL.

- Với các workload và ứng dụng mới, ưu tiên sử dụng Redis. (tính năng đa dạng, hiệu năng tốt)

- Sử dụng ElastiCache yêu cầu phải viết và quản lý caching logic trên ứng dụng.

![alt text](image/8.png)