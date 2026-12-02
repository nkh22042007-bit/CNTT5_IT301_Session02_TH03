# PHÂN TÍCH VÀ THIẾT KẾ — VIETJET CHECK-IN CLI

**Bài:** IT301 — Session 02 — TH03  
**Chuyến bay:** VJ123 — Vietjet Air

## 1. Dữ liệu và quy tắc nghiệp vụ

Danh sách `passengers` chứa các list con theo cấu trúc `[mã đặt chỗ, họ tên, hành lý ký gửi (kg)]`. Danh sách được giữ tăng dần theo mã đặt chỗ, không có mã trùng. Mã gồm hai chữ cái A–Z và ba chữ số 0–9; bỏ khoảng trắng hai đầu và đổi chữ thường thành chữ hoa. Hành lý là số nguyên từ 0 đến 40 kg, kể cả hai đầu. Hành lý vượt giới hạn khi lớn hơn 20 kg (20 kg không tính là vượt).

| Mã đặt chỗ | Họ tên | Hành lý (kg) |
|---|---|---:|
| AB123 | Nguyễn Minh An | 15 |
| BK207 | Trần Thu Bình | 23 |
| CK310 | Lê Hoàng Cường | 7 |
| DN452 | Phạm Ngọc Dung | 20 |
| HV518 | Võ Thanh Hà | 32 |
| QT609 | Đỗ Quang Tùng | 0 |

`make_passengers()` tạo list mới và sao chép từng list con, nên thay đổi danh sách trong một lần chạy không làm thay đổi dữ liệu mẫu. Dữ liệu chỉ lưu trong bộ nhớ trong phiên chạy, không lưu ra tệp.

## 2. Input/Output và xử lý ngoại lệ

### 2.1. Chức năng 1 — Xem danh sách

| Input | Output / xử lý |
|---|---|
| Menu phụ `1` | In toàn bộ, mỗi dòng theo mẫu `1. AB123 \| Nguyễn Minh An \| 15 kg`; cuối cùng in `Tổng: 6 hành khách` (số lượng thực tế). |
| Menu phụ `2`, k = 3 | In AB123, BK207, CK310 theo thứ tự. |
| Menu phụ `3`, k = 2 | In HV518, QT609 theo thứ tự; đánh số dòng hiển thị từ 1. |
| k lớn hơn n | In tất cả n người; không báo lỗi. |
| k = 0, -1, 2.5, chữ hoặc rỗng | `Lỗi: Số hành khách phải là số nguyên dương` |
| Menu phụ sai | `Lựa chọn không hợp lệ.` |
| Danh sách rỗng | Không có dòng hành khách; nếu xem toàn bộ thì in `Tổng: 0 hành khách`. |

`parse_count()` chuyển chuỗi thành số nguyên dương. `first_k()` và `last_k()` dùng phép cắt list, không sửa danh sách gốc; với k hợp lệ, số phần tử trả về là min(k, n). Sau khi xem hoặc báo lỗi, quay về menu chính.

### 2.2. Chức năng 2 — Check-in hành khách

Input: mã đặt chỗ, họ tên và hành lý ký gửi nhập dưới dạng chuỗi. Hàm `check_in()` trả về vị trí mới đếm từ 1, hoặc phát sinh `ValueError` với nội dung lỗi; CLI hiển thị tiền tố `Lỗi: `.

Các ví dụ sau xét độc lập trên 6 hành khách ban đầu:

