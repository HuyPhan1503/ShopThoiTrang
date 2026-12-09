#SHOP THỜI TRANG - HỆ THỐNG WEBSITE BÁN HÀNG FULLSTACK

> **Đồ án Chuyên ngành** — Xây dựng hệ thống thương mại điện tử kinh doanh thời trang trực tuyến tích hợp thanh toán VietQR, tự động hóa xử lý đơn hàng, gửi email thông báo, chatbot tư vấn và xuất báo cáo Excel.

**Link mã nguồn GitHub:** [https://github.com/HuyPhan1503/ShopThoiTrang](https://github.com/HuyPhan1503/ShopThoiTrang)

---

##Thông tin sinh viên thực hiện
* **Họ và tên:** Phan Nguyễn Gia Huy
* **Mã số sinh viên:** 1250080076
* **Đề tài:** Xây dựng Website bán hàng thời trang trực tuyến (ShopThoiTrang)

---

## Công nghệ sử dụng

| Thành phần | Công nghệ / Thư viện |
| :--- | :--- |
| **Frontend** | React, Vite, React Router DOM, Axios, CSS3 |
| **Backend** | Node.js, Express.js |
| **Cơ sở dữ liệu** | MySQL (`mysql2` Connection Pool) |
| **Bảo mật & Xác thực** | JSON Web Token (JWT), Bcryptjs |
| **Tiện ích & Tích hợp** | VietQR (Thanh toán chuyển khoản), Nodemailer (Gửi email), Multer (Upload ảnh), `xlsx-js-style` (Xuất báo cáo Excel) |
| **Phân tích & Thiết kế** | Draw.io (Use Case, ERD, Class Diagram, Sequence Diagram, Activity Diagram) |

---

## ✨ Các chức năng chính của hệ thống

### 1. Phân hệ Khách hàng (Client)
* **Tài khoản & Bảo mật:** Đăng ký, đăng nhập, quản lý thông tin cá nhân, đổi mật khẩu.
* **Sản phẩm & Tìm kiếm:** Xem danh sách sản phẩm, lọc theo danh mục, tìm kiếm theo từ khóa, xem chi tiết sản phẩm kèm biến thể (kích thước, màu sắc) và đánh giá thực tế.
* **Giỏ hàng & Thanh toán:** Thêm/cập nhật/xóa sản phẩm trong giỏ; áp dụng mã giảm giá (Voucher); hỗ trợ thanh toán **COD** và chuyển khoản qua mã **VietQR**.
* **Quản lý đơn hàng cá nhân:** Theo dõi trạng thái đơn hàng, hủy đơn hoặc gửi yêu cầu hoàn tiền, đánh giá sản phẩm sau khi giao thành công.
* **Hỗ trợ trực tuyến:** Tích hợp Chatbot tư vấn và hệ thống câu hỏi thường gặp (FAQ).

### 2. Phân hệ Quản trị viên (Admin)
* **Dashboard thống kê:** Biểu đồ doanh thu theo ngày (7 ngày, 30 ngày) và theo tháng; thống kê đơn hàng theo trạng thái; danh sách top sản phẩm bán chạy.
* **Quản lý sản phẩm & Biến thể:** Thêm, sửa, xóa sản phẩm; quản lý hình ảnh và số lượng tồn kho theo từng biến thể.
* **Quản lý danh mục & Mã giảm giá:** Tạo và quản lý danh mục sản phẩm, phát hành và kiểm soát điều kiện áp dụng mã khuyến mãi.
* **Quản lý đơn hàng & Hoàn tiền:** Duyệt đơn, cập nhật trạng thái giao hàng, xử lý yêu cầu hoàn tiền và tự động hóa quy trình đơn hàng (`orderAutomationService`).
* **Quản lý người dùng:** Xem danh sách tài khoản, phân quyền người dùng (Admin / Khách hàng).
* **Xuất báo cáo Excel:** Xuất file `.xlsx` định dạng chuyên nghiệp (tô màu trạng thái, căn chỉnh, dòng tổng cộng) cho **Báo cáo Dashboard**, **Danh sách đơn hàng theo khoảng ngày** và **Danh sách sản phẩm & tồn kho**.

---

## 📂 Cấu trúc thư mục dự án

```text
ShopThoiTrang/
├── client/                     # Mã nguồn Frontend (React + Vite)
│   └── src/
│       ├── components/         # Component dùng chung (ProductCard, Pagination, Loading...)
│       ├── pages/              # Giao diện người dùng & trang quản trị Admin
│       ├── services/           # Module gọi API tới Backend
│       └── utils/              # Tiện ích định dạng & xuất báo cáo Excel (exportExcel.js)
├── server/                     # Mã nguồn Backend (Node.js + Express)
│   ├── src/
│   │   ├── config/             # Cấu hình kết nối MySQL (database.js)
│   │   ├── controllers/        # Xử lý logic API (auth, product, order, voucher, user, chat...)
│   │   ├── middlewares/        # Xác thực JWT, phân quyền Admin, upload ảnh, bắt lỗi
│   │   ├── models/             # Truy vấn dữ liệu MySQL
│   │   ├── routes/             # Định nghĩa các tuyến đường RESTful API
│   │   ├── services/           # Nghiệp vụ chuyên sâu (emailService, orderAutomationService, vietqr...)
│   │   └── utils/              # Hàm hỗ trợ (generateToken, hashPassword, vietqr...)
│   ├── uploads/                # Thư mục lưu trữ hình ảnh sản phẩm tải lên
│   ├── automation-config.json  # Cấu hình tự động hóa xử lý đơn hàng
│   └── server.js               # Điểm khởi chạy máy chủ Backend
├── database/                   # Tài liệu cơ sở dữ liệu
├── draw.io/                    # File nguồn sơ đồ phân tích thiết kế (.drawio)
├── images/                     # Hình ảnh sơ đồ ERD, Use Case, Tuần tự, Hoạt động
├── ShopThoiTrangDB_Full.sql    # File SQL đầy đủ cấu trúc bảng và dữ liệu mẫu
└── README.md                   # Tài liệu hướng dẫn dự án
```

---

## 🚀 Hướng dẫn cài đặt và chạy dự án

### Bước 1: Chuẩn bị môi trường
Cài đặt sẵn trên máy tính các công cụ sau:
* **Node.js** (khuyến nghị phiên bản `v18` trở lên)
* **MySQL Server** (thông qua **XAMPP**, **Laragon** hoặc **MySQL Workbench**)
* **Git** và trình soạn thảo mã nguồn (**VS Code**)

### Bước 2: Tải mã nguồn về máy
Mở Terminal / Command Prompt và chạy lệnh:
```bash
git clone [https://github.com/HuyPhan1503/ShopThoiTrang.git](https://github.com/HuyPhan1503/ShopThoiTrang.git)
cd ShopThoiTrang
```

### Bước 3: Khởi tạo Cơ sở dữ liệu (MySQL)
1. Khởi động dịch vụ **MySQL** (trên XAMPP hoặc Laragon).
2. Mở **phpMyAdmin** (`http://localhost/phpmyadmin`) hoặc **MySQL Workbench**.
3. Tạo một cơ sở dữ liệu mới với tên: `ShopThoiTrangDB` (bảng mã `utf8mb4_unicode_ci`).
4. Chọn database `ShopThoiTrangDB` vừa tạo $\rightarrow$ chọn **Import** $\rightarrow$ trỏ tới file **`ShopThoiTrangDB_Full.sql`** nằm ở thư mục gốc dự án và nhấn **Go / Execute** để nạp bảng và dữ liệu mẫu.

### Bước 4: Cài đặt thư viện và chạy Backend (`server`)
Mở cửa sổ Terminal thứ nhất tại thư mục gốc dự án và thực hiện:
```bash
cd server
npm install
```
Tạo file **`.env`** bên trong thư mục `server/` và cấu hình các biến môi trường theo máy của bạn:
```env
PORT=5000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=ShopThoiTrangDB
JWT_SECRET=shop_thoi_trang_secret_key

# Cấu hình gửi email (tùy chọn nếu test gửi mail)
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password
```
Khởi chạy máy chủ Backend:
```bash
npm start
```
*(Hoặc chạy trực tiếp bằng lệnh `node server.js`. Khi terminal hiển thị thông báo kết nối MySQL và server chạy cổng `5000` thành công là hoàn tất).*

### Bước 5: Cài đặt thư viện và chạy Frontend (`client`)
Mở một cửa sổ **Terminal thứ hai** (chạy song song với Terminal của Backend):
```bash
cd client
npm install
npm run dev
```
Sau khi Vite khởi động xong, mở trình duyệt và truy cập:
* **Trang khách hàng (User):** `http://localhost:5173`
* **Trang quản trị (Admin):** `http://localhost:5173/admin`

---

## Tài khoản trải nghiệm (Demo)
* **Tài khoản Quản trị viên (Admin):** `[Điền email Admin trong DB]` / `[Điền mật khẩu]`
* **Tài khoản Khách hàng (User):** `[Điền email User trong DB]` / `[Điền mật khẩu]`

---

## ⚠️ Một số lưu ý khi chạy dự án
* **Chạy song song 2 Terminal:** Phải bật đồng thời cả `server` (cổng `5000`) và `client` (cổng `5173`) thì website mới tải được dữ liệu sản phẩm và đăng nhập.
* **Lệnh khởi chạy Backend:** Thư mục `server` sử dụng lệnh `npm start` (không dùng `npm run dev`).
* **Lỗi kết nối Database:** Kiểm tra lại tên database (`ShopThoiTrangDB`), cổng MySQL (`3306`) và mật khẩu `DB_PASSWORD` trong file `server/.env` cho khớp với cấu hình XAMPP/Laragon trên máy.
