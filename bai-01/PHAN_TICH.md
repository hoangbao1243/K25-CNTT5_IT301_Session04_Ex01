# Phân tích lỗi: điểm thưởng chuỗi ngày điểm danh

## 1. Ba câu hỏi kiểm tra cho streak_points (mã hiện tại)

| Câu hỏi | Trả lời | Đúng / Sai | Dòng lệnh |
|---|---|---|---|
| 1. Cơ sở trả đúng chưa? | `n == 1` trả về `0` là sai (ngày 1 phải được 100 điểm) và bỏ sót đầu vào hợp lệ nhỏ nhất `n = 0` | Sai | Dòng 7–8 |
| 2. Phần ghép đúng chưa? | Cộng `+ n` thay vì `+ 100 * n` theo quy định | Sai | Dòng 9 |
| 3. Có tiến về cơ sở không? | Đúng với `n >= 1`, nhưng sai với `n = 0` vì `n - 1` thành số âm, đi xa khỏi `1` | Sai (khi `n = 0`) | Dòng 7, 9 |

## 2. Chạy tay streak_points(3)

| Lời gọi | Gọi tiếp | Giá trị trả về |
|---|---|---|
| `streak_points(3)` | `streak_points(2) + 3` | `2 + 3 = 5` |
| `streak_points(2)` | `streak_points(1) + 2` | `0 + 2 = 2` |
| `streak_points(1)` | Không (gặp cơ sở `n == 1`) | `0` |

Ra `5` vì cơ sở `streak_points(1)` trả về `0`, còn phần ghép chỉ cộng `2 + 3 = 5` thay vì `100 + 200 + 300`.

## 3. streak_points(0) và cách sửa trường hợp cơ sở

- Khi gọi `streak_points(0)`, điều kiện `n == 1` không thỏa nên hàm gọi tiếp `streak_points(-1)`, rồi `-2`, `-3`, ...
- Vì tham số luôn giảm đi `1` nên không bao giờ quay lại gặp `n == 1`, dẫn tới lỗi `RecursionError`.
- Cách sửa: đổi trường hợp cơ sở thành `if n <= 0: return 0` (hoặc `if n == 0: return 0`).

## 4. Phần ghép đúng

- `+ n` sai vì theo quy định, ngày thứ `n` được `100 * n` điểm chứ không phải `n` điểm.
- Phần ghép đúng: `return streak_points(n - 1) + 100 * n`.

## 5. Ba câu hỏi kiểm tra cho count_digits

1. **Cơ sở trả đúng chưa?** Sai (dòng 14–15). Số nguyên dương có một chữ số (`1` đến `9`, tức `n < 10`) phải trả về **`1`**, không phải `0`.
2. **Phần ghép đúng chưa?** Đúng (`1 + count_digits(n // 10)`).
3. **Có tiến về cơ sở không?** Đúng (mỗi bước chia lấy nguyên cho 10 sẽ giảm số chữ số về nhỏ hơn 10).

## 6. Số lần gọi đệ quy và Big-O

- Với chuỗi `n` ngày (`n >= 0`), `streak_points(n)` gọi từ `n` giảm dần về `0`: thực hiện **n lần gọi đệ quy** (tổng `n + 1` lần gọi hàm).
- Big-O thời gian: **O(n)**.

## 7. Bộ dữ liệu thử

| Hàm | Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| `streak_points` | `0` | `0` | `0` |
| `streak_points` | `1` | `100` | `100` |
| `streak_points` | `7` | `2800` | `2800` |
| `count_digits` | `1` | `1` | `1` |
| `count_digits` | `7` | `1` | `1` |
| `count_digits` | `45000` | `5` | `5` |
