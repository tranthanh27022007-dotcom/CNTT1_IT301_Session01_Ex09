# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `parse_hour(text)` | `text`: chuỗi `str` dạng `HH:MM` | Số nguyên giờ từ 0 đến 23; ví dụ `"20:15"` trả về `20` | Xóa khoảng trắng đầu/cuối nên `" 09:05 "` trả về `9`. Sai độ dài, dấu phân cách, chữ số hoặc giờ/phút ngoài giới hạn trả về `None` (ví dụ `"24:10"`, `"07:60"`, `"9:05"`, `"ab:cd"`, `""`). |
| `count_by_hour(times)` | `times`: danh sách/iterable các chuỗi thời điểm `str` | Tuple `(counts, invalid_count)`, trong đó `counts` là list 24 số nguyên, `counts[h]` là số đơn trong giờ `h`, và `invalid_count` là số dòng lỗi. Kịch bản mẫu cho các ô khác 0: giờ 9 = 1, 13 = 2, 20 = 3, 21 = 2; lỗi = 3. | Dòng lỗi không làm dừng chương trình; bỏ qua dòng đó khi đếm và tăng `invalid_count`. Danh sách rỗng trả về 24 số 0 và lỗi 0. |
| `peak_hour_message(times)` | `times`: danh sách/iterable các chuỗi thời điểm `str` | Chuỗi thông báo giờ có số đơn cao nhất, số đơn và số dòng lỗi; ví dụ mẫu trả về `Giờ cao điểm: 20:00 - 20:59 (3 đơn). Bỏ qua 3 dòng lỗi.` | Khi bằng nhau chọn giờ sớm hơn; giờ 0 và giờ 8 được định dạng đủ hai chữ số. Nếu rỗng hoặc toàn dòng lỗi, trả về `Chưa có đơn hàng hợp lệ. Bỏ qua X dòng lỗi.` |

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

Mỗi đơn hợp lệ thuộc chính xác một trong 24 giờ, từ 0 đến 23. Tăng bộ đếm của giờ tương ứng là đủ để tính số đơn mỗi giờ và xác định giờ lớn nhất; không cần giữ lại thời điểm của từng đơn. Số ô luôn cố định là 24, dù đầu vào có hàng trăm nghìn dòng.

Sau khi xử lý `times` trong kịch bản chạy thử:

| Giờ | Số đơn |
|---:|---:|
| 9 | 1 |
| 13 | 2 |
| 20 | 3 |
| 21 | 2 |

Các giờ còn lại có số đếm 0; có 3 dòng không hợp lệ.

## 3. Các bước kiểm tra trong `parse_hour`

1. Dùng `strip()` để bỏ khoảng trắng ở hai đầu.
2. Kiểm tra chuỗi sau khi bỏ khoảng trắng có đúng 5 ký tự.
3. Kiểm tra ký tự ở vị trí 2 là dấu `:`.
4. Kiểm tra hai ký tự giờ và hai ký tự phút đều là chữ số.
5. Chuyển phần giờ và phút sang số nguyên.
6. Kiểm tra giờ không vượt quá 23 và phút không vượt quá 59; nếu hợp lệ trả về giờ, nếu không trả về `None`.

Phải kiểm tra độ dài và dấu `:` trước khi gọi `int()` để bảo đảm hai đoạn cần chuyển đổi đúng vị trí, đúng định dạng. Nếu chuyển đổi trước, chuỗi rỗng, chữ cái hoặc đoạn sai định dạng có thể gây `ValueError` và làm dừng chương trình thay vì được tính là dòng lỗi.

## 4. Mã giả của `peak_hour_message`

```text
counts, invalid_count = count_by_hour(times)
peak_count = giá trị lớn nhất trong counts
if peak_count == 0:
    trả thông báo chưa có đơn hợp lệ và số dòng lỗi

peak_hour = 0
for hour từ 1 đến 23 theo thứ tự tăng:
    nếu counts[hour] > counts[peak_hour]:
        peak_hour = hour
định dạng peak_hour thành hai chữ số
trả thông báo giờ cao điểm, peak_count và invalid_count
```

Giờ được duyệt theo thứ tự tăng dần và chỉ cập nhật khi bộ đếm mới **lớn hơn** (không phải lớn hơn hoặc bằng). Vì vậy, khi hai giờ hòa số đơn, giờ sớm hơn được giữ lại.

## 5. Độ phức tạp

Gọi `n` là số dòng. Giả sử mỗi chuỗi thời điểm có độ dài bị chặn như dữ liệu `HH:MM` (có thể kèm khoảng trắng).

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---:|---:|
| `parse_hour` | O(1) | O(1) |
| `count_by_hour` | O(n) | O(1) |
| `peak_hour_message` | O(n) | O(1) |

`count_by_hour` duyệt đầu vào đúng một lần và chỉ giữ 24 bộ đếm cùng vài biến. `peak_hour_message` gọi hàm đếm rồi quét tối đa 24 ô. Vì 24 là hằng số, bộ nhớ không tăng theo `n`.

Nếu lưu tất cả giờ hợp lệ vào list rồi sắp xếp, cần O(n) bộ nhớ phụ và O(n log n) thời gian. Cách 24 ô đếm dùng O(1) bộ nhớ phụ và O(n) thời gian để đếm; việc quét 24 ô thêm O(1).

## 6. Thêm khung giờ vắng nhất

Tái sử dụng `counts`; bỏ qua các ô bằng 0, rồi quét 24 ô để tìm số đếm nhỏ nhất trong các giờ có ít nhất một đơn. Có thể dùng một biến lưu giờ ít đơn nhất và chỉ cập nhật khi gặp số đếm **nhỏ hơn** để giờ sớm hơn được chọn nếu hòa. Không cần lưu từng đơn hay thêm cấu trúc phụ phụ thuộc `n`; thời gian vẫn O(n) và bộ nhớ phụ vẫn O(1).
