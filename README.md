# BÀI THỰC HÀNH KIỂM THỬ TỰ ĐỘNG END-TO-END VỚI CYPRESS

## 1. Thông tin sinh viên
- Họ và tên: Vũ Văn Tài
- Môn học: Kiểm thử phần mềm  
- Chương: Kiểm thử tĩnh & Thực hành kiểm thử tự động  
- Công cụ sử dụng: Cypress  

---

## 2. Mục tiêu bài thực hành

- Hiểu và thực hành kiểm thử tự động End-to-End (E2E)
- Viết các kịch bản kiểm thử cho một website thương mại điện tử mẫu
- Thực hành sử dụng Cypress để:
  - Tương tác với UI
  - Kiểm tra điều hướng
  - Kiểm tra dữ liệu hiển thị
  - Kiểm tra luồng nghiệp vụ

Website kiểm thử:  
https://www.saucedemo.com

---

## 3. Môi trường thực hiện

- Node.js >= 14
- Cypress
- Visual Studio Code
- Git & GitHub

Kiểm tra phiên bản:

 - node -v
 - npm -v
 - npx cypress --version

## 4. Cài đặt và chạy dự án

### Bước 1: Cài đặt dependencies
- npm install
### Bước 2: Mở giao diện Cypress
- npx cypress open
## 5. Các kịch bản kiểm thử đã thực hiện

### 5.1. Kiểm tra đăng nhập thành công
- Nhập username: `standard_user`
- Nhập password: `secret_sauce`
- Nhấn Login
- Xác minh chuyển hướng đến `/inventory.html`

---

### 5.2. Kiểm tra đăng nhập thất bại
- Nhập thông tin sai
- Kiểm tra hiển thị thông báo lỗi:
  `Username and password do not match`

---

### 5.3. Thêm sản phẩm vào giỏ hàng
- Đăng nhập
- Thêm sản phẩm đầu tiên
- Kiểm tra badge giỏ hàng hiển thị số 1

---

### 5.4. Sắp xếp sản phẩm theo giá (Low → High)
- Chọn bộ lọc `Price (low to high)`
- Kiểm tra sản phẩm đầu tiên có giá thấp nhất

---

### 5.5. Xóa sản phẩm khỏi giỏ hàng
- Thêm sản phẩm
- Nhấn Remove
- Kiểm tra badge giỏ hàng không còn hiển thị

---

### 5.6. Kiểm tra quy trình thanh toán
- Đăng nhập
- Thêm sản phẩm
- Vào giỏ hàng
- Nhấn Checkout
- Điền:
  - First Name: John
  - Last Name: Doe
  - Zip Code: 12345
- Nhấn Continue
- Xác minh chuyển đến `/checkout-step-two.html`

---

## 6. Kết quả thực hiện

- Tất cả test case chạy thành công (PASS)
- Video và screenshot được tạo khi chạy bằng lệnh: `npx cypress run`
## 7. Nhận xét & Đánh giá

- Cypress giúp mô phỏng hành vi người dùng thực tế
- Dễ sử dụng, cú pháp đơn giản
- Hỗ trợ debug trực quan
- Phù hợp cho kiểm thử hồi quy (Regression Testing)
- Giúp giảm thời gian kiểm thử thủ công

---

## 8. Kết luận

Qua bài thực hành này, sinh viên đã:
- Nắm được cách thiết lập môi trường Cypress
- Viết và chạy các test case End-to-End
- Hiểu quy trình kiểm thử tự động trong thực tế
- Thực hành quản lý mã nguồn bằng Git và GitHub

---
