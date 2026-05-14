# Hệ thống cửa hàng Laptop (Laptop Shop)

Đây là mã nguồn hệ thống quản lý và bán Laptop, bao gồm:
- **Frontend**: Next.js (React)
- **Backend**: Spring Boot (Java 17)
- **Database**: MySQL 8.0

Dự án đã được đóng gói hoàn chỉnh bằng Docker. Bất kỳ ai cũng có thể dễ dàng khởi chạy toàn bộ hệ thống (bao gồm cả dữ liệu mẫu) chỉ với 1 lệnh duy nhất mà không cần cài đặt Java hay Node.js.

## 🚀 Yêu cầu hệ thống

Bạn chỉ cần cài đặt 2 phần mềm sau trên máy tính của mình:
1. [Git](https://git-scm.com/downloads) (để tải code)
2. [Docker Desktop](https://www.docker.com/products/docker-desktop/) (để chạy môi trường ảo hóa)

## 🛠 Hướng dẫn cài đặt và chạy dự án

**Bước 1: Tải mã nguồn về máy**
Mở Terminal/Command Prompt và chạy lệnh:
```bash
git clone <đường-dẫn-repo-github-của-bạn>
cd project_TTCS
```

**Bước 2: Khởi động hệ thống**
Đảm bảo ứng dụng Docker Desktop đang được mở. Gõ lệnh sau vào Terminal:
```bash
docker compose up -d --build
```
Lệnh này sẽ tự động tải các hệ điều hành ảo, cấu hình database và khởi chạy cả Frontend lẫn Backend. Lần chạy đầu tiên có thể mất từ 2-5 phút tùy thuộc vào tốc độ mạng của bạn.

**Bước 3: Truy cập hệ thống**
Sau khi lệnh chạy xong, đợi thêm khoảng 15-20 giây để Database nạp dữ liệu mẫu ban đầu. Sau đó truy cập các đường dẫn sau:
- 🌐 **Giao diện người dùng (Frontend)**: [http://localhost:3000](http://localhost:3000)
- ⚙️ **API Docs (Swagger Backend)**: [http://localhost:8080/docs](http://localhost:8080/docs)

**Tài khoản Admin mặc định:**
- Email: `admin@gmail.com`
- Password: `admin`

## 🛑 Cách dừng dự án
Khi không dùng nữa, để giải phóng RAM cho máy tính, bạn gõ lệnh:
```bash
docker compose down
```

---

## ⚠️ Lưu ý về các tính năng nâng cao (Thanh toán, Gửi Mail, AI Chatbot)

Để đảm bảo an toàn thông tin cá nhân của lập trình viên, các khóa bảo mật (API Keys/Secrets) của các dịch vụ bên thứ ba đã được loại bỏ khỏi mã nguồn công khai này. 

Hệ thống sẽ hoạt động bình thường ở các chức năng lõi (xem sản phẩm, thêm giỏ hàng, quản lý người dùng, v.v.). Tuy nhiên, nếu bạn muốn test các tính năng nâng cao, bạn cần tự tạo tài khoản và lấy Key của riêng mình để gắn vào cấu hình.

Cụ thể, bạn hãy tìm file `docker-compose.yml`, ở phần `environment` của `backend`, hãy bổ sung các biến môi trường sau tương ứng với key của bạn:

```yaml
# Ví dụ cấu hình (Thay thế bằng Key của bạn)
- MOMO_PARTNER_CODE=your_code
- MOMO_ACCESS_KEY=your_key
- MOMO_SECRET_KEY=your_secret
- VNPAY_TMN_CODE=your_tmn
- VNPAY_HASH_SECRET=your_hash
- STRIPE_SECRET_KEY=your_stripe_key
- MAIL_USERNAME=your_gmail@gmail.com
- MAIL_PASSWORD=your_gmail_app_password
- GEMINI_KEY=your_gemini_api_key
```
