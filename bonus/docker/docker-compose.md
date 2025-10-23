
### Docker Compose là gì?

Docker Compose là một công cụ dùng để **định nghĩa và chạy các ứng dụng Docker đa container (multi-container)**.

Hãy quay lại với phép so sánh trước đó:
*   **Dockerfile** là bản thiết kế cho *một ngôi nhà* (một image).
*   **Docker container** là *một ngôi nhà* đã được xây dựng và đang hoạt động.
*   **Docker Compose** là **bản quy hoạch tổng thể của cả một khu dân cư**, cho phép bạn định nghĩa nhiều "ngôi nhà" (services) khác nhau, cách chúng kết nối với nhau (mạng lưới), và cách chúng chia sẻ tài nguyên (volumes).

Với Docker Compose, bạn sử dụng một file cấu hình duy nhất, thường được đặt tên là `docker-compose.yml`, để thiết lập tất cả các dịch vụ của ứng dụng. Sau đó, chỉ với một lệnh duy nhất, bạn có thể khởi tạo và chạy toàn bộ hệ thống đó.

### Vấn đề Docker Compose giải quyết

Hãy tưởng tượng bạn có một ứng dụng web điển hình bao gồm:
1.  Một **Web server** (ví dụ: Nginx).
2.  Một **Backend application** (ví dụ: Node.js, Python, PHP).
3.  Một **Database** (ví dụ: PostgreSQL, MySQL).
4.  Một **Caching service** (ví dụ: Redis).

Nếu không có Docker Compose, bạn sẽ phải:
*   Viết Dockerfile cho từng dịch vụ (nếu cần).
*   Build từng image.
*   Tạo một mạng ảo để các container có thể "nói chuyện" với nhau.
*   Chạy từng container bằng các lệnh `docker run` rất dài và phức tạp, phải nhớ map đúng port, gắn đúng volume, và kết nối đúng mạng.
*   Khi muốn dừng ứng dụng, bạn phải dừng và xóa từng container một.

Quá trình này rất thủ công, phức tạp và dễ xảy ra lỗi. **Docker Compose tự động hóa toàn bộ quá trình này.**

---

### Các khái niệm cốt lõi trong `docker-compose.yml`

File `docker-compose.yml` được viết bằng cú pháp YAML, rất dễ đọc. Dưới đây là các thành phần chính của nó:

#### 1. `services`

Đây là mục quan trọng nhất, nơi bạn định nghĩa các container sẽ tạo thành ứng dụng của bạn. Mỗi key dưới `services` là tên của một dịch vụ (ví dụ: `web`, `db`, `redis`).

#### 2. `image` vs `build`

*   `image: <image_name>`: Chỉ định Docker image có sẵn từ một registry (như Docker Hub) để sử dụng cho dịch vụ. Ví dụ: `image: postgres:13-alpine`.
*   `build: <path_to_dockerfile_directory>`: Chỉ định Docker Compose tự build image từ một Dockerfile. Ví dụ: `build: .` nghĩa là build từ Dockerfile trong thư mục hiện tại.

#### 3. `ports`

Ánh xạ (map) các cổng giữa máy chủ host và container theo cú pháp `"<HOST_PORT>:<CONTAINER_PORT>"`.
*   Ví dụ: `ports: - "8080:80"` sẽ chuyển tiếp mọi truy cập đến cổng 8080 trên máy host vào cổng 80 của container.

#### 4. `volumes`

Dùng để lưu trữ dữ liệu bền vững (persistent data), đảm bảo dữ liệu không bị mất khi container được khởi động lại.
*   **Bind mount:** `volumes: - ./my-app:/app` - Gắn một thư mục trên máy host (`./my-app`) vào một thư mục trong container (`/app`). Rất hữu ích trong môi trường phát triển để code thay đổi trên host sẽ được cập nhật ngay lập tức trong container.
*   **Named volume:** `volumes: - db-data:/var/lib/mysql` - Tạo một volume được quản lý bởi Docker (ở đây tên là `db-data`) và gắn nó vào thư mục dữ liệu của MySQL. Đây là cách được khuyến nghị để lưu trữ dữ liệu database.

#### 5. `environment`

