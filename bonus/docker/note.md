
### Docker là gì?

Docker là một nền tảng mở (open platform) dùng để **xây dựng, vận chuyển và chạy các ứng dụng** một cách dễ dàng và nhất quán. Nó cho phép bạn đóng gói một ứng dụng cùng với tất cả các thành phần phụ thuộc của nó (thư viện, mã nguồn, môi trường runtime) vào một đơn vị tiêu chuẩn gọi là **container**.

Hãy tưởng tượng bạn chuyển nhà. Thay vì phải đóng gói từng món đồ riêng lẻ và lo lắng chúng sẽ bị hỏng hóc hoặc không khớp với nhà mới, bạn chỉ cần cho tất cả vào một chiếc thùng container tiêu chuẩn. Chiếc thùng này có thể được vận chuyển và mở ra ở bất kỳ đâu mà mọi thứ bên trong vẫn y nguyên. Docker hoạt động tương tự như vậy với phần mềm.

### Vấn đề Docker giải quyết

Trước khi có Docker, các nhà phát triển thường gặp phải vấn đề "It works on my machine" (Nó chạy được trên máy của tôi). Tức là một ứng dụng có thể hoạt động tốt trên máy của lập trình viên nhưng lại gặp lỗi khi triển khai trên môi trường kiểm thử (testing) hoặc sản phẩm (production) do sự khác biệt về hệ điều hành, phiên bản thư viện, hoặc cấu hình.

Docker giải quyết vấn đề này bằng cách tạo ra các **container**, đảm bảo rằng môi trường để chạy ứng dụng là đồng nhất ở mọi nơi.

---

### Các khái niệm cốt lõi trong Docker

#### 1. Image (Ảnh)

*   **Khái niệm:** Image là một **bản thiết kế** hoặc **khuôn mẫu** chỉ đọc (read-only), chứa mọi thứ cần thiết để chạy một ứng dụng: mã nguồn, một môi trường runtime (ví dụ: Node.js, Python), các thư viện hệ thống, và các file cấu hình.
*   **Ví dụ:** Bạn có thể có một image chứa hệ điều hành Ubuntu, với Nginx và mã nguồn website của bạn đã được cài đặt sẵn.
*   **Cách tạo ra:** Image được tạo ra từ một file văn bản gọi là `Dockerfile`.
*   **Lưu trữ:** Các image có thể được lưu trữ cục bộ hoặc trên các registry công cộng/riêng tư như **Docker Hub**, Google Container Registry (GCR), Amazon Elastic Container Registry (ECR).

#### 2. Container (Thùng chứa)

*   **Khái niệm:** Container là một **thực thể chạy (running instance)** của một image. Bạn có thể tạo, khởi động, dừng, di chuyển và xóa các container. Nó là môi trường thực thi ứng dụng của bạn.
*   **So sánh:** Nếu Image là "bản thiết kế ngôi nhà", thì Container là "ngôi nhà đã được xây dựng". Từ một Image, bạn có thể tạo ra nhiều Container giống hệt nhau.
*   **Tính chất:** Container được **cô lập** với nhau và với hệ điều hành chủ (host OS), nhưng chúng chia sẻ nhân (kernel) của hệ điều hành chủ. Điều này làm cho chúng cực kỳ nhẹ và khởi động nhanh.

#### 3. Dockerfile

*   **Khái niệm:** Dockerfile là một file văn bản chứa một loạt các **chỉ dẫn (instructions)** để Docker tự động xây dựng một Image. Nó giống như một "kịch bản" hay "công thức nấu ăn".
*   **Cấu trúc:** Mỗi dòng trong Dockerfile là một chỉ lệnh, ví dụ:
    *   `FROM`: Chỉ định image cơ sở (base image) để bắt đầu xây dựng (ví dụ: `FROM ubuntu:20.04`).
    *   `COPY` hoặc `ADD`: Sao chép file từ máy host vào bên trong image.
    *   `RUN`: Thực thi một lệnh nào đó trong quá trình xây dựng image (ví dụ: `RUN apt-get update && apt-get install -y nginx`).
    *   `CMD` hoặc `ENTRYPOINT`: Xác định lệnh sẽ được chạy khi một container được khởi động từ image này.

#### 4. Docker Engine

