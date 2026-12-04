# Phân tích và thiết kế: mã vận đơn J&T

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu)         | Kết quả in ra khi hợp lệ    | Thông báo trong các bẫy                                       |
|-----------|-----------------------------|-----------------------------|---------------------------------------------------------------|
|1          |Cách 1: Mã, Cách 2: 9 số đầu |Mã hợp lệ, Mã đầy đủ         | Lỗi: Mã vận đơn phải gồm JT và 10 chữ số                      |
|2          |Mã, người nhận               |Đã nhận(mã) cho (người nhận) | Mã vận đơn sai chữ số kiểm tra, Người nhận không được để trống|
|3          |Các mã cách nhau dấu phẩy    |Hợp lệ a/n mã, Mã sai: ...   | Lô không có mã sai: không in dòng Mã sai                      |
|4          |Không nhập                   |Mỗi đơn đã nhận một dòng     | Không                                                         |
|Menu       |Lựa chọn                     |Chức năng từ 1-5             | Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5            |

## 2. Luồng chương trình
parcels = bản sao đơn mẫu
lặp mãi:
    in menu, đọc lựa chọn (bỏ khoảng trắng hai đầu)
    "1": hỏi cách; "1": normalize + is_valid, in kết quả; "2": kiểm tra 9 chữ số, in check_digit; khác: báo sai
    "2": đọc mã, người nhận; receive; ValueError thì in "Lỗi: ..."
    "3": tách theo dấu phẩy; invalid_codes; in số hợp lệ, in mã sai nếu có
    "4": in các đơn đã nhận
    "5": in lời chào, thoát vòng lặp
    ngược lại: in "Lựa chọn không hợp lệ..." rồi lặp lại
## 3. Ba hàm đệ quy

| Hàm           | Trường hợp cơ sở | Bước đệ quy                                                 | Vì sao dừng                   |
|---------------|------------------|-------------------------------------------------------------|-------------------------------|
| clean         |Chuỗi rỗng trả "" |Làm sạch text[1:], bỏ hoặc đổi chữ hoa ký tự đầu và ghép lại |Mỗi lần chuỗi ngắn đi 1 ký tự  |
| luhn_sum      |Chuỗi rỗng trả 0  |Xử lý chữ số cuối,cộng với luhn_sum(digits[:-1], not double) |Mỗi lần bỏ 1 chữ số            |
| invalid_codes |List rỗng trả []  |Gọi trên codes[1:] một lần, thêm mã đầu vào kết quả nếu sai  |Mỗi lần list ngắn đi 1 phần tử |

Chạy tay luhn_sum("8402193752", False):

| Tầng | Chữ số | Gấp đôi? | Giá trị cộng |
|------|--------|----------|--------------|
|  1   |   2    |  Không   |     2        |
|  2   |   5    |  Có      |   10 -> 1    |
|  3   |   7    |  Không   |     7        |
|  4   |   3    |  Có      |     6        |
|  5   |   9    |  Không   |     9        |
|  6   |   1    |  Có      |     2        |
|  7   |   2    |  Không   |     2        |
|  8   |   0    |  Có      |     0        |
|  9   |   4    |  Không   |     4        |
|  10  |   8    |  Có      |   16 -> 7    |

Tổng: 2 + 1 + 7 + 6 + 9 + 2 + 2 + 0 + 4 + 7 = 40, chia hết cho 10 nên mã đúng

## 4. Chi phí chép chuỗi khi cắt text[1:]
Chuỗi n ký tự thì các lát cắt dài n−1, n−2, ..., 0. Tổng số ký tự phải chép là n(n−1)/2, tức O(n²). Với mã chỉ vài chục ký tự thì không đáng kể. Với lô hàng nghìn mã thì đệ quy trên list còn chạm giới hạn độ sâu khoảng 1.000 của Python