# Phân tích và thiết kế: bỏ mọi bài của một ca sĩ

## 1. Input / Output

Chuẩn hóa tên ca sĩ bằng cách bỏ khoảng trắng hai đầu rồi gọi `.title()`. Mã bài được bỏ khoảng trắng hai đầu và đổi thành chữ hoa; tên bài chỉ bỏ khoảng trắng hai đầu.

| Chức năng | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `add_song(code, title, artist)` | Ba chuỗi | Thêm node cuối trong `O(1)`, cập nhật `tail`, `size`; trả chuỗi `Đã thêm: MÃ - Tên - Ca Sĩ` | Chuẩn hóa đầu vào không nhất quán; nếu danh sách rỗng, node mới đồng thời là `head` và `tail` |
| `count_by_artist(artist)` | Chuỗi tên ca sĩ | Số nguyên đếm số node có tên ca sĩ chuẩn hóa trùng nhau | Tên viết hoa/thường hoặc có khoảng trắng ngoài được chuẩn hóa; danh sách rỗng/không có ca sĩ đó trả `0` |
| `remove_by_artist(artist)` | Chuỗi tên ca sĩ | Chuỗi thông báo số bài đã bỏ | Bỏ mọi node liên tiếp, node đầu/cuối, hoặc toàn danh sách; nếu không có kết quả, trả `Không có bài nào của <Tên chuẩn hóa>.` và giữ nguyên danh sách |
| `to_lines()` | Không có | Danh sách Python chứa từng dòng đánh số theo thứ tự liên kết | Danh sách rỗng trả `["Danh sách phát đang trống."]` |

## 2. Giải pháp cho `remove_by_artist`

- Giữ `previous` (node được giữ gần nhất) và `current` (node đang xét); đồng thời lưu `following = current.next` trước khi thay đổi liên kết.
- Nếu gỡ `current`, nối `previous.next` tới `following`, hoặc cập nhật `head` nếu node bị gỡ ở đầu. Con trỏ duyệt chuyển tới `following`, nhưng `previous` không đổi để node vừa nối vào được kiểm tra ngay.
- Xử lý bài đầu bằng cách cập nhật `head` mỗi lần gỡ node khi `previous is None`. Cách này xử lý được nhiều node đầu liên tiếp.
- Đặt lại `tail = None` trước khi duyệt và cập nhật `tail` mỗi lần giữ một node. Khi kết thúc, đó là node cuối còn lại; nếu không còn node nào thì `head` và `tail` đều là `None`. Mỗi lần gỡ giảm `size` đi một.

## 3. Chạy tay: bỏ Hoàng Lan

Ký hiệu mỗi bài bằng mã bài. Khi đang xét node bị gỡ, danh sách liên kết đã được cập nhật ngay trong bước đó.

| Bước | Con trỏ duyệt đang ở | Node đang xét | Gỡ hay giữ | Danh sách sau bước này |
|---|---|---|---|---|
| 1 | ZM001 | ZM001 - Hoàng Lan | Gỡ; `head` chuyển sang ZM002 | ZM002 → ZM003 → ZM004 → ZM005 → ZM006 |
| 2 | ZM002 | ZM002 - Hoàng Lan | Gỡ; `head` chuyển sang ZM003 | ZM003 → ZM004 → ZM005 → ZM006 |
| 3 | ZM003 | ZM003 - Minh Khôi | Giữ; `previous` là ZM003 | ZM003 → ZM004 → ZM005 → ZM006 |
| 4 | ZM004 | ZM004 - Hoàng Lan | Gỡ; ZM003 nối sang ZM005 | ZM003 → ZM005 → ZM006 |
| 5 | ZM005 | ZM005 - Thu An | Giữ; `previous` là ZM005 | ZM003 → ZM005 → ZM006 |
| 6 | ZM006 | ZM006 - Thu An | Giữ; `tail` là ZM006 | ZM003 → ZM005 → ZM006 → None |

Kết quả: còn 3 node, `head` là ZM003, `tail` là ZM006 và `tail.next` là `None`.

## 4. Mã giả của `remove_by_artist`

```text
chuẩn hóa artist
removed = 0; previous = None; current = head; tail = None
trong khi current khác None:
    following = current.next
    nếu artist của current trùng artist cần bỏ:
        nếu previous là None: head = following
        nếu không: previous.next = following
        size giảm 1; removed tăng 1
    nếu không:
        previous = current
        tail = current
    current = following
nếu head là None: tail = None
trả thông báo dựa trên removed
```

## 5. Big-O thời gian (n là số bài)

| Chức năng | Big-O | Lý do |
|---|---|---|
| `add_song` | `O(1)` | Nối node qua `tail`, không duyệt danh sách |
| `count_by_artist` | `O(n)` | Có thể phải kiểm tra mọi node |
| `remove_by_artist` | `O(n)` | Kiểm tra và cập nhật mỗi node tối đa một lần |
| `to_lines` | `O(n)` | Duyệt và tạo một dòng cho mỗi node |

Nếu lặp thao tác “tìm rồi bỏ một bài” riêng lẻ k lần, trường hợp xấu nhất tốn `O(kn)` (tối đa `O(n²)` khi k tỷ lệ với n), vì mỗi lần tìm có thể duyệt lại gần như toàn danh sách. `remove_by_artist` xử lý tất cả bài của cùng ca sĩ trong một lượt nên là `O(n)`.
