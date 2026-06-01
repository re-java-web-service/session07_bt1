# PHÂN TÍCH BÀI TOÁN

## Vấn đề của cách làm hiện tại

Trong `TransactionService`, logic đo thời gian thực thi đang được viết trực tiếp bên trong phương thức nghiệp vụ:

* `System.currentTimeMillis()`
* tính toán thời gian chạy
* in log

Điều này gây ra hiện tượng:

* Code Tangling (logic nghiệp vụ bị trộn với logic logging)
* Code Duplication (lặp lại cùng một đoạn code ở nhiều nơi)
* Khó bảo trì và mở rộng

---

## Nguyên tắc thiết kế bị vi phạm

### 1. Single Responsibility Principle (SRP)

Một class chỉ nên có một trách nhiệm duy nhất.

Hiện tại `TransactionService` đang làm 2 việc:

1. Xử lý thanh toán
2. Đo và ghi log hiệu năng

Điều này vi phạm nguyên tắc SRP.

---

### 2. Separation of Concerns (SoC)

Logic nghiệp vụ và logic kỹ thuật (logging/performance monitoring) phải được tách riêng.

Việc chèn trực tiếp code đo thời gian vào service làm cho các concern bị trộn lẫn với nhau.

---

## Giải pháp bằng Spring AOP

Sử dụng Aspect với `@Around Advice` để:

* tự động chặn các method trong package `service`
* đo thời gian thực thi
* ghi log hiệu năng

Ưu điểm:

* Không cần viết lặp code logging
* Service sạch và dễ đọc hơn
* Dễ bảo trì
* Có thể áp dụng cho toàn bộ hệ thống chỉ bằng 1 Aspect
