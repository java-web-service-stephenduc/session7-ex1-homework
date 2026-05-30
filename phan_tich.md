# Phân tích bài 1 - Dọn dẹp code đo hiệu năng

## Vấn đề của cách đo thời gian thủ công
Việc chèn `System.currentTimeMillis()` vào từng method trong service vi phạm các nguyên tắc thiết kế sau:

1. **Single Responsibility Principle (SRP)**
   - `TransactionService` đang gánh 2 nhiệm vụ: xử lý nghiệp vụ giao dịch và ghi log hiệu năng.
   - Log hiệu năng là concern kỹ thuật, không phải logic nghiệp vụ chính.

2. **Don't Repeat Yourself (DRY)**
   - Mẫu code `startTime/endTime/in log` lặp lại ở nhiều method.
   - Lặp code làm tăng khả năng sai sót và tốn công bảo trì.

3. **Separation of Concerns (SoC)**
   - Concern cắt ngang (cross-cutting concern) như logging/performance không nên dàn trải trong từng class nghiệp vụ.
   - Nên tách concern này ra một nơi tập trung bằng AOP.

## Hướng giải quyết đúng
Dùng Spring AOP với `@Around` advice để tự động đo thời gian cho tất cả method trong gói `com.bank.digital.transaction.service`.
Cách này giúp code service gọn, dễ đọc, dễ mở rộng và dễ bảo trì.

