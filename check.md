# Tóm tắt phân tích: Giảm giá hàng loạt

## 1. Input/Output

Input: `price`, `percent` là `int`; `prices` là `list[int]`.

| Hàm | Trường hợp thường | Gian hàng trống |
|---|---|---|
| `discounted_price(price, percent)` | trả về giá mới (`int`) | không áp dụng |
| `apply_discount_in_place(prices, percent)` | sửa `prices`, trả về `None` | `None`, list vẫn là `[]` |
| `discounted_copy(prices, percent)` | trả về list mới, giữ nguyên `prices` | `[]` |
| `total_after_discount(prices, percent)` | trả về tổng (`int`), giữ nguyên `prices` | `0` |

- **Bẫy 1:** `percent` ngoài 1–90 thì báo `ValueError("Phần trăm giảm phải từ 1 đến 90.")`, không giá nào bị sửa. Với list trống, hàm không báo lỗi.
- **Bẫy 2:** làm tròn xuống: 99.000đ giảm 15% còn 84.000đ.
- **Bẫy 3:** giá sau giảm thấp nhất là 1.000đ.
- **Bẫy 4:** `discounted_copy` tạo list mới, không dùng `result = prices`.
- **Bẫy 5:** không viết `prices = apply_discount_in_place(...)`, vì `prices` sẽ thành `None`.

## 2. Công thức làm tròn

`max(price * (100 - percent) // 100000 * 1000, 1000)`

| Giá (giảm 15%) | Phép tính | Kết quả |
|---|---|---|
| 259000 | 22015000 // 100000 = 220 | 220000 |
| 99000 | 8415000 // 100000 = 84 | 84000 |
| 1500 | 127500 // 100000 = 1 | 1000 |

## 3. Các list trong bộ nhớ

`apply_discount_in_place`: **1 list**, giá bị sửa tại chỗ.

```
prices (bên gọi) ───┐
                    ├──> [giá mới]
prices (trong hàm) ─┘
```

`result = discounted_copy(prices, percent)`: **2 list**.

```
prices ──> [giá cũ]
result ──> [giá mới]
```

`total = total_after_discount(prices, percent)`: **1 list**.

```
prices (bên gọi) ───┐
                    ├──> [giá cũ]
prices (trong hàm) ─┘
total ──> một số nguyên
```

Tên `prices` trong hàm mất khi hàm kết thúc.

## 4. Kiểm tra `percent`

- Với 200.000 sản phẩm, `discounted_copy` kiểm tra **200.000 lần**. Mỗi lần O(1), nên cả hàm vẫn O(n).
- `percent` sai thì **không có list bị giảm một nửa**: lần gọi đầu tiên đã báo lỗi, trước khi ghi giá nào.

## 5. Độ phức tạp (n là số sản phẩm)

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `discounted_price` | O(1) | O(1) |
| `apply_discount_in_place` | O(n) | O(1) |
| `discounted_copy` | O(n) | O(n) |
| `total_after_discount` | O(n) | O(1) |

- Chỉ `discounted_copy` tạo thêm list 200.000 phần tử.
- "Áp dụng" không dùng `prices[:] = discounted_copy(...)` vì cách này tạo list tạm, tốn bộ nhớ phụ O(n). Còn `prices = discounted_copy(...)` trong hàm không sửa list của gian hàng.