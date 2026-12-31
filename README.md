# Thiệp chúc mừng năm mới 2027

![Bao lì xì mở ra trên nền trời xanh, bên cạnh là số 2027 và chữ Chúc mừng năm mới](xem-truoc.jpg)

Gửi link cho ai, người đó sẽ thấy một bao lì xì. Chạm vào bao là mở ra lời chúc, có nhạc và pháo hoa. Mở rồi chạm tiếp vào bao thì ra câu chúc khác.

## Gửi ngay

Chép link này rồi gửi là xong. Trang tự chọn một trong 5 câu chúc có sẵn.

```
https://phanquochuyiuh.github.io/hpny/
```

## Ghi tên người nhận

Thêm `?ten=` và tên vào cuối link. "Chúc bạn…" sẽ thành "Chúc mẹ…".

```
https://phanquochuyiuh.github.io/hpny/?ten=mẹ
```

## Tự viết lời chúc

1. Chép link mẫu này:

   ```
   https://phanquochuyiuh.github.io/hpny/?ten=mẹ&loi=Chúc+mẹ+năm+mới+thật+nhiều+sức+khỏe!
   ```

2. Sửa tên sau `ten=` và lời chúc sau `loi=`. Chỗ nào có dấu cách thì gõ dấu `+`.
3. Dán link vào trình duyệt để xem thử.
4. Ưng rồi thì chép lại link trên thanh địa chỉ và gửi. Làm vậy link không bị đứt ở chữ có dấu.

Lời chúc dài tối đa 150 ký tự, dưới 80 là đẹp nhất. Đừng dùng dấu `#`, vì phần chữ phía sau sẽ bị mất. Lời tự viết không đổi khi người nhận chạm tiếp vào bao.

Không muốn ghi tên thì bắt đầu bằng `?loi=`:

```
https://phanquochuyiuh.github.io/hpny/?loi=Chúc+cả+nhà+năm+mới+bình+an!
```

## Đổi nhạc

Thêm `&nhac=` và số bài vào cuối link:

```
https://phanquochuyiuh.github.io/hpny/?ten=mẹ&nhac=2
```

| Số | Bài nhạc |
| --- | --- |
| 1 | Nhạc Tết vui, nhịp nhanh (không ghi gì thì phát bài này) |
| 2 | Auld Lang Syne, đàn tranh và sáo |
| 3 | Nhạc xuân nhẹ nhàng |

Nhạc phát khi người nhận chạm vào màn hình. Muốn tắt thì bấm nút loa ở góc phải phía trên.

## Ghép tất cả vào một link

Phần đầu tiên bắt đầu bằng `?`, các phần sau bắt đầu bằng `&`:

```
https://phanquochuyiuh.github.io/hpny/?ten=mẹ&loi=Chúc+mẹ+luôn+vui+khỏe!&nhac=3
```

## Lời tự viết không hiện?

Trang sẽ hiện một câu có sẵn thay vào nếu lời chúc:

- dài quá 150 ký tự, tính cả dấu cách, mỗi emoji tính khoảng 2
- có địa chỉ web như `abc.com`
- có mã lập trình như `<b>`
- có một từ viết liền từ 20 chữ cái trở lên
- chỉ có số hoặc dấu câu

Tên cũng vậy, tối đa 40 ký tự. Tên không hợp lệ thì trang ghi "bạn".

## Sửa 5 câu chúc có sẵn

1. Trên GitHub, mở file `index.html` rồi bấm hình cây bút.
2. Tìm `<p class="loi">` để tới chỗ ghi lời chúc. 5 câu nằm liền nhau, mỗi câu gồm một dòng tiếng Việt và một dòng tiếng Anh ngay dưới.
3. Sửa lời chúc, giữ nguyên những đoạn nằm trong dấu `<` và `>`.
4. Bấm **Commit changes**, đợi vài phút rồi tải lại trang.
