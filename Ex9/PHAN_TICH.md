# Phân tích và thiết kế: hàng chờ phát nhạc Zing MP3

## 1. Input / Output

| Chức năng               | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ                      | Trả về trong các bẫy                                    |
| ------------------------- | ---------------------------- | ------------------------------------------ | ----------------------------------------------------------- |
| `add_song(code, title)` | String                       | Đã thêm: ZM001 - Bình minh trên phố  | Bẫy 1: Bài đã có trong hàng chờ                      |
| `play_next()`           |                              | Đang phát: ZM001 - Bình minh trên phố | Bẫy 1: Hàng chờ đang trống, không có bài để phát |
| `remove_song(code)`     | String                       | Đã bỏ: ZM003 - Đường về nhà        | Không tìm thấy bài ZM999 trong hàng chờ               |
| `to_lines()`            |                              | List danh sách phát                      | Hàng chờ trống                                           |

## 2. Giải pháp cho remove_song

Hình vẽ ba trường hợp (bỏ bài đầu, bỏ bài giữa, bỏ bài cuối) và các liên kết phải sửa:

[docs.google.com/spreadsheets/d/1LpvDuAB5QDfPVTaZdRs11dFWobso3QiAT_M2oFNpkWI/edit?usp=sharing](https://docs.google.com/spreadsheets/d/1LpvDuAB5QDfPVTaZdRs11dFWobso3QiAT_M2oFNpkWI/edit?usp=sharing)

## 3. Mã giả

### add_song

Nhập mã bài và nhập tên bài

Kiểm tra mã bài đã tồn tại hay chưa

Nếu tồn tại thì hiển thị thông báo đã tồn tại

Nếu không tồn tại thì cắt khoảng trắng đầu và cuối

Chuyển mã bài thành chữ hoa

Ghép thành chuỗi "MÃ_BÀI - TÊN_BÀI" và thêm cuối hàng chờ trong O(1))

### remove_song

Nhập mã bài cần xóa

Kiểm tra mã bài có tồn tại hay không

Nếu không tồn tại thì hiển thị thông báo lỗi

Nếu tồn tại thì xóa bài đó

## 4. Big-O thời gian (n là số bài đang chờ)

| Chức năng     | Big-O | Lý do                                                        |
| --------------- | ----- | ------------------------------------------------------------- |
| `add_song`    | O(n)  | Vì cần kiểm tra điều kiện có trùng mã hay không     |
| `play_next`   | O(1)  | Truy cập trực tiếp mà không cần duyệt                  |
| `remove_song` | O(n)  | Phải duyệt tuần tự để tìm node có mã bài tuong ứng |
| `to_lines`    | O(n)  | Phải duyệt qua toàn bộ danh sách                         |
