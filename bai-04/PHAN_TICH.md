# Phân tích lỗi: số tháng tiết kiệm "Heo đất"

## 1. Chạy tay ví dụ 5 tháng

Với lời gọi `months_to_goal(1000000, 5000000, 800000)`, quá trình đệ quy như sau:

| Tầng | balance | Gọi tiếp | Giá trị trả về |
|---|---:|---:|---|
| 1 | 1.000.000 | 1.800.000 | None |
| 2 | 1.800.000 | 2.600.000 | None |
| 3 | 2.600.000 | 3.400.000 | None |
| 4 | 3.400.000 | 4.200.000 | None |
| 5 | 4.200.000 | 5.000.000 | None |
| 6 | 5.000.000 | Không gọi tiếp | 0 |

**Tầng trả về None và lý do; vì sao lỗi là TypeError:**

Tầng 6 là tầng cơ sở, trả về 0 vì số dư đã bằng mục tiêu.

Tầng 5 gọi hàm đệ quy nhưng không có từ khóa `return`, vì vậy Python mặc định trả về `None`. Các tầng phía trên cũng lần lượt trả về `None`.

Khi chương trình thực hiện phép tính `None + 1`, Python phát sinh lỗi `TypeError` vì không thể cộng giá trị `None` với số nguyên.

## 2. Điều kiện balance == goal và cơ sở đúng

Với số dư 0đ, mục tiêu 1.000.000đ và góp 300.000đ mỗi tháng, số dư lần lượt là:

0đ → 300.000đ → 600.000đ → 900.000đ → 1.200.000đ.

Điều kiện `balance == goal` không bao giờ đúng vì số dư có thể vượt mục tiêu mà không bằng chính xác mục tiêu.

Khi đó, hàm tiếp tục gọi đệ quy và cuối cùng gây lỗi `RecursionError`.

Cần sửa điều kiện cơ sở thành `balance >= goal` để khi số dư bằng hoặc vượt mục tiêu, hàm trả về 0 tháng.

## 3. Góp 0đ: kiểm tra cần thêm

Khi góp 0đ, số dư không thay đổi sau mỗi lần gọi đệ quy. Khi góp số âm, số dư còn giảm xuống.

Vì vậy, lời gọi đệ quy không tiến gần đến điều kiện cơ sở và có thể chạy liên tục cho đến khi gây `RecursionError`.

Cần kiểm tra `monthly <= 0` và trả về `None`.

Điều kiện này nên đặt sau điều kiện `balance >= goal` và trước khi thực hiện tính toán hoặc gọi đệ quy.

## 4. Số tầng với mục tiêu 100 triệu; vì sao vẫn RecursionError

Với mục tiêu 100.000.000đ và góp 50.000đ mỗi tháng:

100.000.000 / 50.000 = 2.000 tháng.

Nếu sử dụng đệ quy, cần khoảng 2.001 tầng gọi hàm, bao gồm 2.000 lần góp và một tầng cơ sở.

Python mặc định giới hạn độ sâu đệ quy khoảng 1.000 tầng nên chương trình vẫn có thể phát sinh lỗi `RecursionError`, dù đã sửa điều kiện dừng, kiểm tra mức góp và bổ sung `return`.

## 5. Cách vòng lặp; so sánh bộ nhớ phụ

Có thể sử dụng vòng lặp `while balance < goal` để liên tục cộng số tiền góp vào số dư và tăng biến đếm tháng. Khi số dư đạt hoặc vượt mục tiêu, vòng lặp kết thúc và trả về số tháng.

| Cách | Bộ nhớ phụ |
|---|---|
| Đệ quy | O(n), do phải lưu các khung lời gọi trên call stack |
| Vòng lặp | O(1), chỉ sử dụng một số biến để lưu số dư và số tháng |

Trong đó, n là số tháng cần thiết để đạt mục tiêu.

Vòng lặp tiết kiệm bộ nhớ hơn và có thể xử lý mục tiêu hàng chục nghìn tháng mà không gặp lỗi giới hạn đệ quy.

## 6. Vì sao không dùng sys.setrecursionlimit(100000)

Không nên tăng giới hạn đệ quy lên 100.000 vì việc này không giải quyết nguyên nhân của vấn đề.

Đệ quy quá sâu vẫn tiêu tốn nhiều bộ nhớ stack, có thể gây cạn tài nguyên và làm chương trình bị dừng đột ngột.

Thay vì tăng giới hạn đệ quy, nên sử dụng vòng lặp `while` vì cách này đơn giản, tiết kiệm bộ nhớ O(1) và phù hợp với bài toán cần tính hàng chục nghìn tháng.