# Task Management System

Ứng dụng quản lý công việc cá nhân, cho phép người dùng tạo, theo dõi, cập nhật và quản lý tiến độ công việc thông qua giao diện trực quan.

## 1. Công nghệ sử dụng

**Frontend**
- React
- TypeScript
- Vite
- Tailwind CSS
- @dnd-kit (kéo thả công việc)

**Backend**
- Node.js
- Express.js
- SQLite
- better-sqlite3
- JWT Authentication
- bcryptjs

## 2. Chức năng chính

- Đăng ký và đăng nhập tài khoản.
- Tạo, xem, chỉnh sửa và xóa công việc.
- Phân loại công việc theo mức độ ưu tiên.
- Quản lý trạng thái công việc bằng Kanban Board.
- Kéo thả để thay đổi trạng thái công việc.
- Tìm kiếm và lọc công việc.
- Theo dõi thống kê và công việc sắp đến hạn.
- Phân trang danh sách công việc.
- Lưu trữ các công việc đã hoàn thành.
- Mỗi tài khoản chỉ quản lý được công việc của mình.

## 3. Cấu trúc dự án

```
ask-management-system/
├── backend/
│   ├── src/
│   ├── database/
│   ├── .env.example
│   └── package.json
├── public/
├── src/
│   ├── components/
│   ├── pages/
│   ├── services/
│   ├── types/
│   ├── App.tsx
│   └── main.tsx
├── .gitignore
├── package.json
└── README.md
```

## 4. Cài đặt và chạy dự án

### Yêu cầu
- Node.js
- npm

### Bước 1: Tải mã nguồn

```bash
git clone <repository-url>
cd ask-management-system
```

### Bước 2: Cài đặt Frontend

Tại thư mục gốc dự án:

```bash
npm install
```

### Bước 3: Cài đặt Backend

```bash
cd backend
npm install
```

### Bước 4: Cấu hình môi trường

Sao chép file `.env.example` thành `.env` trong thư mục `backend`, sau đó cập nhật các giá trị cấu hình phù hợp.

Ví dụ:

```env
PORT=5000
JWT_SECRET=your_secret_key
JWT_EXPIRES_IN=1d
```

### Bước 5: Khởi tạo cơ sở dữ liệu

Tại thư mục `backend`, chạy:

```bash
npm run db:migrate
```

Lệnh này sẽ tạo các bảng cần thiết trong SQLite.

### Bước 6: Khởi chạy Backend

Tại thư mục `backend`:

```bash
npm run dev
```

Backend mặc định chạy tại:

```text
http://localhost:5000
```

### Bước 7: Khởi chạy Frontend

Mở một terminal khác tại thư mục gốc dự án:

```bash
npm run dev
```

Truy cập địa chỉ được Vite cung cấp, mặc định:

```text
http://localhost:5173
```

## 5. Kiểm tra bản build

Tại thư mục gốc dự án:

```bash
npm run build
```

## 6. Cơ sở dữ liệu

Dự án sử dụng SQLite để lưu trữ thông tin người dùng và công việc. Cơ sở dữ liệu được khởi tạo thông qua các file migration trong Backend.

## 7. Bảo mật

- Mật khẩu được mã hóa bằng bcryptjs trước khi lưu vào cơ sở dữ liệu.
- Sử dụng JWT để xác thực người dùng.
- Các API quản lý công việc yêu cầu token hợp lệ.
- Người dùng chỉ có thể truy cập và quản lý công việc thuộc tài khoản của mình.

---

**Task Management System**