
### Nginx là gì?

Nginx (phát âm là "Engine-X") là một phần mềm mã nguồn mở mạnh mẽ, ban đầu được tạo ra để phục vụ như một máy chủ web (web server). Tuy nhiên, nhờ hiệu suất cao và kiến trúc độc đáo, Nginx đã phát triển thành một công cụ đa năng, thường được sử dụng làm **reverse proxy (proxy ngược)**, **load balancer (bộ cân bằng tải)**, và **HTTP cache**.

Được phát triển bởi Igor Sysoev vào năm 2004, Nginx ra đời nhằm giải quyết vấn đề C10K, tức là xử lý 10.000 kết nối đồng thời trên một máy chủ, một thách thức lớn đối với các máy chủ web truyền thống vào thời điểm đó.

### Tại sao Nginx lại phổ biến?

Sự phổ biến của Nginx đến từ những ưu điểm vượt trội sau:

*   **Hiệu suất cao và khả năng xử lý đồng thời:** Đây là điểm mạnh lớn nhất của Nginx. Nhờ kiến trúc hướng sự kiện (event-driven) và bất đồng bộ (asynchronous), Nginx có thể xử lý hàng nghìn kết nối cùng lúc mà không bị chậm lại. Điều này đặc biệt hiệu quả khi phục vụ các tệp tĩnh như HTML, CSS, JavaScript và hình ảnh.
*   **Tiêu thụ tài nguyên thấp:** So với các máy chủ web khác như Apache, Nginx sử dụng ít bộ nhớ (RAM) và CPU hơn đáng kể, giúp tiết kiệm chi phí phần cứng và hoạt động hiệu quả ngay cả trên các máy chủ có cấu hình thấp.
*   **Đa chức năng và linh hoạt:** Nginx không chỉ là một máy chủ web mà còn là một công cụ mạnh mẽ cho các tác vụ quan trọng khác trong kiến trúc hệ thống web hiện đại.
*   **Cấu hình linh hoạt:** File cấu hình của Nginx có cú pháp rõ ràng, logic, giúp người quản trị dễ dàng thiết lập các quy tắc phức tạp.

### Kiến trúc và cách hoạt động

Điểm khác biệt cốt lõi của Nginx nằm ở kiến trúc xử lý. Thay vì tạo ra một tiến trình (process) hoặc một luồng (thread) mới cho mỗi yêu cầu như các máy chủ truyền thống, Nginx hoạt động dựa trên mô hình sau:

1.  **Master Process:** Khi khởi động, Nginx tạo ra một tiến trình chủ. Tiến trình này chịu trách nhiệm đọc và xác thực file cấu hình, cũng như quản lý các tiến trình con.
2.  **Worker Processes:** Master process sẽ sinh ra các tiến trình con gọi là worker process. Các worker process này mới thực sự xử lý các yêu cầu từ người dùng.
3.  **Xử lý hướng sự kiện:** Mỗi worker process có thể xử lý hàng nghìn kết nối đồng thời nhờ vào cơ chế bất đồng bộ. Khi một yêu cầu đến, worker process sẽ xử lý nó mà không cần chờ đợi các tác vụ tốn thời gian (như đọc/ghi đĩa). Thay vào đó, nó sẽ tiếp tục xử lý các yêu cầu khác và quay lại khi tác vụ kia hoàn thành.

Kiến trúc này giúp Nginx tránh được tình trạng quá tải tài nguyên khi có lượng truy cập lớn.

---

### Các khái niệm và vai trò chính

#### 1. Máy chủ Web (Web Server)

Đây là chức năng cơ bản nhất của Nginx. Nó nhận các yêu cầu HTTP từ trình duyệt của người dùng và trả về nội dung trang web.

*   **Phục vụ tệp tĩnh:** Nginx cực kỳ hiệu quả trong việc phục vụ các tệp tĩnh (HTML, CSS, hình ảnh) một cách nhanh chóng.
*   **Proxy cho nội dung động:** Nginx không tự xử lý nội dung động (như PHP, Python). Thay vào đó, nó sẽ chuyển tiếp (proxy) các yêu cầu này đến một máy chủ ứng dụng (ví dụ: PHP-FPM) và sau đó trả kết quả về cho người dùng.