| Input | Output / xử lý |
|---|---|
| `cm211`, `Bùi Ngọc Lan`, `18` | `Đã check-in CM211 ở vị trí 4/7.` |
| `AA001`, tên hợp lệ, `0` | `Đã check-in AA001 ở vị trí 1/7.` |
| `ZZ999`, tên hợp lệ, `40` | `Đã check-in ZZ999 ở vị trí 7/7.` |
| `A1234`, `AB12`, mã rỗng hoặc sai định dạng | `Lỗi: Mã đặt chỗ phải gồm 2 chữ cái và 3 chữ số` |
| `ab123`, tên hợp lệ, `10` | `Lỗi: Mã đặt chỗ AB123 đã check-in` |
| Mã mới, tên rỗng hoặc chỉ có khoảng trắng | `Lỗi: Họ tên không được để trống` |
| Mã mới, tên hợp lệ, kg = -1, 41, 7.5, chữ hoặc rỗng | `Lỗi: Hành lý phải là số nguyên từ 0 đến 40 kg` |

Nếu danh sách rỗng, hành khách hợp lệ đầu tiên vào vị trí 1/1. Khi dữ liệu sai, không thêm, xóa hoặc sửa phần tử nào. CLI đọc đủ cả ba trường trước khi gọi hàm nghiệp vụ. Thứ tự kiểm tra lỗi: định dạng mã, mã trùng, tên, hành lý.

### 2.3. Chức năng 3 — Tra cứu mã đặt chỗ

| Input | Output / xử lý |
|---|---|
| Cách `1`, `DN452` | `Tìm tuần tự: DN452 \| Phạm Ngọc Dung \| 20 kg (so sánh 4 mã).` |
| Cách `2`, `dn452` | `Tìm có dừng sớm: DN452 \| Phạm Ngọc Dung \| 20 kg (so sánh 4 mã).` |
| Cách `1`, `CA000` | `Tìm tuần tự: không có CA000 (so sánh 6 mã).` |
| Cách `2`, `CA000` | `Tìm có dừng sớm: không có CA000 (so sánh 3 mã).` |
| Mã sai định dạng | `Lỗi: Mã đặt chỗ phải gồm 2 chữ cái và 3 chữ số` |
| Menu phụ sai | `Lựa chọn không hợp lệ.` |
| Danh sách rỗng, mã hợp lệ | Không tìm thấy, số lần so sánh bằng 0. |

Hai hàm `find_linear()` và `find_early_stop()` nhận danh sách và mã đã chuẩn hóa, trả về tuple `(hành khách hoặc None, số mã đã xét)`. Không sửa danh sách. Một hành khách được xét tính một bước, không đếm riêng từng toán tử `==` hoặc `>`.

### 2.4. Chức năng 4 — Thống kê hành lý

Input: danh sách hiện tại; không cần nhập thêm. `baggage_stats()` trả về `(tổng kg, số hành khách vượt 20 kg)`.

- Dữ liệu mẫu: 15 + 23 + 7 + 20 + 32 + 0 = 97 kg; BK207 và HV518 vượt giới hạn. In `Tổng hành lý: 97 kg. Vượt 20 kg: 2 hành khách.`
- Sau khi thêm CM211 với 18 kg: in `Tổng hành lý: 115 kg. Vượt 20 kg: 2 hành khách.`
- Danh sách rỗng: in `Tổng hành lý: 0 kg. Vượt 20 kg: 0 hành khách.`
- Hành lý sai đã bị loại ở bước check-in, do đó không cần kiểm tra lại tại chức năng này.

### 2.5. Chức năng 5 — Thoát và lỗi menu chính

Input `5`: in `Đóng quầy check-in. Chúc chuyến bay tốt đẹp!` và kết thúc vòng lặp. Input khác `1`–`5` (ví dụ `9`, `abc`, rỗng): in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hiển thị lại menu chính. Các lỗi dữ liệu không kết thúc chương trình.

## 3. Thiết kế và luồng chương trình

Tách hai tầng: `check_in.py` xử lý nghiệp vụ thuần túy, không gọi `input()` hoặc `print()`; `main.py` đọc dữ liệu, gọi hàm nghiệp vụ, in kết quả và bắt `ValueError`. `kiem_tra.py` dùng để kiểm thử tự động.

### 3.1. Luồng menu chính (mã giả)

