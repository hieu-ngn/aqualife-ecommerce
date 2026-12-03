<div align="center">

<img src="FRONTEND/image/icon.img/logo_web.png" alt="Aqualife Logo" width="96" />

# Aqualife E-Commerce

**Hệ thống thương mại điện tử Full-stack chuyên cung cấp sinh vật cảnh thủy sinh (Cá cảnh, Tép cảnh, Ốc cảnh, Thủy sinh & San hô) và phụ kiện bể cá**

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0.3-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14%2B-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Vanilla JS](https://img.shields.io/badge/Frontend-HTML5%20%7C%20CSS3%20%7C%20Vanilla%20JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/)
[![Pytest](https://img.shields.io/badge/Tests-Pytest%20%2823%20tests%29-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)](https://docs.pytest.org/)

[Tổng quan](#-tổng-quan-dự-án) •
[Tính năng nổi bật](#-tính-năng-nổi-bật) •
[Kiến trúc & Công nghệ](#-kiến-trúc--công-nghệ) •
[Cài đặt & Chạy dự án](#-hướng-dẫn-cài-đặt--chạy-dự-án) •
[Tài khoản & Voucher mẫu](#-tài-khoản-demo--mã-giảm-giá) •
[Tài liệu API](#-tài-liệu-rest-api) •
[Kiểm thử](#-kiểm-thử-tự-động)

</div>

---

## 📖 Tổng quan dự án

**Aqualife E-Commerce** là nền tảng thương mại điện tử hoàn chỉnh (Full-stack) được thiết kế chuyên biệt cho lĩnh vực **sinh vật cảnh & thủy sinh** — nơi đặc thù sản phẩm đòi hỏi quản lý chặt chẽ theo **môi trường nước** (`Nước ngọt`, `Nước lợ`, `Nước mặn`), **kích thước sinh vật (size)** với giá và tồn kho riêng biệt, cũng như quy trình đóng gói, vận chuyển sống (DOA Policy) và bảo toàn tồn kho tuyệt đối.

Hệ thống được xây dựng theo mô hình **Unified Server**: Backend **Python Flask** đồng thời phục vụ toàn bộ hệ thống **RESTful API** (`/api/*`) và **Frontend tĩnh** (`HTML5 / CSS3 / Vanilla JS`) tại một địa chỉ duy nhất (`http://localhost:5000`), không yêu cầu công cụ build phức tạp mà vẫn đảm bảo kiến trúc phân tầng rõ ràng, giao dịch cơ sở dữ liệu toàn vẹn **ACID** và cổng quản trị **Business Intelligence (BI)** chuyên sâu.

> 🎓 **Bối cảnh học thuật:** Đề tài bài tập lớn học phần **Thiết kế Web** — Khoa Công nghệ thông tin, Trường Công nghệ, **Đại học Kinh tế Quốc dân (NEU)**.

---

## ✨ Tính năng nổi bật

### 1. Phân hệ Khách hàng (Storefront — `/html/home.html`)

- **Trang chủ & Khám phá (`home.html`)**: Video nền đại dương trực quan, phân nhóm sinh vật theo hệ sinh thái, sản phẩm nổi bật và nhận xét tiêu biểu từ khách hàng.
- **Danh mục & Bộ lọc đa tiêu chí (`products.html`)**:
  - Danh mục **56 sản phẩm mẫu** chia thành **6 nhóm**: `Cá cảnh`, `Tép cảnh`, `Ốc cảnh`, `Thủy sinh & San hô`, `Thức ăn`, `Bể & Thiết bị`.
  - Tìm kiếm theo tên, lọc kết hợp theo danh mục, **môi trường nước** (`Nước ngọt`, `Nước lợ`, `Nước mặn`), khoảng giá, tình trạng còn hàng và sắp xếp giá/tên.
- **Chi tiết sản phẩm & Phân loại theo kích thước (`product-detail.html`)**:
  - Hỗ trợ nhiều **biến thể kích thước (`sizes` JSONB)** với đơn giá và số lượng tồn kho quản lý độc lập cho từng size (VD: *Size S*, *Size M*, *Size L* hoặc *Frag*, *Bụi Trung*, *Colony*).
  - Hiển thị sản phẩm liên quan và hệ thống **Đánh giá xác thực mua hàng (Verified Purchase Reviews)** (1–5 sao — chỉ khách đã mua sản phẩm mới được gửi đánh giá, hỗ trợ chỉnh sửa/xóa).
- **Trợ lý Tư vấn Bể cá AI (`POST /api/advisor/chat`)**:
  - Gợi ý **Combo Setup bể cá hoàn chỉnh** theo ngân sách và môi trường nước kèm hướng dẫn thông số (nhiệt độ, pH, độ mặn, quy trình thả bể).
  - Gợi ý **loài sinh vật theo ngân sách** (cá, tép, ốc, san hô) dựa trên dữ liệu tồn kho thực tế trong database.
  - Hỏi đáp sản phẩm & kiến thức chăm sóc thủy sinh, tích hợp **bộ lọc miền kiến thức (Off-topic Guard)** tự động từ chối các câu hỏi ngoài lĩnh vực thủy sinh.
- **Giỏ hàng linh hoạt (`cart.html`)**:
  - Hỗ trợ cả **khách chưa đăng nhập** (lưu qua Flask Session tại `/api/cart/session`) và **khách đã đăng nhập** (đồng bộ PostgreSQL tại `/api/cart`).
  - Kiểm tra tồn kho thực tế theo đúng kích thước (`selected_size`) khi thêm hoặc cập nhật số lượng.
- **Thanh toán, Vận chuyển, Voucher & VietQR (`pay.html`)**:
  - **2 phương thức vận chuyển**:
    - *Giao hàng tiêu chuẩn*: `30.000 ₫` (**miễn phí cho đơn từ `500.000 ₫`**).
    - *Giao hàng hỏa tốc (2–4h, thùng xốp oxy)*: `50.000 ₫`.
  - **Hệ thống Mã giảm giá / Voucher**: Hỗ trợ giảm theo `%` (có trần `max_discount`), giảm tiền cố định (`fixed`) và miễn phí vận chuyển (`free_shipping`); kiểm tra điều kiện đơn tối thiểu, hạn sử dụng và giới hạn lượt dùng.
  - **2 phương thức thanh toán**: Thanh toán khi nhận hàng (**COD**) và Chuyển khoản ngân hàng tích hợp **mã VietQR động** tự động cập nhật đúng số tiền sau phí ship & giảm giá.
- **Lịch sử đơn hàng & Tự động hoàn kho (`orders.html`)**:
  - Theo dõi vòng đời 6 trạng thái đơn hàng: `pending` → `confirmed` → `processing` → `shipping` → `completed` / `cancelled`.
  - Khách hàng có thể tự hủy đơn khi đang ở trạng thái `pending` hoặc `confirmed` — hệ thống **tự động hoàn tồn kho đúng kích thước** trong cùng transaction.
- **Tài khoản, Hồ sơ & Hỗ trợ (`auth.html`, `register.html`, `profile.html`, `about.html`, `contact.html`, `policy.html`)**:
  - Đăng ký, đăng nhập, đăng xuất, cập nhật hồ sơ cá nhân và đổi mật khẩu.
  - Trang **Chính sách & Điều khoản (`policy.html`)** đầy đủ (Cam kết sinh vật sống 100% DOA Policy, vận chuyển, bảo hành 1 đổi 1, bảo mật & điều khoản dịch vụ) kèm biểu mẫu gửi yêu cầu hỗ trợ / báo cáo sự cố kiện hàng (**DOA Claim**).

### 2. Phân hệ Quản trị (Admin Portal — `/admin`)

- **Tổng quan hệ sinh thái (Dashboard)**: Thống kê KPI thời gian thực (doanh thu hoàn tất, số đơn theo trạng thái, cảnh báo sắp hết/hết hàng, Top 5 sản phẩm bán chạy, số người dùng).
- **Báo cáo Doanh thu & Phân tích Kinh doanh (BI Dashboard)**:
  - Chọn khoảng thời gian linh hoạt (preset hoặc tùy chọn ngày), gom nhóm theo ngày/tháng, so sánh với kỳ trước và **xuất báo cáo CSV**.
  - Biểu đồ xu hướng doanh thu, cơ cấu doanh thu theo danh mục, **Heatmap khung giờ mua hàng** (Thứ trong tuần × 4 khung giờ), phễu trạng thái đơn hàng & tỷ trọng phương thức thanh toán.
  - **Phân tích ABC sản phẩm** (Nhóm A đóng góp 80%, B 15%, C 5% doanh thu).
  - **Sức khỏe tồn kho**: Cảnh báo sản phẩm sắp hết trong 14 ngày, sản phẩm hết hàng nhưng còn nhu cầu, và hàng tồn đọng 60 ngày chưa phát sinh đơn.
  - **Xu hướng 12 tháng & Dự báo 3 tháng tới** kèm dải sai số ±1 độ lệch chuẩn, nhận định kinh doanh tự động (Insights) và lộ trình đề xuất (Roadmap).
- **Quản lý Sản phẩm & Danh mục**: Thêm/sửa/xóa danh mục & sản phẩm, cấu hình bảng giá & tồn kho chi tiết theo từng kích thước, cập nhật tồn kho hàng loạt (Bulk Stock Update).
- **Điều phối Đơn hàng & Phiếu Hỗ trợ**:
  - Danh sách đơn hàng phân trang, cập nhật trạng thái tuân thủ luồng hợp lệ và tự động hoàn kho khi hủy đơn.
  - Bảng quản lý **Yêu cầu hỗ trợ / Liên hệ khách hàng** (`support_tickets`) kèm chấm đỏ thông báo đơn/phiếu chờ xử lý.
- **Quản lý Người dùng & Cài đặt Cửa hàng**:
  - Phân quyền (`customer` / `admin`), khóa/mở khóa tài khoản (chặn admin tự khóa hoặc tự hạ quyền chính mình).
  - Quản lý thông tin Showroom, Hotline, Email, Giờ mở cửa (`store_settings`) đồng bộ tức thì ra trang Khách hàng.

---

## 🏗 Kiến trúc & Công nghệ

### Tech Stack

| Tầng | Công nghệ sử dụng | Vai trò chính |
| :--- | :--- | :--- |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript (ES6+ `fetch`), Font Awesome 6.5 | Giao diện người dùng & cổng quản trị không cần bước build |
| **Backend** | Python 3.10+, Flask 3.0.3, Flask-CORS 4.0.1, Werkzeug 3.0.3 | RESTful API phân tầng, Session Auth, băm mật khẩu `scrypt`, Unified Static Serving |
| **Database** | PostgreSQL 14+, `psycopg[binary,pool]` (`psycopg3` + `ConnectionPool`) | Lưu trữ quan hệ, JSONB cho biến thể size, Transaction ACID, `dict_row` |
| **Testing & CI** | Pytest 8.2.2, GitHub Actions (Pylint), Postman Collection | Kiểm thử tự động End-to-End (23 test cases), kiểm tra chất lượng mã nguồn |

### Kiến trúc phân tầng (Layered Architecture)

```mermaid
flowchart LR
    Client["Trình duyệt (HTML5 / CSS3 / Vanilla JS)"]
    Flask["Flask Unified Server (BACKEND/app.py)"]
    Routes["Routes Blueprints (routes/*_routes.py)"]
    MW["Middleware (@login_required / @admin_required)"]
    Ctrl["Controllers (controllers/*_controller.py)"]
    Svc["Services & Business Logic (services/*_service.py)"]
    Pool["psycopg3 ConnectionPool (config/database.py)"]
    DB[("PostgreSQL (aqualife)")]

    Client -->|"Static Assets (/html, /css, /js)"| Flask
    Client -->|"REST API (/api/* + Session Cookie)"| Flask
    Flask --> Routes --> MW --> Ctrl --> Svc --> Pool --> DB
```

### Nguyên tắc An toàn dữ liệu & Nghiệp vụ cốt lõi

1. **Backend là nguồn chân lý duy nhất (Single Source of Truth)**: Giá sản phẩm, phí vận chuyển, giảm giá voucher và tổng tiền đơn hàng luôn được tính lại hoàn toàn phía máy chủ từ dữ liệu trong PostgreSQL — không bao giờ tin giá do trình duyệt gửi lên.
2. **Giao dịch đặt hàng ACID chống Race Condition**: Luồng `POST /api/orders` thực thi trọn vẹn trong **1 Database Transaction**:
   - Khóa bi quan các dòng sản phẩm bằng `SELECT ... FROM products WHERE id = ANY(%s) ORDER BY id FOR UPDATE` (và khóa dòng voucher bằng `FOR UPDATE` nếu áp dụng mã).
   - Kiểm tra sản phẩm `active` và đủ tồn kho đúng theo kích thước đã chọn; bất kỳ lỗi nào sẽ `ROLLBACK` toàn bộ.
   - Lưu **Historical Snapshot** (`product_name`, `unit_price`, `size_label`, `subtotal`) vào `order_items` để hóa đơn cũ không bị sai lệch khi giá sản phẩm thay đổi trong tương lai.
   - Trừ tồn kho đúng size, tăng `used_count` voucher và làm trống giỏ hàng nguyên tử.
3. **Quy tắc tính Doanh thu chuẩn**: Doanh thu thực tế chỉ tính trên các đơn hàng có trạng thái `completed`; đơn `pending` hoặc `cancelled` không được tính vào doanh thu.
4. **Bảo mật & Phân quyền (RBAC)**: Mật khẩu băm bằng `werkzeug.security` (`scrypt`), không bao giờ trả `password_hash` trong API response; kiểm soát quyền chặt chẽ qua `@login_required`, `@admin_required` và kiểm tra quyền sở hữu tài nguyên (`order.user_id == current_user.id`).
5. **Tự động nâng cấp lược đồ (`_ensure_schema`)**: Khi khởi động, `BACKEND/app.py` tự động đảm bảo các bảng/cột mở rộng (`vouchers`, `support_tickets`, `store_settings`, cột vận chuyển & voucher trên `orders`, `size_label` trên `order_items`) tồn tại mà không làm hỏng dữ liệu cũ.

---

## 📁 Cấu trúc thư mục

```text
aqualife-ecommerce/
├── README.md                                  # Tài liệu giới thiệu & hướng dẫn dự án
├── WORKFLOW.md                                # Quy tắc làm việc Git/GitHub của nhóm
├── agent.md                                   # Tài liệu đặc tả kiến trúc & bộ nhớ dự án
├── .github/
│   └── workflows/
│       └── pylint.yml                         # CI tự động kiểm tra chất lượng code Python
├── DATABASE/
│   ├── schema.sql                             # DDL khởi tạo 9 bảng cốt lõi, indexes & triggers
│   └── seed.sql                               # Dữ liệu mẫu (users, 6 categories, 56 products, orders, reviews, 5 vouchers)
├── DOCS/
│   ├── requirements.md                        # Đặc tả yêu cầu hệ thống
│   ├── architecture.md                        # Tài liệu kiến trúc hệ thống
│   ├── database.md                            # Thiết kế cơ sở dữ liệu chi tiết
│   ├── api.md                                 # Đặc tả API
│   ├── Aqualife_Postman_Collection.json       # Bộ sưu tập Postman test toàn bộ API
│   ├── BAO_CAO_THIET_KE_WEB_AQUALIFE_NEU.md   # Báo cáo đồ án môn học (Markdown)
│   └── BAO_CAO_THIET_KE_WEB_AQUALIFE_NEU.docx # Báo cáo đồ án môn học (Word)
├── BACKEND/
│   ├── app.py                                 # Flask Application Factory, auto-migration & Unified Static Server
│   ├── requirements.txt                       # Thư viện Python cần thiết
│   ├── .env.example                           # Mẫu file cấu hình biến môi trường
│   ├── config/
│   │   └── database.py                        # PostgreSQL ConnectionPool & get_db_cursor(commit=...)
│   ├── middleware/
│   │   ├── auth.py                            # Decorator @login_required
│   │   └── admin.py                           # Decorator @admin_required
│   ├── routes/                                # Đăng ký URL Blueprints (auth, category, product, cart, order, voucher, user, review, admin)
│   ├── controllers/                           # Xử lý HTTP request/response + advisor_controller.py (AI Chatbox)
│   ├── services/                              # Nghiệp vụ & SQL transactions (order, cart, product, voucher, analytics, dashboard, auth, user, review)
│   ├── utils/
│   │   └── responses.py                       # Chuẩn hóa JSON response {success, data/message}
│   ├── scripts/
│   │   ├── seed_bi_demo.py                    # Script sinh ~800 đơn demo 12 tháng cho BI Dashboard
│   │   └── seed_reviews.py                    # Script bổ sung dữ liệu đánh giá mẫu
│   └── tests/                                 # Bộ kiểm thử tự động Pytest (23 test cases)
│       ├── test_m08_shop_orders.py
│       ├── test_full_project.py
│       ├── test_revenue_analytics.py
│       └── test_size_stock.py
└── FRONTEND/
    ├── index.html                             # Chuyển hướng về html/home.html
    ├── admin/
    │   └── index.html                         # Lối tắt mở trang quản trị
    ├── html/                                  # 13 trang giao diện (home, products, product-detail, cart, pay, orders, profile, auth, register, about, contact, policy, admin)
    ├── css/                                   # Stylesheets riêng theo từng trang & BI Dashboard
    ├── js/                                    # Logic giao diện & kết nối REST API (common.js, products.js, pay.js, admin.js, admin-bi.js...)
    ├── json/
    │   └── products.json                      # Metadata bổ trợ giao diện
    ├── image/                                 # Logo, icons và ảnh sản phẩm phân theo loài (fish, shrimp, snail, coral)
    └── video/                                 # Video nền đại dương & giới thiệu
```

---

## 🗄 Thiết kế Cơ sở dữ liệu

Hệ thống sử dụng **11 bảng** trong PostgreSQL (9 bảng khởi tạo từ `DATABASE/schema.sql` kèm trigger tự động cập nhật `updated_at`, và 2 bảng quản trị tự động khởi tạo khi chạy server):

| Bảng | Mô tả | Nguồn khởi tạo |
| :--- | :--- | :--- |
| `users` | Tài khoản khách hàng và quản trị viên (`role`, `status`, `password_hash`) | `DATABASE/schema.sql` |
| `categories` | Danh mục sản phẩm (6 nhóm sinh vật & phụ kiện) | `DATABASE/schema.sql` |
| `products` | Sản phẩm kèm `water_type`, tồn kho tổng và mảng biến thể kích thước `sizes` (`JSONB`) | `DATABASE/schema.sql` |
| `cart` | Giỏ hàng gắn 1–1 với từng tài khoản khách hàng | `DATABASE/schema.sql` |
| `cart_items` | Chi tiết sản phẩm trong giỏ hàng kèm `selected_size` và `unit_price` | `DATABASE/schema.sql` |
| `orders` | Đơn hàng kèm thông tin giao hàng, `shipping_method`, `shipping_fee`, `voucher_code`, `discount_amount`, `total_amount` | `DATABASE/schema.sql` |
| `order_items` | Snapshot lịch sử từng dòng sản phẩm đã đặt (`product_name`, `unit_price`, `quantity`, `size_label`) | `DATABASE/schema.sql` |
| `reviews` | Đánh giá sản phẩm (1–5 sao), ràng buộc duy nhất `(user_id, product_id)` | `DATABASE/schema.sql` |
| `vouchers` | Mã giảm giá (`percent`, `fixed`, `free_shipping`), điều kiện đơn tối thiểu, giới hạn lượt dùng & thời hạn | `DATABASE/schema.sql` |
| `support_tickets` | Phiếu yêu cầu hỗ trợ, liên hệ và báo cáo sự cố DOA từ khách hàng | Tự động (`app.py`) |
| `store_settings` | Cấu hình thông tin liên hệ cửa hàng đồng bộ giữa Admin và Storefront | Tự động (`dashboard_service.py`) |

---

## 🚀 Hướng dẫn Cài đặt & Chạy dự án

### Yêu cầu môi trường (Prerequisites)

- **Python**: phiên bản `3.10` trở lên
- **PostgreSQL**: phiên bản `14` trở lên (có sẵn lệnh `psql` hoặc quản lý qua **pgAdmin 4**)
- **Git**

### Bước 1: Clone mã nguồn

```bash
git clone https://github.com/hieu-ngn/aqualife-ecommerce.git
cd aqualife-ecommerce
```

### Bước 2: Khởi tạo Cơ sở dữ liệu PostgreSQL

Tạo database tên `aqualife`, sau đó chạy lần lượt `schema.sql` và `seed.sql`:

```bash
# Tạo database mới (nếu chưa có)
psql -U postgres -c "CREATE DATABASE aqualife;"

# Khởi tạo bảng, ràng buộc, chỉ mục và trigger
psql -U postgres -d aqualife -f DATABASE/schema.sql

# Nạp dữ liệu mẫu (người dùng, 6 danh mục, 56 sản phẩm, đơn hàng, đánh giá, 5 voucher)
psql -U postgres -d aqualife -f DATABASE/seed.sql
```

*(Hoặc bạn có thể mở **pgAdmin 4**, tạo database `aqualife`, mở Query Tool và chạy lần lượt nội dung hai tệp `DATABASE/schema.sql` và `DATABASE/seed.sql`.)*

### Bước 3: Cài đặt môi trường Python & phụ thuộc Backend

```bash
cd BACKEND

# Tạo môi trường ảo (khuyến nghị)
python -m venv .venv

# Kích hoạt môi trường ảo:
# - Windows (PowerShell):
.venv\Scripts\Activate.ps1
# - Windows (CMD):
# .venv\Scripts\activate.bat
# - macOS / Linux:
# source .venv/bin/activate

# Cài đặt các thư viện cần thiết
pip install -r requirements.txt
```

### Bước 4: Cấu hình biến môi trường (`BACKEND/.env`)

Sao chép tệp mẫu và cập nhật thông tin kết nối PostgreSQL của bạn:

```bash
# Windows (PowerShell)
Copy-Item .env.example .env

# macOS / Linux
cp .env.example .env
```

Chỉnh sửa `BACKEND/.env`:

| Biến môi trường | Bắt buộc | Mặc định | Mô tả |
| :--- | :---: | :--- | :--- |
| `DATABASE_URL` | ✅ | *(không có)* | Chuỗi kết nối PostgreSQL, VD: `postgresql://postgres:your_password@localhost:5432/aqualife` |
| `SECRET_KEY` | Khuyến nghị | `dev-secret` | Chuỗi bí mật ký Flask Session Cookie (nên đặt chuỗi ngẫu nhiên dài) |
| `FLASK_ENV` | Không | `development` | Môi trường chạy Flask |
| `FLASK_DEBUG` | Không | `0` | Đặt `1` để bật chế độ debug & auto-reload khi phát triển |
| `HOST` | Không | `0.0.0.0` | Địa chỉ lắng nghe của server |
| `PORT` | Không | `5000` | Cổng chạy server |
| `CORS_ORIGINS` | Không | `http://127.0.0.1:5500, http://localhost:5500, http://127.0.0.1:5000, http://localhost:5000` | Danh sách origin được phép gọi API kèm cookie (`supports_credentials=True`) |

### Bước 5: Khởi chạy ứng dụng

Từ thư mục `BACKEND/`:

```bash
python app.py
```

Sau khi server khởi chạy thành công, mở trình duyệt tại:

- **Trang khách hàng (Storefront)**: [http://localhost:5000](http://localhost:5000) *(tự chuyển hướng tới `/html/home.html`)*
- **Cổng quản trị (Admin Portal)**: [http://localhost:5000/admin](http://localhost:5000/admin) *(tự chuyển hướng tới `/html/admin.html`)*
- **Kiểm tra trạng thái hệ thống (Health Check)**: [http://localhost:5000/api/health](http://localhost:5000/api/health)

---

## 📊 Nạp dữ liệu Demo cho BI Dashboard (Tùy chọn)

File `DATABASE/seed.sql` chỉ chứa một vài đơn hàng cơ bản. Để trải nghiệm trọn vẹn **Báo cáo Doanh thu & Phân tích Kinh doanh (BI)** (biểu đồ 12 tháng, dự báo 3 tháng tới, phân tích ABC, heatmap khung giờ và cảnh báo tồn kho), chạy script sinh dữ liệu demo (chỉ dùng cho môi trường dev):

```bash
cd BACKEND

# Sinh ~45 khách hàng & ~800 đơn hàng demo trong 12 tháng gần nhất (email *@demo.aqualife.test)
python scripts/seed_bi_demo.py

# Xóa sạch toàn bộ dữ liệu demo BI khi không cần nữa
python scripts/seed_bi_demo.py --clean
```

- Script có tính **idempotent** (chạy lại sẽ tự làm sạch dữ liệu demo cũ và sinh mới mốc thời gian theo ngày hiện tại, không làm thay đổi tồn kho gốc).
- Mật khẩu đăng nhập của các tài khoản khách hàng demo BI: `Demo@12345`.
- Ngoài ra có thể chạy `python scripts/seed_reviews.py` để bổ sung dữ liệu đánh giá mẫu.

---

## 🔑 Tài khoản Demo & Mã giảm giá

### Tài khoản mẫu (từ `DATABASE/seed.sql` — chỉ dùng cho dev/test)

| Vai trò | Email | Mật khẩu | Trạng thái | Ghi chú |
| :--- | :--- | :--- | :---: | :--- |
| **Admin** | `admin@aqualife.com` | `Admin@123` | `active` | Toàn quyền truy cập `/admin` |
| **Customer** | `khach1@aqualife.com` | `Customer@123` | `active` | Có sẵn đơn `completed` và đánh giá |
| **Customer** | `khach2@aqualife.com` | `Customer@123` | `active` | Có sẵn đơn `pending` |
| **Customer** | `khach3@aqualife.com` | `Customer@123` | `inactive` | Dùng kiểm thử tài khoản bị khóa |

### Mã giảm giá / Voucher mặc định

| Mã Voucher | Loại giảm | Mức giảm | Giảm tối đa | Đơn tối thiểu | Giới hạn lượt |
| :--- | :--- | :--- | :---: | :---: | :---: |
| `AQUALIFE10` | Phần trăm (`percent`) | `10%` | `50.000 ₫` | `200.000 ₫` | Không giới hạn |
| `FREESHIP` | Miễn phí vận chuyển (`free_shipping`) | `100%` phí ship | `50.000 ₫` | `0 ₫` | Không giới hạn |
| `AQUANEW` | Giảm cố định (`fixed`) | `30.000 ₫` | — | `100.000 ₫` | `100` lượt |
| `VIP50K` | Giảm cố định (`fixed`) | `50.000 ₫` | — | `500.000 ₫` | Không giới hạn |
| `OCEAN20` | Phần trăm (`percent`) | `20%` | `100.000 ₫` | `300.000 ₫` | `50` lượt |

---

## 📡 Tài liệu REST API

Mọi API đều tuân thủ chuẩn phản hồi JSON thống nhất:

```json
// Thành công (200 / 201)
{ "success": true, "data": { ... } }

// Thất bại (400 / 401 / 403 / 404 / 409 / 422 / 500)
{ "success": false, "message": "Mô tả lỗi cụ thể" }
```

> 📬 Bạn có thể import trực tiếp file [`DOCS/Aqualife_Postman_Collection.json`](DOCS/Aqualife_Postman_Collection.json) vào Postman để kiểm thử nhanh, hoặc xem đặc tả chi tiết tại [`DOCS/api.md`](DOCS/api.md).

<details>
<summary><strong>Xem danh sách đầy đủ các Endpoints theo phân hệ</strong></summary>

### Hệ thống, Công khai & Trợ lý AI
| Method | Endpoint | Quyền | Mô tả |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/health` | Public | Kiểm tra kết nối Server & PostgreSQL |
| `GET` | `/api/store-info` | Public | Lấy thông tin showroom, hotline, giờ mở cửa |
| `POST` | `/api/contacts` | Public | Gửi yêu cầu liên hệ / tư vấn / báo cáo DOA |
| `POST` | `/api/advisor/chat` | Public | Chatbox tư vấn bể cá, combo theo ngân sách & hỏi đáp thủy sinh |

### Xác thực & Hồ sơ cá nhân (`/api/auth`, `/api/users`)
| Method | Endpoint | Quyền | Mô tả |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/auth/register` | Public | Đăng ký tài khoản mới |
| `POST` | `/api/auth/login` | Public | Đăng nhập & khởi tạo phiên làm việc (Session Cookie) |
| `POST` | `/api/auth/logout` | Login | Đăng xuất |
| `GET` | `/api/auth/me` | Login | Lấy thông tin tài khoản hiện tại |
| `GET` | `/api/users/me` | Login | Xem hồ sơ cá nhân |
| `PUT` | `/api/users/me` | Login | Cập nhật tên, số điện thoại, địa chỉ |
| `PUT` | `/api/users/me/password` | Login | Đổi mật khẩu (xác thực mật khẩu cũ) |

### Danh mục, Sản phẩm & Đánh giá
| Method | Endpoint | Quyền | Mô tả |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/categories` | Public | Danh sách danh mục hoạt động |
| `GET` | `/api/categories/:id` | Public | Chi tiết danh mục |
| `GET` | `/api/products` | Public | Danh sách sản phẩm (hỗ trợ lọc, tìm kiếm, sắp xếp) |
| `GET` | `/api/products/:id` | Public | Chi tiết sản phẩm kèm biến thể kích thước & tồn kho |
| `GET` | `/api/reviews` | Public | Đánh giá nổi bật cho trang chủ |
| `GET` | `/api/products/:id/reviews` | Public | Danh sách đánh giá của một sản phẩm |
| `POST` | `/api/products/:id/reviews` | Login | Gửi đánh giá (yêu cầu đã mua sản phẩm) |
| `PUT` | `/api/reviews/:id` | Login | Chỉnh sửa đánh giá của bản thân |
| `DELETE` | `/api/reviews/:id` | Login | Xóa đánh giá của bản thân |

### Giỏ hàng (`/api/cart`)
| Method | Endpoint | Quyền | Mô tả |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/cart` | Login | Xem giỏ hàng lưu trong DB |
| `POST` | `/api/cart` | Login | Thêm sản phẩm (kèm `selected_size`) vào giỏ hàng |
| `PUT` | `/api/cart/:item_id` | Login | Cập nhật số lượng sản phẩm trong giỏ |
| `DELETE` | `/api/cart/:item_id` | Login | Xóa một sản phẩm khỏi giỏ |
| `DELETE` | `/api/cart` | Login | Làm trống giỏ hàng |
| `GET/POST/PUT/DELETE` | `/api/cart/session` *(và `/session/:product_id`)* | Public | Quản lý giỏ hàng khách vãng lai qua Flask Session |

### Mã giảm giá & Đơn hàng (`/api/vouchers`, `/api/orders`)
| Method | Endpoint | Quyền | Mô tả |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/vouchers` | Public | Danh sách mã giảm giá đang hoạt động |
| `POST` | `/api/vouchers/apply` | Public | Kiểm tra & tính thử số tiền giảm giá cho mã voucher |
| `POST` | `/api/orders` | Login | Đặt hàng (ACID Transaction, trừ tồn kho, áp dụng ship & voucher) |
| `GET` | `/api/orders` | Login | Lịch sử đơn hàng của khách đang đăng nhập |
| `GET` | `/api/orders/:id` | Login | Chi tiết đơn hàng của khách |
| `PATCH` | `/api/orders/:id/cancel` | Login | Hủy đơn hàng (`pending`/`confirmed`) & tự động hoàn kho |

### Quản trị hệ thống (`/api/admin` — yêu cầu `@admin_required`)
| Method | Endpoint | Mô tả |
| :--- | :--- | :--- |
| `GET` | `/api/admin/dashboard` | Tổng quan KPI kinh doanh, tồn kho, top sản phẩm |
| `GET` | `/api/admin/revenue` | Dữ liệu BI doanh thu, heatmap, phân tích ABC, sức khỏe tồn kho & dự báo |
| `GET` | `/api/admin/products/performance` | Hiệu quả kinh doanh chi tiết theo từng sản phẩm |
| `GET / POST` | `/api/admin/categories` | Danh sách & tạo danh mục mới |
| `PUT / DELETE` | `/api/admin/categories/:id` | Cập nhật & xóa danh mục an toàn |
| `GET / POST` | `/api/admin/products` | Danh sách & thêm sản phẩm mới |
| `POST` | `/api/admin/products/bulk` | Cập nhật tồn kho / trạng thái sản phẩm hàng loạt |
| `PUT / DELETE` | `/api/admin/products/:id` | Cập nhật & xóa sản phẩm |
| `GET` | `/api/admin/orders` | Danh sách toàn bộ đơn hàng (hỗ trợ lọc & phân trang) |
| `PATCH` | `/api/admin/orders/:id/status` | Cập nhật trạng thái đơn hàng (tự động hoàn kho khi hủy) |
| `GET` | `/api/admin/users` | Danh sách người dùng |
| `PATCH` | `/api/admin/users/:id/status` | Khóa / mở khóa tài khoản người dùng |
| `PATCH` | `/api/admin/users/:id/role` | Thay đổi vai trò (`customer` / `admin`) |
| `GET / PUT` | `/api/admin/settings` | Xem & cập nhật thông tin cửa hàng |
| `GET` | `/api/admin/contacts` | Danh sách phiếu yêu cầu hỗ trợ / DOA |
| `PATCH / DELETE` | `/api/admin/contacts/:id` | Xử lý trạng thái, ghi chú hoặc xóa phiếu hỗ trợ |

</details>

---

## 🧪 Kiểm thử tự động

Dự án có bộ kiểm thử tự động **Pytest** gồm **23 test cases** chia làm 4 module kiểm thử:

| Tệp kiểm thử | Phạm vi kiểm thử |
| :--- | :--- |
| `BACKEND/tests/test_m08_shop_orders.py` | Danh mục, sản phẩm, giỏ hàng DB/Session, đặt hàng ACID, rollback khi thiếu tồn kho, lịch sử & hủy đơn |
| `BACKEND/tests/test_full_project.py` | Unified static serving, hồ sơ cá nhân & đổi mật khẩu, đánh giá xác thực mua hàng, toàn bộ quản trị Admin, AI Chatbox & bộ lọc ngoài lề |
| `BACKEND/tests/test_revenue_analytics.py` | Phân quyền BI, validate tham số ngày, tính toán doanh thu khớp DB, gom nhóm tháng, hiệu quả sản phẩm |
| `BACKEND/tests/test_size_stock.py` | Tổng tồn kho từ các size, chặn tồn kho âm, giới hạn giỏ hàng theo size, trừ/hoàn kho đúng size & bulk update |

Chạy toàn bộ bộ test (yêu cầu PostgreSQL đang hoạt động và đã cấu hình `BACKEND/.env`):

```bash
cd BACKEND
python -m pytest tests -v
```

Hoặc chạy gọn:

```bash
cd BACKEND
python -m pytest tests -q
```

---

## 📚 Tài liệu bổ sung trong Repository

- [`DOCS/requirements.md`](DOCS/requirements.md) — Đặc tả yêu cầu chức năng & phi chức năng
- [`DOCS/architecture.md`](DOCS/architecture.md) — Kiến trúc hệ thống & luồng dữ liệu
- [`DOCS/database.md`](DOCS/database.md) — Lược đồ cơ sở dữ liệu & từ điển dữ liệu
- [`DOCS/api.md`](DOCS/api.md) — Đặc tả chi tiết các REST API endpoints
- [`DOCS/Aqualife_Postman_Collection.json`](DOCS/Aqualife_Postman_Collection.json) — Bộ sưu tập Postman dùng để test API
- [`DOCS/BAO_CAO_THIET_KE_WEB_AQUALIFE_NEU.md`](DOCS/BAO_CAO_THIET_KE_WEB_AQUALIFE_NEU.md) — Báo cáo đầy đủ đồ án môn Thiết kế Web
- [`WORKFLOW.md`](WORKFLOW.md) — Quy tắc làm việc nhóm với Git/GitHub (Branching, Conventional Commits, Pull Request & Code Review)

---

## 👥 Nhóm phát triển

Dự án được thực hiện bởi nhóm sinh viên ngành **Công nghệ thông tin — Trường Công nghệ, Đại học Kinh tế Quốc dân (NEU)** dưới sự hướng dẫn của giảng viên **Phạm Hồng Thảo**:

| STT | Thành viên | Vai trò chính |
| :-: | :--- | :--- |
| 1 | **Nguyễn Minh Hiếu** | Nhóm trưởng • Kiến trúc tổng thể, PostgreSQL, luồng Giỏ hàng – Thanh toán ACID, Cổng quản trị Admin & BI, Pytest |
| 2 | **Trần Xuân Dương** | Backend • Hệ thống Xác thực & Phân quyền (Auth/RBAC), Hồ sơ cá nhân & Đánh giá xác thực mua hàng |
| 3 | **Trần Anh Tuấn** | Frontend • Trang chủ, Danh mục & Bộ lọc đa tiêu chí, Chi tiết sản phẩm & Chuẩn hóa dữ liệu sinh vật cảnh |
| 4 | **Nguyễn Thị Hồng Diệp** | Frontend & UI/UX • Giỏ hàng, Thanh toán, Lịch sử đơn hàng, Hồ sơ, Liên hệ, Chính sách & Biên soạn tài liệu |

---

## 🤝 Đóng góp & Quy trình Git

Nhóm tuân thủ quy trình làm việc chuẩn được mô tả chi tiết trong [`WORKFLOW.md`](WORKFLOW.md):

1. Luôn kéo code mới nhất từ `main` trước khi bắt đầu task (`git pull origin main`).
2. Tạo branch riêng theo quy ước: `feature/<ten-chuc-nang>`, `fix/<ten-bug>`, `refactor/<noi-dung>` hoặc `docs/<noi-dung>`.
3. Viết commit theo chuẩn **Conventional Commits** (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`).
4. Mở **Pull Request** vào `main`, vượt qua kiểm tra `pytest` / `pylint` và được review trước khi merge.
