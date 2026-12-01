# Phân tích lỗi: chia lô đơn hàng cho kho

## 1. Kiểu dữ liệu của batch / 2; biểu thức chia đôi làm tròn lên

Trong Python, phép chia dùng toán tử `/` luôn trả về số thực (`float`), kể cả khi kết quả chia hết. Vì vậy `batch / 2` tạo ra các giá trị như `312.5`, không phù hợp vì số đơn hàng phải là số nguyên.

Để chia đôi và làm tròn lên mà chỉ dùng số nguyên, dùng:

```python
batch = (batch + 1) // 2
```

Ví dụ 625 đơn:

- Nửa dưới: `625 // 2 = 312`.
- Nửa lớn hơn: `(625 + 1) // 2 = 313`.
- Hai lô có 312 và 313 đơn, tổng vẫn là 625; lô lớn nhất có 313 đơn.

## 2. Chạy tay 1.000 đơn, sức chứa 500

Với điều kiện cũ `batch >= capacity`:

| Lượt | batch trước | Điều kiện batch >= capacity | batch sau |
|---|---:|---|---:|
| 1 | 1.000 | 1.000 >= 500 (đúng) | 500 |
| 2 | 500 | 500 >= 500 (đúng) | 250 |

Lượt thứ hai bị chia thừa vì lô có đúng 500 đơn đã vừa sức chứa, không cần chia nữa. Sửa điều kiện thành:

```python
while batch > capacity:
```

Khi đó, 1.000 được chia thành lô lớn nhất 500 sau đúng một lần chia; điều kiện `500 > 500` sai nên vòng lặp dừng.

## 3. Vì sao capacity = 0 làm vòng lặp không dừng

Với phép chia thực `/`, các giá trị dương tiến dần về 0 nhưng không chạm đúng 0 trong số hữu hạn lần chia. Với phép chia nguyên `//`, giá trị cuối cùng sẽ thành 0, nhưng điều kiện `batch >= 0` vẫn đúng và `0 // 2` vẫn bằng 0.

Ví dụ với `batch = 100` và phép chia nguyên:

| Lượt | batch |
|---|---:|
| Ban đầu | 100 |
| 1 | 50 |
| 2 | 25 |
| 3 | 12 |
| 4 | 6 |
| 5 | 3 |
| 6 | 1 |
| 7 | 0 |
| 8 trở đi | 0 |

Cần kiểm tra sức chứa trước vòng lặp:

```python
if capacity <= 0:
    return None
```

Như vậy cấu hình bằng 0 hoặc âm được xử lý ngay, không chạy vào vòng lặp.

## 4. Số lần chia đôi theo n

Với sức chứa cố định là 500 và điều kiện dừng `batch <= 500`:

| n | Số lần chia |
|---:|---:|
| 1.000 | 1 |
| 10.000 | 5 |
| 100.000 | 8 |
| 1.000.000 | 11 |

Khi n tăng 10 lần, số lần chia tăng lần lượt 4, 3 và 3 lần. Số lần chia không tăng theo cùng tỷ lệ với số đơn hàng.

## 5. Vì sao là O(log n)

Mỗi vòng lặp làm kích thước lô giảm gần một nửa. Sau k lần chia, kích thước lô xấp xỉ n / 2^k. Muốn giảm từ n xuống không quá capacity thì số lần chia tỷ lệ với log₂(n / capacity).

Khi xem capacity là hằng số, thời gian chạy theo n là **O(log n)**, không phải O(n). Tài liệu không cần ghi cơ số của log vì các cơ số log khác nhau chỉ hơn kém nhau một hằng số nhân; Big-O bỏ qua hằng số đó.

## 6. Ước lượng với 8.000.000 đơn

Không cần chạy chương trình vẫn ước lượng được:

- Sau 13 lần chia, lô lớn nhất còn khoảng 8.000.000 / 2¹³ = 976,56, vẫn lớn hơn 500.
- Sau 14 lần chia, lô lớn nhất còn khoảng 8.000.000 / 2¹⁴ = 488,28; khi làm tròn lên bằng số nguyên thì là 489, đã không quá 500.

Vì vậy dự đoán kết quả là **(14, 489)**. Chạy `split_batches(8000000, 500)` để kiểm chứng sẽ nhận được đúng kết quả này.