#### 2. Reverse Proxy (Proxy ngược)

Đây là một trong những ứng dụng phổ biến nhất của Nginx. Trong vai trò này, Nginx đứng giữa người dùng (client) và các máy chủ backend. Mọi yêu cầu từ client sẽ đi qua Nginx trước khi đến được máy chủ thực sự.

**Lợi ích của việc dùng Reverse Proxy:**
*   **Bảo mật:** Che giấu địa chỉ IP và thông tin của các máy chủ backend, hạn chế các cuộc tấn công trực tiếp.
*   **Cân bằng tải:** Phân phối lưu lượng truy cập đến nhiều máy chủ backend.
*   **Tăng tốc:** Nginx có thể nén dữ liệu và lưu trữ cache các nội dung thường xuyên được truy cập, giúp giảm tải cho backend và tăng tốc độ phản hồi.
*   **SSL Termination:** Nginx có thể xử lý việc mã hóa và giải mã SSL/TLS, giúp giảm tải cho các máy chủ ứng dụng.

#### 3. Cân bằng tải (Load Balancer)

Khi một trang web có lưu lượng truy cập quá lớn, một máy chủ duy nhất sẽ không thể xử lý nổi. Cân bằng tải là kỹ thuật phân phối các yêu cầu này cho một cụm nhiều máy chủ để tối ưu hóa hiệu suất và đảm bảo tính sẵn sàng của dịch vụ.

Nginx hỗ trợ nhiều thuật toán cân bằng tải:
*   **Round Robin (mặc định):** Phân phối lần lượt các yêu cầu cho từng máy chủ trong danh sách.
*   **Least Connections:** Chuyển yêu cầu mới đến máy chủ đang có ít kết nối hoạt động nhất.
*   **IP Hash:** Phân phối yêu cầu dựa trên địa chỉ IP của người dùng. Điều này đảm bảo một người dùng sẽ luôn được điều hướng đến cùng một máy chủ, hữu ích cho việc duy trì session.
*   **Weighted Round Robin:** Tương tự Round Robin nhưng có thêm trọng số (weight) cho từng máy chủ, cho phép phân phối nhiều yêu cầu hơn đến các máy chủ mạnh hơn.

---

### Ví dụ về Cấu hình Nginx

File cấu hình của Nginx thường nằm ở `/etc/nginx/nginx.conf`. Cấu trúc của nó bao gồm các `directive` (chỉ thị) và `context` (ngữ cảnh, được đặt trong dấu `{}`).

#### Ví dụ 1: Cấu hình làm Máy chủ Web đơn giản

Cấu hình này phục vụ một trang web tĩnh từ thư mục `/var/www/html`.

```nginx
http {
    server {
        listen 80;
        server_name your_domain.com www.your_domain.com;

        root /var/www/html;
        index index.html index.htm;

        location / {
            try_files $uri $uri/ =404;
        }
    }
}
```

#### Ví dụ 2: Cấu hình làm Reverse Proxy

Cấu hình này chuyển tiếp tất cả yêu cầu đến một ứng dụng Node.js đang chạy trên cổng 3000.

```nginx
http {
    server {
        listen 80;
        server_name your_domain.com;

        location / {
            proxy_pass http://localhost:3000;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
    }
}
```

#### Ví dụ 3: Cấu hình Cân bằng tải (Load Balancer)

Cấu hình này phân phối lưu lượng truy cập giữa hai máy chủ backend sử dụng thuật toán Round Robin.

```nginx
http {
    # Khai báo một nhóm các máy chủ backend
    upstream my_app_servers {
        server 192.168.1.10;
        server 192.168.1.11;
    }

    server {
        listen 80;
        server_name your_domain.com;

        location / {
            # Chuyển tiếp yêu cầu đến nhóm máy chủ đã khai báo
            proxy_pass http://my_app_servers;
        }
    }
}
```

**Để sử dụng thuật toán cân bằng tải theo trọng số (Weighted):**

```nginx
upstream my_app_servers {
    # Máy chủ 1 sẽ nhận 3/4 tổng số yêu cầu
    server 192.168.1.10 weight=3; 
    server 192.168.1.11;
}
```