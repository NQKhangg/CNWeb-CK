# CNWeb-Posshop
# ☕ Hệ thống POS Quán Cà Phê - CoffeeShop POS

Hệ thống quản lý bán hàng (POS) và quản trị dành riêng cho quán cà phê, được xây dựng hoàn toàn bằng **MERN Stack** (MongoDB, Express.js, React.js, Node.js).

## 🚀 Tính năng chính

### Bảng điều khiển Admin (Dashboard)
- Quản lý sản phẩm (thêm/sửa/xóa/ảnh)
- Quản lý danh mục sản phẩm
- Quản lý nhân viên & phân quyền người dùng
- Thống kê doanh thu theo ngày/tuần/tháng/năm
- Báo cáo sản phẩm bán chạy, xu hướng đơn hàng

### Hệ thống POS (bán hàng tại quầy)
- Giao diện bán hàng trực quan, tối ưu thao tác nhanh
- Tạo đơn hàng, chọn topping/size, giảm giá
- In hóa đơn (hỗ trợ in nhiệt)
- Quản lý kho nguyên liệu cơ bản
- Hỗ trợ thanh toán tiền mặt & ghi nợ

## 🛠️ Công nghệ sử dụng

### Frontend
- React.js + Vite
- Tailwind CSS
- 3. Chạy dự án
Backend
Bashcd coffeeshop-pos-BE
$ npm run dev    # hoặc nodemon server.js
Frontend
Bashcd coffeeshop-pos
$ npm run dev
Truy cập ứng dụng tại:

Frontend: http://localhost:5173
Backend API: http://localhost:3001

📝 Các API chính
Auth

POST /api/auth/login
POST /api/auth/register
GET /api/auth/profile

Products

GET /api/products
POST /api/products
PUT /api/products/:id
DELETE /api/products/:id

Categories

GET /api/categories
POST /api/categories
PUT /api/categories/:id
DELETE /api/categories/:id

Orders

GET /api/orders
POST /api/orders
GET /api/orders/:id
PUT /api/orders/:id/status

Dashboard

GET /api/dashboard/stats
GET /api/dashboard/revenue
GET /api/dashboard/top-products
GET /api/dashboard/order-trends

👥 Tài khoản mẫu (sau khi đăng ký hoặc seed)

Admin: admin@example.com / 123456
Nhân viên: staff@example.com / 123456

🙏 Cảm ơn
Cảm ơn bạn đã quan tâm đến dự án!
Nếu bạn thấy hữu ích, hãy cho mình một ⭐ trên GitHub nhé!
