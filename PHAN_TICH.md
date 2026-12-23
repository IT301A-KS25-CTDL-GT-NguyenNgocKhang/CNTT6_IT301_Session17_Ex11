# Phân tích và thiết kế: phân trang kết quả tìm chuyến

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `page_count` | `total` và `size` là số nguyên | Số trang kiểu `int`; ví dụ 7 chuyến, trang 3 chuyến trả 3 | `total = 0` trả 0 trang; không dùng phép chia số thực |
| `get_page` | `trips`: list tuple `(mã, giờ, giá, ghế)`; `criterion`: chuỗi; `page`, `size`: số nguyên | List các dòng của trang, đánh số theo toàn bảng | Sai `size`: `Kích thước trang phải từ 1 đến 50`; sai tiêu chí: `Tiêu chí không hợp lệ: <tiêu chí>`; list rỗng: `Không có chuyến`; trang ngoài phạm vi: `Trang <page> không tồn tại (có <n> trang)` |

Với dữ liệu hợp lệ, `get_page` chuẩn hóa tiêu chí bằng cách bỏ khoảng trắng hai đầu và chuyển thành chữ thường. Các tiêu chí được chấp nhận là `giá tăng`, `giờ sớm`, `nhiều ghế trống`. Giá trị trả về luôn là list chuỗi; nếu lỗi, list chỉ có đúng một dòng thông báo.

## 2. Công thức số trang và vị trí

Gọi `n` là tổng số chuyến, `s` là kích thước trang. Khi `s > 0`:

```python
so_trang = (n + s - 1) // s
```

Công thức dùng chia lấy phần nguyên, không dùng số thực. Nếu `n = 0` thì số trang bằng 0.

| Số chuyến `n` | Kích thước `s = 3` | Số trang |
|---:|---:|---:|
| 0 | 3 | 0 |
| 1 | 3 | 1 |
| 3 | 3 | 1 |
| 4 | 3 | 2 |
| 7 | 3 | 3 |

Với trang `page` đếm từ 1:

```python
start = (page - 1) * size
end = min(start + size, total)
```

Lấy các phần tử ở chỉ số từ `start` đến trước `end`. Số thứ tự in ra là `index + 1`, vì vậy số thứ tự tính trên toàn bảng chứ không bắt đầu lại từ 1 ở mỗi trang.

Ví dụ `n = 7`, `size = 3`:

| Trang | `start` | `end` | Số thứ tự hiển thị |
|---:|---:|---:|---|
| 1 | 0 | 3 | 1, 2, 3 |
| 2 | 3 | 6 | 4, 5, 6 |
| 3 | 6 | 7 | 7 |

## 3. Giải thuật get_page và lưu đồ

Các bước thực hiện theo đúng thứ tự kiểm tra:

- B1: Kiểm tra `size` là số nguyên từ 1 đến 50. Sai thì trả thông báo kích thước trang.
- B2: Chuẩn hóa `criterion`; kiểm tra tiêu chí có trong `KEYS`. Sai thì trả thông báo tiêu chí.
- B3: Kiểm tra `trips` có rỗng không. Rỗng thì trả `Không có chuyến`.
- B4: Tính số trang bằng `page_count`; kiểm tra `page` từ 1 đến số trang. Sai thì trả thông báo trang không tồn tại.
- B5: Dùng `sorted(trips, key=KEYS[criterion])` tạo list mới đã xếp ổn định; không sửa `trips`.
- B6: Tính `start`, `end`, lấy đúng phần của trang và định dạng từng dòng với số thứ tự toàn bảng.

Lưu đồ:

```text
Bắt đầu
   |
Kiểm tra size 1..50? -- không --> Trả lỗi kích thước
   |
  có
   |
Chuẩn hóa và kiểm tra criterion? -- không --> Trả lỗi tiêu chí
   |
  có
   |
trips rỗng? -- có --> Trả Không có chuyến
   |
 không
   |
Tính số trang, kiểm tra page? -- không --> Trả lỗi trang
   |
  có
   |
 sorted ổn định bằng KEYS
   |
Tính start/end, định dạng dòng
   |
Trả list dòng của trang
```

## 4. Vì sao cần cách xếp ổn định

