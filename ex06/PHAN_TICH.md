# Phân tích lỗi: tính năng "Phát ngay"

## 1. Vì sao số bài thành 5 sau lần gọi đầu? Thiếu dòng lệnh nào?

Sau khi tìm thấy `ZM003`, mã hiện tại gỡ node bằng `prev.next = prev.next.next`, nhưng không giảm `size`. Sau đó `playlist.add_first(code)` tăng `size` thêm 1. Cần giảm `playlist.size` đi 1 khi gỡ node để việc thêm lại ở đầu giữ nguyên tổng số bài.

## 2. Lần gọi thứ hai: tail trỏ tới node nào sau khi gỡ? Lệnh cần thêm

`ZM004` đang ở cuối. Khi gỡ nó, mã cập nhật liên kết `ZM003.next` thành `None` nhưng không cập nhật `tail`, nên `tail` vẫn trỏ tới node `ZM004` đã bị tách khỏi danh sách. Cần gán `playlist.tail = prev` ngay sau khi nối lại liên kết nếu node bị gỡ chính là `tail`.

## 3. Lần gọi thứ ba: vì sao có hai bài ZM004?

Vòng `while` chỉ kiểm tra `prev.next`, nên không xét node `head` (node mà `prev` đang trỏ tới ban đầu). Khi `ZM004` đã đứng đầu, không node nào được gỡ; hàm vẫn gọi `add_first("ZM004")`, tạo thêm một node cùng mã ở đầu.

## 4. Lần gọi với ZM999: vì sao bài vẫn được thêm và hàm trả True?

`ZM999` không có trong danh sách nên vòng lặp đi tới cuối và kết thúc mà không tìm thấy gì. Tuy nhiên, mã vẫn gọi `add_first(code)` sau vòng lặp rồi trả về `True` vô điều kiện. Phải trả `False` khi tìm kiếm kết thúc mà không có node phù hợp, trước khi thêm hoặc thay đổi danh sách.

## 5. Vì sao ZM005 không xuất hiện?

Sau khi gỡ `ZM004` ở cuối, `tail` vẫn trỏ tới node `ZM004` đã bị tách khỏi chuỗi bắt đầu từ `head`. Lần `add_last("ZM005")` nối node mới vào `tail` cũ, tức node `ZM004`, chứ không nối vào node cuối còn được duyệt từ `head`. Vì vậy `ZM005` không thể được tìm thấy khi duyệt danh sách từ `head`.

## 6. Vì sao danh sách rỗng báo AttributeError?

Khi danh sách rỗng, `playlist.head` là `None`. Mã gán `prev = playlist.head` rồi truy cập `prev.next`, tức gọi `.next` trên `None`, gây `AttributeError`. Cần kiểm tra danh sách rỗng và trả về `False` trước khi truy cập node.

## 7. Các trường hợp play_now phải kiểm tra và giá trị trả về

| Trường hợp | Việc cần làm | Trả về |
|---|---|---|
| Danh sách rỗng | Không thay đổi danh sách | `False` |
| Bài đã ở đầu | Giữ nguyên danh sách | `True` |
| Bài ở giữa | Gỡ node, giảm `size`, đưa lên đầu | `True` |
| Bài ở cuối | Gỡ node, cập nhật `tail`, giảm `size`, đưa lên đầu | `True` |
| Không có bài | Không thay đổi danh sách | `False` |

## 8. Big-O thời gian của play_now và lý do

Thời gian là O(n), với n là số bài. Trường hợp xấu nhất cần duyệt gần như toàn bộ danh sách để tìm mã bài hoặc xác định rằng mã đó không tồn tại. Các thao tác gỡ node, cập nhật `tail`, và thêm node ở đầu đều là O(1).
