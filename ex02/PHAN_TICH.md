# Phân tích lỗi: danh sách phát Zing MP3

## 1. Danh sách sau từng lệnh add_last (mã hiện tại)

| Sau lệnh | Các node từ head | tail đang trỏ tới |
|---|---|---|
| `add_last("ZM001")` | `head -> ZM001 -> None` | Node `ZM001` |
| `add_last("ZM002")` | `head -> ZM001 -> ZM002 -> None` | Node `ZM001` |
| `add_last("ZM003")` | `head -> ZM001 -> ZM003 -> None` | Node `ZM001` |

Sau lệnh thứ hai, `tail` vẫn trỏ tới node `ZM001`, vì nhánh danh sách không rỗng chỉ nối node mới vào `tail.next` mà không cập nhật `tail`.

## 2. Vì sao ZM002 biến mất?

Khi thêm `ZM003`, `tail` vẫn là node `ZM001`, nên phép gán `self.tail.next = node` thay liên kết từ `ZM001` sang `ZM003`, ghi đè liên kết trước đó tới `ZM002`. Từ `head` không còn node nào dẫn tới `ZM002`; node này bị tách khỏi danh sách.

## 3. Dòng lệnh cần thêm trong add_last, và thêm ở nhánh nào

Trong nhánh `else` (danh sách không rỗng), sau `self.tail.next = node`, cần thêm:

```python
self.tail = node
```

Như vậy `tail` luôn trỏ tới node cuối cùng.

## 4. head và tail của morning sau add_first("ZM010")

`head` trỏ tới node `ZM010`, còn `tail` vẫn là `None`. Mã `add_first` hiện tại cập nhật `head` nhưng không cập nhật `tail` khi danh sách ban đầu rỗng.

## 5. Vì sao self.tail.next = node báo AttributeError?

Sau `add_first("ZM010")`, `head` khác `None` nên `add_last("ZM011")` đi vào nhánh `else`. Tuy nhiên `tail` vẫn là `None`, vì vậy truy cập `self.tail.next` gây `AttributeError`.

## 6. add_first cần làm thêm gì khi danh sách đang rỗng?

Khi node mới là node đầu tiên, ngoài việc đặt `head`, cần đặt `tail` cũng trỏ tới node đó. Cụ thể, nếu `tail` đang là `None` thì gán `self.tail = node`.

## 7. Vì sao số bài là 3?

`add_first` quên tăng `size`. Ba lần gọi `add_last` tăng `size` lên 3, nhưng lần thêm `ZM000` bằng `add_first` không cập nhật số lượng. Cả hai phương thức thêm đều phải tăng `size` đúng một lần.

## 8. Sau khi sửa, hai thao tác còn là O(1) không? Vì sao?

Có. `add_first` chỉ tạo node và cập nhật một vài con trỏ, `size`; `add_last` cũng chỉ tạo node, nối qua `tail`, cập nhật `tail` và `size`. Không phương thức nào duyệt qua danh sách, nên cả hai chạy trong O(1).