Sắp xếp ổn định giữ nguyên thứ tự ban đầu của các phần tử có cùng khóa. Trong bài này, mỗi tiêu chí chỉ dùng đúng khóa được quy định trong `KEYS`; không thêm mã chuyến làm khóa phụ. Vì vậy, các chuyến bằng giá (hoặc bằng giờ, bằng số ghế theo tiêu chí tương ứng) vẫn giữ thứ tự mở bán.

Ví dụ có ba chuyến cùng giá 250 và kích thước trang là 2:

```text
Thứ tự nhận được: A, B, C
Sắp xếp ổn định:  A, B | C
```

Nếu thuật toán không ổn định có thể đổi thứ tự các phần tử bằng khóa giữa các lần lấy trang, ví dụ lần lấy trang 1 cho thứ tự `A, B, C`, nhưng lần lấy trang 2 lại cho thứ tự `B, C, A`. Trang 1 chứa `A, B`, trang 2 (vị trí thứ 3) lại chứa `A`; chuyến A bị lặp và C bị bỏ sót. Dùng `sorted` ổn định trên cùng dữ liệu giúp các nhóm bằng khóa giữ nguyên thứ tự, nên ranh giới trang không bị xáo trộn.

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `page_count(0, 3)` | `0` | `0` |
| `get_page(TRIPS, "giá tăng", 3, 3)` | `['7. FT102 07:00 310 nghìn, 20 ghế']` | `['7. FT102 07:00 310 nghìn, 20 ghế']` |
| Ba chuyến cùng giá theo thứ tự A, B, C; lấy trang 2, size 2 | `['3. C ...']`, giữ C ở cuối theo thứ tự đầu vào | `['3. C 08:00 250 nghìn, 4 ghế']` |
| `get_page([], "rẻ nhất", 1, 5)` | `['Tiêu chí không hợp lệ: rẻ nhất']` vì kiểm tra tiêu chí trước list rỗng | `['Tiêu chí không hợp lệ: rẻ nhất']` |
| `get_page([], "giờ sớm", 1, 0)` | `['Kích thước trang phải từ 1 đến 50']` vì kiểm tra size đầu tiên | `['Kích thước trang phải từ 1 đến 50']` |
| `get_page(TRIPS, "giá tăng", 4, 3)` | `['Trang 4 không tồn tại (có 3 trang)']` | `['Trang 4 không tồn tại (có 3 trang)']` |
| Tiêu chí `" NHIỀU GHẾ TRỐNG "`, trang 1, size 4 | Mã `FT102, FT101, FT108, FT110` | Mã `FT102, FT101, FT108, FT110` |
| Lấy tất cả trang của 41 chuyến, sau đó so `trips` với bản sao | Mỗi mã xuất hiện đúng một lần; `trips` không đổi | Đúng; list gốc không đổi |

Các kết quả chạy thật được lấy bằng chính `get_page` và `page_count` của bài làm. Bộ kiểm thử gốc còn chạy 100 trang, mỗi trang 50 chuyến trên dữ liệu 10.000 chuyến để kiểm tra hiệu năng.

## 6. Độ phức tạp

Gọi `n` là số chuyến và `s` là kích thước trang.

| Hàm | Big-O thời gian | Bộ nhớ phụ | Lý do |
|---|---|---|---|
| `page_count` | `O(1)` | `O(1)` | Chỉ thực hiện một số phép cộng, trừ và chia lấy phần nguyên. |
| `get_page` | `O(n log n + s)` | `O(n + s)` | `sorted` sắp xếp toàn bộ n chuyến; sau đó duyệt và tạo tối đa s dòng cho trang. List đã xếp và list kết quả cần bộ nhớ phụ. |

Một lần gọi `get_page` phải xếp lại toàn bộ dữ liệu nên có thời gian `O(n log n)` (ngoài phần định dạng `O(s)`). Khi khách đọc liên tiếp `p` trang và mỗi lần đều gọi lại hàm, tổng thời gian là `O(p * (n log n + s))`, tương đương `O(p * n log n)` khi `s` không lớn hơn n.

Có thể giảm chi phí bằng cách xếp một lần rồi lưu/cached list đã xếp theo tiêu chí; các lần chuyển trang tiếp theo chỉ cắt lát theo `start` và `end`. Khi dữ liệu chuyến hoặc tiêu chí thay đổi cần làm mới cache để tránh dùng kết quả cũ.