Đây là "trái tim" của Docker. Nó là một ứng dụng client-server bao gồm:
*   **Một tiến trình nền (daemon):** Chịu trách nhiệm xây dựng và quản lý các image, container, network, và volume.
*   **Một API:** Cung cấp giao diện để các chương trình có thể giao tiếp với daemon.
*   **Một giao diện dòng lệnh (CLI):** Cho phép người dùng tương tác với Docker thông qua các lệnh như `docker run`, `docker build`, ...

#### 5. Docker Hub / Registry

Đây là một "kho" chứa các image. Docker Hub là registry công cộng lớn nhất, nơi bạn có thể tìm thấy hàng ngàn image được tạo sẵn (ví dụ: image cho Ubuntu, Nginx, MongoDB,...) và cũng có thể tải lên các image của riêng mình.

---

### Docker khác gì so với Máy ảo (Virtual Machine - VM)?


| Tiêu chí | Máy ảo (Virtual Machine) | Docker Container |
| :--- | :--- | :--- |
| **Kiến trúc** | Chạy một hệ điều hành khách (Guest OS) hoàn chỉnh trên hệ điều hành chủ (Host OS) thông qua một tầng ảo hóa (Hypervisor). | Chạy trực tiếp trên hệ điều hành chủ và chia sẻ nhân (kernel) của nó. |
| **Tài nguyên** | **Tốn kém hơn:** Mỗi VM cần cấp phát riêng CPU, RAM, và ổ cứng cho cả một hệ điều hành. | **Nhẹ hơn nhiều:** Chỉ đóng gói ứng dụng và các thư viện cần thiết. Tiêu thụ ít tài nguyên hơn đáng kể. |
| **Thời gian khởi động** | **Chậm:** Mất vài phút để khởi động cả một hệ điều hành. | **Nhanh:** Chỉ mất vài giây, thậm chí mili giây, vì không cần khởi động OS. |
| **Mức độ cô lập** | **Cô lập hoàn toàn:** Mỗi VM là một máy tính độc lập. Bảo mật cao hơn ở cấp độ hệ điều hành. | **Cô lập ở cấp độ tiến trình:** Các container bị cô lập với nhau nhưng vẫn chia sẻ chung kernel của host. |
| **Tính di động** | Kém linh hoạt hơn, file VM có kích thước lớn (hàng GB). | Rất linh hoạt, image có kích thước nhỏ hơn (hàng chục hoặc hàng trăm MB). |



---

### Ví dụ thực tế

#### Ví dụ 1: `Dockerfile` cho một ứng dụng Node.js đơn giản

```dockerfile
# 1. Chọn image cơ sở là Node.js phiên bản 16
FROM node:16

# 2. Tạo một thư mục làm việc bên trong container
WORKDIR /app

# 3. Sao chép file package.json và package-lock.json vào thư mục làm việc
COPY package*.json ./

# 4. Chạy lệnh npm install để cài đặt các gói phụ thuộc
RUN npm install

# 5. Sao chép toàn bộ mã nguồn của ứng dụng vào
COPY . .

# 6. Mở cổng 3000 để bên ngoài có thể truy cập vào container
EXPOSE 3000

# 7. Lệnh sẽ được thực thi khi container khởi động
CMD [ "node", "app.js" ]
```

#### Ví dụ 2: Các lệnh Docker cơ bản

1.  **Xây dựng image từ Dockerfile:** (Chạy lệnh này trong thư mục chứa Dockerfile)
    ```bash
    docker build -t my-node-app .
    ```
    *   `-t my-node-app`: Đặt tên (tag) cho image là `my-node-app`.
    *   `.`: Chỉ định Dockerfile nằm ở thư mục hiện tại.

2.  **Chạy một container từ image vừa tạo:**
    ```bash
    docker run -p 8080:3000 -d my-node-app
    ```
    *   `-p 8080:3000`: Ánh xạ (map) cổng 8080 của máy host vào cổng 3000 của container. Bây giờ bạn có thể truy cập ứng dụng qua `http://localhost:8080`.
    *   `-d`: Chạy container ở chế độ nền (detached mode).

3.  **Liệt kê các container đang chạy:**
    ```bash
    docker ps
    ```

4.  **Dừng một container:**
    ```bash
    docker stop <container_id>
    ```

5.  **Xem log của một container:**
    ```bash
    docker logs <container_id>
    ```