Dùng để thiết lập các biến môi trường bên trong container. Rất quan trọng để cấu hình ứng dụng mà không cần sửa code, ví dụ như thông tin kết nối database.
*   Ví dụ:
    ```yaml
    environment:
      - POSTGRES_USER=myuser
      - POSTGRES_PASSWORD=mypassword
    ```

#### 6. `networks`

Docker Compose sẽ tự động tạo một mạng ảo mặc định cho tất cả các dịch vụ trong cùng một file `docker-compose.yml`. Điều quan trọng nhất là: **các dịch vụ có thể giao tiếp với nhau bằng chính tên dịch vụ của chúng**.
*   Ví dụ: Dịch vụ `web` có thể kết nối đến dịch vụ `db` thông qua địa chỉ `db:5432` thay vì phải tìm địa chỉ IP nội bộ của container database.

#### 7. `depends_on`

Xác định thứ tự khởi động của các dịch vụ.
*   Ví dụ: Nếu dịch vụ `web` cần database để chạy, bạn có thể thêm `depends_on: - db`. Docker Compose sẽ đảm bảo container `db` được khởi động *trước* container `web`. (Lưu ý: Điều này chỉ đảm bảo thứ tự khởi động, không đảm bảo database đã sẵn sàng nhận kết nối).

---

### Ví dụ thực tế: Một ứng dụng WordPress

Đây là một ví dụ kinh điển: triển khai một trang WordPress, bao gồm một dịch vụ `wordpress` (dùng PHP và Apache) và một dịch vụ `db` (dùng MySQL).

**Cấu trúc thư mục:**
```
my-wordpress-site/
└── docker-compose.yml
```

**Nội dung file `docker-compose.yml`:**
```yaml
# Sử dụng phiên bản cú pháp 3.8
version: '3.8'

# Định nghĩa các dịch vụ (container)
services:
  # Dịch vụ cho database MySQL
  db:
    image: mysql:5.7
    volumes:
      # Sử dụng named volume để lưu trữ dữ liệu database
      - db_data:/var/lib/mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: my_root_password
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress_user
      MYSQL_PASSWORD: wordpress_password

  # Dịch vụ cho ứng dụng WordPress
  wordpress:
    # Phụ thuộc vào dịch vụ 'db', nên 'db' sẽ được khởi động trước
    depends_on:
      - db
    image: wordpress:latest
    ports:
      # Ánh xạ cổng 8080 của host vào cổng 80 của container WordPress
      - "8080:80"
    restart: always
    environment:
      WORDPRESS_DB_HOST: db:3306 # Kết nối đến database bằng tên dịch vụ 'db'
      WORDPRESS_DB_USER: wordpress_user
      WORDPRESS_DB_PASSWORD: wordpress_password
      WORDPRESS_DB_NAME: wordpress

# Định nghĩa các volume được quản lý bởi Docker
volumes:
  db_data: {}
```

### Các lệnh Docker Compose cơ bản

(Bạn phải ở trong thư mục chứa file `docker-compose.yml` để chạy các lệnh này)

1.  **Khởi động toàn bộ ứng dụng:**
    ```bash
    # Chạy ở chế độ nền (detached)
    docker-compose up -d
    ```
    Lệnh này sẽ tự động:
    *   Kéo các image `mysql:5.7` và `wordpress:latest` nếu chưa có.
    *   Tạo một mạng ảo.
    *   Tạo volume `db_data`.
    *   Khởi động container `db` trước, sau đó là container `wordpress`.

2.  **Dừng và xóa toàn bộ ứng dụng:**
    ```bash
    docker-compose down
    ```
    Lệnh này sẽ dừng và xóa các container, mạng được tạo ra.
    *   Nếu bạn muốn xóa cả volume, hãy thêm cờ `-v`: `docker-compose down -v`.

3.  **Xem trạng thái của các dịch vụ:**
    ```bash
    docker-compose ps
    ```

4.  **Xem log của các dịch vụ:**
    ```bash
    # Xem log của tất cả các dịch vụ
    docker-compose logs

    # Chỉ xem log của dịch vụ wordpress
    docker-compose logs wordpress
    ```

5.  **Chạy lại một dịch vụ nếu file cấu hình thay đổi:**
    ```bash
    docker-compose up -d --build <tên_dịch_vụ>
    ```