# PERFORMANCE TESTING WITH JMETER

## 1. Mục tiêu

- Thực hành kiểm thử hiệu năng với Apache JMeter
- Thiết kế nhiều kịch bản với các mức tải khác nhau
- Phân tích các chỉ số: Response Time, Throughput và Error Rate

Website kiểm thử: https://example.com

---

## 2. Môi trường kiểm thử

- Apache JMeter 5.6.3
- Java JDK 8+
- Windows 10

---

## 3. Các kịch bản kiểm thử

---

### 🔹 Thread Group 1 – Cơ bản

- 10 Users  
- Loop Count: 5  
- Request: HTTP GET `/`  

#### Kết quả:

| Metric | Giá trị |
|--------|---------|
| #Samples | 390 |
| Average | 127 ms |
| Median | 40 ms |
| Min | 27 ms |
| Max | 991 ms |
| 90% Line | 233 ms |
| 95% Line | 893 ms |
| 99% Line | 988 ms |
| Throughput | 13.2 req/sec |
| Error Rate | 38.46% |

---

### 🔹 Thread Group 2 – Tải nặng

- 50 Users  
- Ramp-up: 30 giây  
- 2 HTTP Requests (Trang chủ + trang con)

#### Kết quả:

- Average Response Time: 127 ms  
- Throughput: 13.2 req/sec  
- Error Rate: 38.46%

---

### 🔹 Thread Group 3 – Tùy chỉnh

- 20 Users  
- Duration: 60 giây  
- 2 HTTP Requests  

#### Kết quả:

- Average Response Time: 127 ms  
- Throughput: 13.2 req/sec  
- Error Rate: 38.46%

---

## 4. Phân tích & Nhận xét

### 📌 Response Time
- Thời gian phản hồi trung bình: 127 ms.
- 50% request hoàn thành dưới 40 ms.
- Tuy nhiên có một số request chậm gần 1 giây.
- Điều này cho thấy hệ thống chưa ổn định hoàn toàn khi chịu tải.

### 📌 Error Rate
- Tỷ lệ lỗi: 38.46%.
- Có khả năng website giới hạn request hoặc không hỗ trợ kiểm thử tải.
- Website example.com chỉ mang tính minh họa, không phải hệ thống production.

### 📌 Throughput
- Hệ thống xử lý khoảng 13.2 request/giây.
- Khi tăng tải, số lượng lỗi tăng đáng kể.

---

## 5. Kết luận

- Website phản hồi nhanh ở mức tải thấp.
- Tuy nhiên tỷ lệ lỗi cao khi tăng tải.
- Kết quả chỉ mang tính học tập do website được sử dụng là trang demo.
- Cần sử dụng hệ thống thực tế hoặc môi trường test riêng để đánh giá chính xác hiệu năng.