```text
passengers = make_passengers()
Lặp:
    In menu chính
    Đọc lựa chọn
    Thử:
        1: đọc menu xem, nếu cần thì đọc k; in danh sách tương ứng
        2: đọc mã, tên, kg; gọi check_in; in vị trí mới
        3: đọc cách tìm; chuẩn hóa mã; gọi hàm tìm; in kết quả và số bước
        4: gọi baggage_stats; in thống kê
        5: in lời chào; thoát vòng lặp
        Khác: in lỗi menu chính
    Nếu gặp ValueError:
        In "Lỗi: " + nội dung ngoại lệ
    Quay lại menu chính
```

### 3.2. Tìm kiếm tuần tự

```text
số_bước = 0
Với từng hành khách từ đầu đến cuối:
    số_bước += 1
    Nếu mã hành khách bằng mã cần tìm:
        trả về hành khách, số_bước
Trả về None, số_bước
```

### 3.3. Tìm kiếm có dừng sớm

```text
số_bước = 0
Với từng hành khách từ đầu đến cuối:
    số_bước += 1
    Nếu mã hành khách bằng mã cần tìm:
        trả về hành khách, số_bước
    Nếu mã hành khách lớn hơn mã cần tìm:
        dừng vòng lặp
Trả về None, số_bước
```

Tính đúng đắn: do danh sách tăng dần, nếu mã tại vị trí i lớn hơn mã đích thì mọi mã ở phía sau đều lớn hơn mã đích. Các mã trước i đã được xét và không khớp. Vì vậy không thể có kết quả ở phần còn lại.

### 3.4. Check-in giữ thứ tự

```text
Chuẩn hóa mã (lỗi nếu không hợp lệ)
vị_trí_chèn = n
Với mỗi hành khách theo thứ tự từ đầu:
    Nếu mã trùng: báo lỗi
    Nếu mã hiện tại lớn hơn mã mới:
        lưu chỉ số hiện tại làm vị_trí_chèn; dừng
Bỏ khoảng trắng hai đầu họ tên; nếu rỗng thì báo lỗi
Chuyển kg thành số nguyên; nếu ngoài [0, 40] hoặc sai kiểu nhập thì báo lỗi
Chèn [mã, tên, kg] tại vị_trí_chèn
Trả về vị_trí_chèn + 1
```

Trước vị trí chèn, mọi mã đều nhỏ hơn mã mới; từ vị trí chèn trở đi, mọi mã đều lớn hơn mã mới. Nếu mã trùng sẽ báo lỗi trước khi chèn. Do chỉ sửa danh sách sau khi kiểm tra tất cả trường, dữ liệu sai không làm thay đổi danh sách.

### 3.5. Thống kê hành lý

```text
Tổng = 0; số_vượt = 0
Với từng hành khách:
    Tổng += kg của hành khách
    Nếu kg > 20:
        số_vượt += 1
Trả về Tổng, số_vượt
```

## 4. Bảng số lần so sánh trên 6 hành khách mẫu

| Mã cần tìm | Kết quả | Tuần tự | Dừng sớm | Số bước tiết kiệm | Tỷ lệ giảm |
|---|---|---:|---:|---:|---:|
| DN452 | Có, vị trí 4 | 4 | 4 | 0 | 0% |
| CA000 | Không có | 6 | 3 | 3 | 50% |
| AA000 | Không có | 6 | 1 | 5 | 83,33% |
| ZZ999 | Không có | 6 | 6 | 0 | 0% |
| Tổng | 4 lượt thử | 22 | 14 | 8 | 36,36% |

- DN452: cả hai đều xét AB123, BK207, CK310, DN452 rồi trả về kết quả.
- CA000: tìm dừng sớm xét AB123, BK207, CK310; CK310 lớn hơn CA000 nên dừng. Tuần tự vẫn xét hết 6 mã.
- AA000: AB123 đã lớn hơn AA000, dừng ngay ở bước 1.
- ZZ999: tất cả mã đều nhỏ hơn mã cần tìm, nên cả hai cách phải xét hết danh sách.

