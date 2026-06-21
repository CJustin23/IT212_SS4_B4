# BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp tối ưu hóa thuật toán)

## Đáp án lựa chọn

**Phương án B**

---

## Giải thích lý do lựa chọn

Phương án B là lựa chọn tối ưu nhất vì áp dụng đúng tinh thần của **Iterative Prompting**: đánh giá kết quả ban đầu, xác định chính xác điểm chưa tối ưu và cung cấp yêu cầu kỹ thuật cụ thể để AI cải thiện lời giải.

Prompt này chỉ rõ:

* Thuật toán hiện tại là đệ quy cổ điển.
* Độ phức tạp thời gian hiện tại là O(2^N).
* Vấn đề thực tế là chương trình bị treo khi `n = 50`.
* Kỹ thuật cần sử dụng là **Dynamic Programming (Tabulation hoặc Memoization)**.
* Mục tiêu hiệu năng là đưa độ phức tạp về **O(N)**.
* Giữ nguyên kiểu dữ liệu trả về là `long`.

Ví dụ:

```text
Hàm fib đệ quy trên có độ phức tạp O(2^N), gây treo hệ thống khi n = 50. Hãy tối ưu lại hàm này sử dụng kỹ thuật Quy hoạch động (Dynamic Programming - Tabulation hoặc Memoization) để đưa độ phức tạp thời gian về O(N) và độ phức tạp không gian O(1) hoặc O(N). Giữ nguyên kiểu trả về long.
```

Prompt này chứa đầy đủ:

* Vấn đề cần khắc phục.
* Nguyên nhân kỹ thuật.
* Giải pháp mong muốn.
* Ràng buộc đầu ra.

Do đó AI có thể sinh ra lời giải chính xác ngay ở vòng lặp tiếp theo.

---

## Tại sao phương án A chưa tốt

### Prompt A

```text
Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi.
```

### Nhược điểm

Prompt quá mơ hồ:

* Không nêu nguyên nhân gây chậm.
* Không chỉ rõ độ phức tạp hiện tại.
* Không yêu cầu kỹ thuật cụ thể.
* Không đặt mục tiêu hiệu năng mong muốn.

AI có thể:

* Chuyển sang một thuật toán khác nhưng chưa chắc là Dynamic Programming.
* Thực hiện các tối ưu nhỏ không giải quyết được vấn đề gốc.
* Sinh nhiều phương án khác nhau không đúng ý người dùng.

Vì vậy hiệu quả của Iterative Prompting thấp hơn đáng kể.

---

## Tại sao phương án C chưa tốt

### Prompt C

```text
Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn.
```

### Nhược điểm

Prompt này tập trung vào công nghệ triển khai thay vì nguyên nhân thuật toán.

Vấn đề của chương trình là:

```text
Độ phức tạp thuật toán O(2^N)
```

chứ không phải vấn đề chạy tuần tự hay song song.

Ngay cả khi dùng:

```java
parallelStream()
```

thì số lượng lời gọi đệ quy vẫn tăng theo cấp số nhân.

Do đó:

* Không giải quyết được bản chất bài toán.
* Có thể làm tăng overhead quản lý luồng.
* Khiến chương trình phức tạp hơn.
* Hiệu năng vẫn kém hơn rất nhiều so với Dynamic Programming.

---

## Kết luận

**Phương án B** là lựa chọn đúng nhất vì:

* Chỉ rõ lỗi hiệu năng.
* Chỉ rõ độ phức tạp hiện tại và mục tiêu cần đạt.
* Chỉ định kỹ thuật tối ưu phù hợp (Dynamic Programming).
* Đưa ra ràng buộc kỹ thuật rõ ràng.

Đây là ví dụ điển hình của quy trình **Iterative Prompting: Đánh giá → Nhận diện vấn đề → Tinh chỉnh yêu cầu → Tối ưu kết quả**.
