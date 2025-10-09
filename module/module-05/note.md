# Module 05 - Dịch vụ bảo mật trên AWS

## Module 05-01 - Share Responsibility Model

**Mô hình chia sẻ trách nhiệm**: Khi sử dụng dịch vụ của nhà cung cấp dịch vụ điện toán đám mây, việc bảo mật của ứng dụng dịch vụ sẽ là trách nhiệm chia sẻ của cả khách hàng và nhà cung cấp dịch vụ.

Khách hàng sẽ chịu trách nhiệm cho việc cấu hình, áp dụng các best practices, sử dụng các dịch vụ để đảm bảo việc bảo mật từ mức Hypervisor tới mức dữ liệu/ứng dụng.

Trách nhiệm bảo mật sẽ thay đổi tuỳ vào từng loại hình dịch vụ:
- Các dịch vụ ở mức hạ tầng (IaaS)
- Các dịch vụ quản lý ở mức kết hợp (PaaS)
- Các dịch vụ quản lý hoàn toàn bởi AWS (SaaS)

---

## Module 05-02 - AWS Identity and Access Management

### 1. AWS Identity and Access Management - Root Account
Tài khoản này có toàn quyền truy cập vào tất cả các dịch vụ và tài nguyên AWS, và có thể gỡ bỏ các chính sách quyền đã gán vào tài nguyên.

**Đặc điểm:**
- Toàn quyền truy cập, không bị giới hạn.
- Quản lý thông tin thanh toán.
- Quản lý dữ liệu cá nhân của tài khoản.

> **Best practice**: Không nên sử dụng Root Account cho các tác vụ hàng ngày. Thay vào đó, hãy tạo IAM User với quyền hạn giới hạn.

---

### 2. AWS Identity and Access Management
IAM là dịch vụ giúp bạn kiểm soát quyền truy cập vào các dịch vụ và tài nguyên trong AWS account của mình. IAM cho phép bạn tạo nhiều tài khoản người dùng ( IAM user ) với thông tin xác thực (credentials) và quyền hạn khác nhau.

IAM Principal (chủ thể IAM ) là một thực thể có thể thực hiện các hành động trên tài nguyên nhất định trong AWS account của bạn.
- **Tài khoản AWS và người dùng root**
- **Người dùng IAM**
- **Federated users** (sử dụng web identity hoặc SAML federation)
- **Vai trò IAM**
- Các phiên họp giả định vai trò
- **Dịch vụ AWS**
- **Anonymous users** (không khuyến nghị)

**IAM User:**
- Không phải là tài khoản AWS riêng biệt, IAM Users có mật khẩu riêng để truy cập vào management console hoặc access key / secret key để thực hiện programmatic access (AWS CLI và AWS SDK).
- Khi được tạo ra mặc định **không có bất cứ quyền gì**.
- Không được dùng để quản lý truy cập vào ứng dụng hay hệ điều hành.
- Để cấp quyền cho IAM User chúng ta phải gán **IAM Policy** vào IAM User.

**IAM Group:**
- Để quản lý dễ dàng hơn chúng ta có thể gom nhiều IAM User thành 1 **IAM Group**.
- **IAM Group** không thể là thành viên của 1 IAM Group khác.

![IAM](image/image.png)

---

### 3. AWS Identity and Access Management - IAM policy
- Được viết dưới dạng JSON.
- **IAM Policy** có 2 loại:
  - **Identity-based Policy**: gán với một IAM Principal.
  - **Resource-based Policy**: gán với một AWS Resource.

Cách thức tính quyền của IAM luôn ưu tiên Deny so với Allow, nếu đã có Deny tường minh ( explicit) thì dù cho có allow ở trên một IAM Policy khác thì cũng vẫn luôn là Deny.

![IAM Policy](image/2.png)

---

### 4. AWS Identity and Access Management - IAM Role
- **IAM Role** cho phép xác định một tập hợp quyền truy cập vào các tài nguyên (thông qua việc gán IAM Policy vào IAM role). IAM Role không có thông tin chứng thực (credentials) để truy cập vào management console hay AWS CLI /SDK.
- Khi một IAM User muốn sử dụng IAM Role, IAM User sẽ cần **assume** (đảm nhận) một IAM Role.
- Ngay sau khi assume role, quyền hiện tại của user sẽ được thay bằng quyền đang được cấp cho IAM Role.
- Dịch vụ **AWS STS (Security Token Service)** sẽ tạo ra các thông tin chứng thực tạm thời để truy cập dịch vụ.
- Để một user có thể sử dụng IAM Role, IAM Role sẽ được gán một **Trust Policy**, quy định xem ai có thể sử dụng IAM Role.
- **Ứng dụng thực tế**:
  - Đảm bảo nguyên tắc cấp quyền tối thiểu.
  - Cấp quyền cho các AWS account khác truy cập tài nguyên của AWS account hiện tại.

 ![IAM ROle](image/3.png)

