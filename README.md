# Thiệp chúc mừng năm mới 2027

Trang: https://phanquochuyiuh.github.io/hpny/

## Cách ghi link

| Muốn gì | Link |
| --- | --- |
| Lời chúc ngẫu nhiên, 5 câu | `https://phanquochuyiuh.github.io/hpny/` |
| Thêm tên người nhận | `https://phanquochuyiuh.github.io/hpny/?ten=mẹ` |
| Tự viết lời chúc | `https://phanquochuyiuh.github.io/hpny/?ten=mẹ&loi=Chúc+mẹ+năm+mới+thật+nhiều+sức+khỏe!` |
| Đổi nhạc | thêm `&nhac=2` hoặc `&nhac=3` vào cuối link |

- Phần đầu tiên sau địa chỉ bắt đầu bằng `?`, các phần sau nối bằng `&`.
- Dấu cách viết thành `+`. Đừng dùng dấu `#`.
- Lời chúc tối đa 150 ký tự, tính cả dấu cách; mỗi emoji tính khoảng 2. Tên tối đa 40.
- Trước khi gửi: dán link vào trình duyệt để xem thử, rồi chép lại link trên thanh địa chỉ.

## Khi nào lời chúc tự viết không hiện

Trang bỏ qua lời chúc và hiện một trong 5 câu có sẵn nếu lời chúc:

- dài quá 150 ký tự;
- có link hoặc tên miền như `abc.com`;
- có thẻ HTML;
- có một từ dài liền từ 20 chữ cái trở lên, hoặc chữ bị chồng nhiều dấu;
- không có chữ hay emoji nào.

## Sửa 5 câu có sẵn

Mở `index.html`, tìm `class="loi"`. Mỗi câu gồm một dòng tiếng Việt và một dòng tiếng Anh ngay dưới.