Dừng sớm có lợi về số phần tử xét nếu mã không tồn tại và có thể phát hiện một mã lớn hơn nó trước phần tử cuối. Nếu mã tồn tại, hai cách xét cùng số phần tử; nếu mã lớn hơn mọi mã hoặc điểm dừng ở phần tử cuối, không tiết kiệm bước. Dừng sớm đòi hỏi danh sách đã sắp xếp. Số bước giảm không đồng nghĩa chính xác với tỷ lệ giảm thời gian chạy, vì có thêm phép kiểm tra thứ tự ở mỗi vòng lặp.

## 5. Độ phức tạp thuật toán

Gọi n là số hành khách hiện tại; mã đặt chỗ có độ dài cố định 5 ký tự. Phân tích theo mô hình chi phí thông thường đối với thao tác list Python.

| Thao tác | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Xem toàn bộ | O(n) | O(1) ngoài dữ liệu in |
| Cắt k người đầu/cuối | O(min(k, n)) | O(min(k, n)) cho list kết quả |
| Tìm tuần tự | Tốt nhất O(1), xấu nhất O(n) | O(1) |
| Tìm có dừng sớm | Tốt nhất O(1), xấu nhất O(n) | O(1) |
| Check-in | O(n) xấu nhất | O(1) biến phụ, không tạo list hành khách trung gian |
| Thống kê hành lý | O(n) | O(1) |

### 5.1. Chi phí tìm vị trí và chèn

Gọi i là vị trí chèn theo chỉ số từ 0, 0 ≤ i ≤ n, giả sử mã mới hợp lệ và chưa tồn tại:

- Tìm vị trí bằng duyệt từ đầu: i + 1 lần xét nếu i < n, hoặc n lần nếu i = n (tối đa n).
- Chèn bằng `list.insert(i, ...)`: dịch n - i tham chiếu sang phải. Chèn đầu dịch n phần tử; chèn cuối không dịch phần tử hiện có.
- Nếu i < n, tổng số lần xét và số lần dịch là (i + 1) + (n - i) = n + 1; nếu i = n, tổng là n. Do đó check-in thành công tốn Θ(n) theo mô hình này. Chèn cuối có chi phí O(1) khấu hao riêng, nhưng vẫn phải tìm vị trí O(n). Python đôi khi phải cấp phát lại vùng nhớ của list khi tăng kích thước; tổng thời gian xấu nhất vẫn O(n).
- Thuật toán không sắp xếp lại cả danh sách và chỉ dùng các biến chỉ số, mã, tên, kg cùng một bản ghi mới. Không tính vùng nhớ của chính dữ liệu được thêm và vùng cấp phát nội bộ của list là bộ nhớ làm việc của thuật toán.
- Nếu lỗi, hàm kết thúc trước bước chèn; thời gian phụ thuộc thời điểm phát hiện lỗi và tối đa O(n) khi xét theo n.

### 5.2. Vì sao thống kê dùng O(1) bộ nhớ phụ?

Chỉ cần hai biến tích lũy `total_kg`, `over_limit`, một biến hành khách hiện tại và biến `kg`. Số lượng biến không tăng theo n; không tạo list lọc, list kg, list comprehension hoặc bản sao của `passengers`. Mỗi hành khách được đọc đúng một lần, nên thời gian Θ(n) và bộ nhớ phụ O(1) theo mô hình đếm biến thông thường.

## 6. Cách chạy và kiểm thử

Trong thư mục chứa bốn tệp, chạy:

```bash
python main.py
python kiem_tra.py
```

Bộ kiểm tra gồm 8 mục: chuẩn hóa mã và k; xem đầu/cuối; tìm kiếm và đếm bước; chèn đúng thứ tự; dữ liệu sai không làm đổi danh sách; thống kê; kiểm tra 600 hành khách; kiểm tra CLI tự động. Kết quả chạy: `Kết quả: 8/8 mục đạt`.