- Ngoài được sử dụng cho IAM User, IAM Role còn được sử dụng để cấp quyền truy cập các resource của AWS cho chính các **AWS Service**.
- **Ví dụ**: Dùng IAM Role cấp quyền cho các ứng dụng chạy bên trong dịch vụ tính toán (EC2) để truy cập các dịch vụ khác mà không cần lưu trữ credentials trên instance.

![IAM Role](image/4.png)

---

## Module 05-03 - Amazon Cognito

Amazon Cognito là dịch vụ được quản lý bởi AWS có chức năng xác thực, cấp phép và quản lý người dùng cho các ứng dụng web và di động. Người dùng có thể đăng nhập trực tiếp bằng tên người dùng và mật khẩu hoặc thông qua một bên thứ ba như Facebook, Amazon hoặc Google.

Hai thành phần chính của Amazon Cognito là:
- **User Pool**: Là thư mục người dùng, cung cấp các tùy chọn đăng ký và đăng nhập cho người dùng ứng dụng.
- **Identity Pool**: Cấp cho người dùng quyền truy cập vào các dịch vụ AWS khác sau khi đã xác thực.

![User pool](image/5.png)
![User pool 2](image/6.png)
![User pool 3](image/7.png)
![Identity Pool](image/8.png)

## Module 05-04 - AWS Organizations
AWS Organizations giúp quản lý và điều hành tập trung môi trường của mình bao gồm nhiều AWS account.

**Tính năng chính:**
- Tạo các tài khoản AWS mới và phân bổ tài nguyên.
- Sắp xếp các AWS account theo **OU (Organization Unit)**.
- Đơn giản hóa việc thanh toán với **thanh toán tập trung (consolidated billing)**.
- Áp dụng chính sách kiểm soát dịch vụ **(Service Control Policies - SCP)** lên các OU hoặc các AWS account. SCP thiết lập giới hạn quyền tối đa (permission guardrails) cho các IAM Principal trong OU/account được gán.
- SCP cũng cho phép thiết lập deny-based policy.

![Origanization](image/9.png)

## Module 05-05 - AWS Identity Center

AWS Identity Center giúp quản lý quyền truy cập tới AWS account và cả các ứng dụng bên ngoài.

- **Identity source**: Có thể nằm trong AWS Identity Center hoặc được liên kết với Active Directory (AWS Managed Microsoft AD, On-premises Microsoft AD).
- **Permission Set**: Xác định khả năng truy cập mà User và Group có đối với các tài khoản AWS trong AWS Organization. Các bộ quyền được lưu trữ trong AWS Identity Center và được cung cấp cho tài khoản AWS dưới dạng IAM roles.

![AWS Identity Center](image/10.png)

## Module 05-06 - Amazon Key Management Service
AWS Key Management Service giúp tạo và quản lý các encryption key, phục vụ cho mục đích encrypt/decrypt dữ liệu trên AWS . ( Encryption at rest)

- Encryption key luôn nằm trong AWS KMS, đảm bảo tiêu chuẩn **FIPS 140-2**.
- **CMK (Customer Managed Key)** là tài nguyên chính trong AWS KMS.
- Thông thường, chúng ta sử dụng CMK để tạo, mã hóa và giải mã **Data Key** – loại khóa được dùng bên ngoài AWS KMS để mã hóa/giải mã dữ liệu thực tế.

![Key Management Service](image/11.png)

## Module 05-07 - AWS Security Hub

AWS Security Hub là dịch vụ cho phép chúng ta thực hiện kiểm tra bảo mật dựa trên các tiêu chuẩn và best practices.
- Security Hub chạy liên tục, kiểm tra cấu hình các dịch vụ trong tài khoản AWS và kiểm tra bảo mật dựa trên các best practice của AWS và tiêu chuẩn ngành (VD: PCI DSS).
- Security Hub cung cấp kết quả kiểm tra dưới dạng điểm số và giúp chúng ta xác định các tài khoản và tài nguyên cụ thể cần được chú ý.

![Security Hub](image/12.png)

![Security Hub2](image.png)