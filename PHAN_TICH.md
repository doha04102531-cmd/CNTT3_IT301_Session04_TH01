# PHÂN TÍCH VÀ THIẾT KẾ: THẺ THÀNH VIÊN HIGHLANDS

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu)   | Kết quả in ra khi hợp lệ  | Thông báo trong các bẫy  |
| ---| --- | --- | ---|
| 1. Xem lịch sử và điểm | Không                  | In danh sách hóa đơn, số thứ tự, số tiền; tổng điểm và hạng thẻ | Nếu lịch sử rỗng: Chưa có hóa đơn nào                                                                            |
| 2. Thêm hóa đơn  | Số tiền (chuỗi nhập từ bàn phím) | Đã thêm hóa đơn . Điểm mới     | Nếu không phải số nguyên hoặc ngoài khoảng 1.000–5.000000: Lỗi Số tiền phải là số nguyên từ 1.000 đến 5.000.000 |
| 3. Đếm hóa đơn lớn     | Ngưỡng (chuỗi nhập từ bàn phím)  | Có <k> hóa đơn từ <ngưỡng> trở lên                         | Nếu không phải số nguyên dương: Lỗi: Ngưỡng phải là số nguyên dương                                             |
| 4. Hóa đơn lớn nhất    | Không cần nhập                   | Hóa đơn lớn nhất: <tiền>                                      | Nếu lịch sử rỗng: Chưa có hóa đơn nào                                                                            |
| 5. Thoát               | Không cần nhập                   | Cảm ơn quý khách. Hẹn gặp lại!                                | Không có                                                                                                            |
| Menu sai               | Lựa chọn từ bàn phím             | Thực hiện chức năng tương ứng từ 1 đến 5                        | Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5                                                              |


## 2. Luồng chương trình

Bước 1: Khởi tạo lịch sử hóa đơn bằng hàm make_bills()

Bước 2: Hiển thị menu gồm 5 chức năng.

Bước 3: Nhập lựa chọn của người dùng.

Bước 4: Kiểm tra lựa chọn:

- Nếu chọn 1: Hiển thị lịch sử hóa đơn, tính tổng điểm và xác định hạng thẻ.
- Nếu chọn 2: Nhập số tiền, kiểm tra dữ liệu, thêm hóa đơn vào cuối danh sách và tính lại điểm.
- Nếu chọn 3: Nhập ngưỡng, kiểm tra dữ liệu và đếm số hóa đơn có giá trị lớn hơn hoặc bằng ngưỡng.
- Nếu chọn 4: Tìm và hiển thị hóa đơn có giá trị lớn nhất.
- Nếu chọn 5: In lời cảm ơn và kết thúc chương trình.
- Nếu lựa chọn không thuộc từ 1 đến 5: In thông báo lỗi và hiển thị lại menu.

Bước 5: Sau khi thực hiện chức năng 1, 2, 3 hoặc 4, quay lại menu chính.

Bước 6: Chương trình chỉ kết thúc khi người dùng chọn chức năng 5.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở   | Bước đệ quy   | Vì sao dừng    |
| ---| --- | ---| ---|
| total_points(bills)         | Nếu danh sách rỗng thì trả về 0.                                                    | Lấy điểm của hóa đơn đầu tiên bằng bills[0] // 10000, sau đó cộng với kết quả gọi lại hàm trên phần còn lại bills[1:]. | Mỗi lần gọi hàm, danh sách giảm đi một phần tử. Khi danh sách rỗng, hàm trả về 0 và kết thúc.       |
| count_big(bills, threshold) | Nếu danh sách rỗng thì trả về 0.                                                    | Kiểm tra hóa đơn đầu tiên. Nếu lớn hơn hoặc bằng ngưỡng thì cộng 1, ngược lại cộng 0, sau đó gọi lại hàm với phần còn lại. | Mỗi lần gọi hàm, danh sách giảm một phần tử. Khi danh sách rỗng, hàm trả về 0.                      |
| largest(bills)              | Nếu danh sách rỗng thì trả về None. Nếu chỉ có một hóa đơn thì trả về hóa đơn đó. | Tìm giá trị lớn nhất của phần danh sách còn lại, sau đó so sánh với hóa đơn đầu tiên và trả về giá trị lớn hơn.            | Mỗi lần gọi hàm, danh sách giảm một phần tử. Khi chỉ còn một phần tử hoặc danh sách rỗng, hàm dừng. |

### Chuỗi lời gọi của total_points([45000, 120000, 59000])

Các lời gọi đệ quy:

```text
total_points([45000, 120000, 59000])
= 4 + total_points([120000, 59000])

= 4 + 12 + total_points([59000])

= 4 + 12 + 5 + total_points([])

= 4 + 12 + 5 + 0

= 21
```

Kết quả: 21 điểm.

Giải thích:

- Hóa đơn 45.000đ được 4 điểm.
- Hóa đơn 120.000đ được 12 điểm.
- Hóa đơn 59.000đ được 5 điểm.
- Khi danh sách rỗng, hàm trả về 0 và kết thúc quá trình đệ quy.

## 4. Hội viên có 5.000 hóa đơn

Nếu một hội viên có 5.000 hóa đơn, ba hàm đệ quy phải gọi lại chính nó nhiều lần, mỗi lần xử lý một hóa đơn.

Điều này có thể gây ra lỗi RecursionError vì Python giới hạn số lần gọi đệ quy lồng nhau mặc định khoảng 1.000 lần.

Vì vậy, khi số lượng hóa đơn quá lớn, chương trình có thể không xử lý hết được và bị dừng do vượt quá giới hạn đệ quy.

Đối với bài tập này, sử dụng đệ quy giúp luyện tập cách chia bài toán thành các phần nhỏ hơn, nhưng trong chương trình thực tế với dữ liệu lớn nên cân nhắc sử dụng vòng lặp để tránh giới hạn đệ quy của Python.
