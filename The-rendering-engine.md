

## Bước 1: Parsing HTML & CSS
![Flow of rendering engine](https://viblo.asia/uploads/34353051-27b9-4389-ab03-945c1167bd6b.png)
- Parses HTML tag: Phân tích các thẻ HTML được viết trong code thành cấu trúc dạng DOM (Document Object Model) tree. HTML parsing được xử lý từ trên xuống dưới và dừng lại khi gặp thẻ internal/external `<script>`, ở quá trình này `<script>` sẽ đượcc gửi qua cho **Javascript Engine** xử lý, sau khi xử lý xong thì HTML parsing sẽ tiếp tục. Đây cũng là lý do nên đưa các thẻ `<script>` xuống cuối nội dung trang web khi code. Nó giúp cho quá trình parses HTML không bị gián đoạn.
- Parse CSS:
![parse CSS](https://viblo.asia/uploads/35ca9138-b6b2-4085-9016-209be5544e88.jpg)

 Giống với HTML, CSS cũng chia thành dạnh nhánh như hình trên phục vụ cho việc style các thành phần trong DOM. DOM và CSSDOM xảy ra 1 cách độc lập nhau.


## Bước 2: Render tree construction.
- Ở giai đoạn này sẽ tạo cấu trúc của trang web bằng cách kết hợp DOM và CSSDOM đã được xử lý giai đoạn 1. Mục tiêu của Render tree là sẽ sắp xếp các elements theo thứ tự sẽ được hiển thị từ trên xuống kết hợp với style từ CSSDOM.
- Render tree ở đây chỉ chứa những thành phần hiển thị trên web. Những thành phần có thuộc tính CSS là `display: none` sẽ không hiển thị.
- **Chú ý**: `display: none`: Xem như không hiển thị và không ảnh hưởng tới hiệu năng. `visiablity: hidden`: trình duyệt sẽ xử lý để ẩn element này và sẽ ảnh hưởng đến hiệu năng của trang web. 

## Bước 3: Layout of the render tree ( Flow / re-flow )
- Giai đoạn này được gọi là Layout process với nhiệm vụ tính toán vị trí hiển thị cũng như hình dáng của các đối tượng của render tree. Việc tính toán và phân bổ đối đối tượng sẽ được thực hiện tuần tự từ trái sang phải và trên xuống dưới tính từ tọa độ trên cùng từ bên trái. Việc này sẽ mang ý nghĩa quan trọng và quyết định đến hiển thị và bố cục layout trước khi chuyển sang giai đoạn xuất ra giao diện (painting bên dưới).
## Bước 4: Paint the render tree.
- Đây là giai đoạn cuối của quá trình, trình duyệt sẽ hiển thị nội dung đến cho người dùng. Quá trình painting này cũng được làm theo thứ tự nhất định (từ trên xuống, trái qua phải, từ background colour => background image => border) và xuất ra dạng pixels hiển thị.

- Thời gian để painting sẽ phụ thuộc và kích thước của cấu trúc DOM, CSSOM. Một vài thuộc tính sẽ tốn thời gian painting hơn những thuộc tính khác (Ví dụ background-image sẽ chậm hơn solid background colour).
- Cũng lưu ý là tất cả những thay đổi của giao diện thì quá trính Painting cũng phải xử lý lại, Ví dụ khi bạn thay đổi style thì trình duyệt sẽ xử lý lại để restyle, repainting các element trên web. Khi bạn thay đổi vị trí của các elements thì cũng sẽ gây nên sự thay đổi về painting và re-layout. Việc thay đổi này là khó tránh khỏi, tuy nhiên có một số kỹ thuật trong lập trình giúp bạn chế việc re-painting này, bạn có thể tham khảo [tại đây] (https://www.sitepoint.com/10-ways-minimize-reflows-improve-performance/).