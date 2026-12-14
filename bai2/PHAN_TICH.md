# Phân tích và thiết kế: mẫu in Sapo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các mẫu | Không có | Mỗi mẫu một dòng, đánh số từ 1: `1. Khách: {ten_khach} - Đơn [ma_don]` | Danh sách luôn gồm các mẫu hợp lệ nên không có lỗi |
| 2. Thêm mẫu in | Chuỗi (bỏ khoảng trắng hai đầu) | `Đã thêm mẫu <số thứ tự>.` | Bẫy 1-4: `Lỗi: Vị trí ...` (mẫu không được thêm). Bẫy 5: mẫu trống/`   `/trên 200 ký tự → `Lỗi: Mẫu in phải có từ 1 đến 200 ký tự` |
| 3. Kiểm tra một mẫu | Menu phụ: chuỗi `1` hoặc `2`; sau đó chuỗi mẫu in | Cách 1: `Hợp lệ`. Cách 2: `Hợp lệ` | Cách 1: `Không hợp lệ`. Cách 2: một trong 4 thông báo lỗi đầu tiên (bẫy 1: `([)]` → `Vị trí 3: dấu ')' không khớp với '[' ở vị trí 2`; bẫy 2: `"{" "}"` hợp lệ, nháy chưa đóng → `Vị trí <q>: dấu nháy kép chưa được đóng`; bẫy 3: `a)(` → `Vị trí 2: dấu ')' không có dấu mở`; bẫy 4: `{[(` → `Vị trí 3: dấu '(' chưa được đóng`). Menu phụ sai → `Lựa chọn không hợp lệ.`; mẫu trống/quá dài → `Lỗi: Mẫu in phải có từ 1 đến 200 ký tự` |
| 4. Thoát | Không có | `Đã lưu các mẫu in. Tạm biệt!` rồi kết thúc | Menu chính sai → `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` và hiện lại menu |

## 2. Luồng chương trình

Chương trình chính (`main`):

```
templates = make_templates()
lặp mãi:
    in menu chính; đọc choice
    nếu choice == "1": in các mẫu đánh số từ 1
    nếu choice == "2": đọc mẫu; thử add_template; thành công in "Đã thêm mẫu n.", ValueError in "Lỗi: <thông báo>"
    nếu choice == "3": đọc cách kiểm tra (1/2), sai thì in "Lựa chọn không hợp lệ." rồi về menu chính
                       đọc mẫu, clean (lỗi độ dài in "Lỗi: ..."), rồi check_template / is_balanced và in kết quả
    nếu choice == "4": in lời chào, dừng
    ngược lại: in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4."
```

Hàm `check_template(text)`:

```
stack = LinkedStack(); quote_pos = None
với mỗi ký tự c ở vị trí p (từ 1):
    nếu c là nháy kép: đang mở thì đóng (quote_pos = None), chưa mở thì mở (quote_pos = p)
    ngược lại nếu đang trong nháy kép: bỏ qua
    ngược lại nếu c là ngoặc mở: push (c, p)
    ngược lại nếu c là ngoặc đóng:
        nếu stack rỗng: trả "Vị trí p: dấu 'c' không có dấu mở"
        (o, q) = pop
        nếu o không phải cặp của c: trả "Vị trí p: dấu 'c' không khớp với 'o' ở vị trí q"
hết chuỗi: nếu quote_pos còn mở: trả lỗi nháy kép chưa đóng
           nếu stack còn phần tử: peek (ngoặc mở gần cuối nhất) → "Vị trí q: dấu 'o' chưa được đóng"
           ngược lại trả None (hợp lệ)
```

Lỗi được trả ngay khi gặp nên luôn là lỗi đầu tiên khi đọc từ trái sang phải (bẫy 3: `a)(` dừng ở vị trí 2).

## 3. Chạy tay check_template

| Mẫu | Ký tự (vị trí) | Ngăn xếp (đáy -> đỉnh) | Kết luận |
|---|---|---|---|
| `Giảm (10%]` | `(` (6) | `(`6 | push |
| | `]` (10) | pop được `(`6, không khớp với `[` | Lỗi: `Vị trí 10: dấu ']' không khớp với '(' ở vị trí 6` |
| `([)]` | `(` (1) | `(`1 | push |
| | `[` (2) | `(`1, `[`2 | push |
| | `)` (3) | pop được `[`2, không khớp với `(` | Lỗi: `Vị trí 3: dấu ')' không khớp với '[' ở vị trí 2` |

(Các ký tự không phải ngoặc như `G`, `i`, `1`, `0`, `%` không làm ngăn xếp thay đổi.)

## 4. Big-O, bộ nhớ

- **Vì sao chỉ đếm số ngoặc là không đủ:** đếm chỉ biết số lượng mở/đóng bằng nhau, không biết thứ tự và cặp. `([)]` có 2 mở, 2 đóng nhưng sai thứ tự: ngoặc đóng đầu tiên phải khớp với ngoặc mở *gần nhất chưa đóng*, đó là việc của ngăn xếp (vào sau, ra trước). Đếm cũng không cho biết vị trí lỗi.
- **Thời gian:** O(n) với n là độ dài mẫu: mỗi ký tự được đọc một lần, `push`, `pop`, `peek` đều O(1) (chỉ đổi `head`).
- **Bộ nhớ:** O(n). Ngăn xếp lớn nhất khi tất cả ký tự là ngoặc mở chưa được đóng (ví dụ `{[(` lặp lại, hoặc 200 dấu `(`): ngăn xếp chứa tới n nút (tối đa 200 với mẫu hợp lệ về độ dài). Mẫu chỉ toàn ngoặc đóng hoặc đóng ngay sau khi mở thì ngăn xếp chỉ chứa 0-1 nút.
