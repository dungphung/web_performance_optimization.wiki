Tìm hiểu về các bước mà Rendering Engine xử lý 1 trang web để hiển thị lên trình duyệt.

## Bước 1: Parsing HTML & CSS
![Flow of rendering engine](https://viblo.asia/uploads/34353051-27b9-4389-ab03-945c1167bd6b.png)
- Parses HTML tag: Phân tích các thẻ HTML được viết trong code thành cấu trúc dạng DOM (Document Object Model) tree. HTML parsing được xử lý từ trên xuống dưới và dừng lại khi gặp thẻ internal/external `<script>`, ở quá trình này `<script>` sẽ đượcc gửi qua cho **Javascript Engine** xử lý, sau khi xử lý xong thì HTML parsing sẽ tiếp tục. Đây cũng là lý do nên đưa các thẻ `<script>` xuống cuối nội dung trang web khi code. Nó giúp cho quá trình parses HTML không bị gián đoạn.
- Parse CSS:
![parse CSS](https://viblo.asia/uploads/35ca9138-b6b2-4085-9016-209be5544e88.jpg)

 Giống với HTML, CSS cũng chia thành dạnh nhánh như hình trên phục vụ cho việc style các thành phần trong DOM. DOM và CSSDOM xảy ra 1 cách độc lập nhau.


## Bước 2: RENDER TREE construction.

![Render Tree](https://developers.google.com/web/fundamentals/performance/critical-rendering-path/images/render-tree-construction.png)
- Để xây dựng `Render Tree` trình duyệt sẽ lần lượt thực hiện các bước sau:
1. Bắt đầu tại node cha của `DOM tree`, lần lượt đi qua từng node.
 + Một vài node không hiển thị ( `script`, `meta`, v.v.v ) thì chúng sẽ được bỏ qua.
 + Một vài node bị ẩn bởi CSS thì sẽ được bỏ ra khỏi `Render tree`. Ví dụ như `span` ở trên đã bị ẩn đi bởi CSS `display: none`.
2. Với những node hiển thị thì sẽ tìm CSSDOM tương ứng và áp dụng nó vào node đó.
3. Đưa ra các node với nội dung và `style` của nó.
- Kết quả cuối cùng sẽ chưa nội dung và thông tin style của tất cả các node cho việc hiện thị trên browser.


## Bước 3: Layout of the render tree ( Flow / re-flow )
- Tới hiện tại ta đã biết được node nào được hiện thị cùng với nội dung và style của node đó. Tuy nhiên ta chưa tính toán chính xác vvij trí và kích thước để hiển thị trên trình duyệt của từng thiết bị. Đó chính là mục đích của bước 3 `Layout`.

- Là quá trình tính toán vị trí và hình dáng của các thành phần trong `RENDER TREE` với mục đích re-rendering 1 phần hoặc tất cả thành phần trong `RENDER TREE`. Việc tính toán và phân bổ đối đối tượng sẽ được thực hiện tuần tự từ trái sang phải và trên xuống dưới tính từ tọa độ trên cùng từ bên trái. Việc này sẽ mang ý nghĩa quan trọng và quyết định đến hiển thị và bố cục layout trước khi chuyển sang giai đoạn xuất ra giao diện (painting bên dưới).

## Bước 4: Paint the render tree.
- Đây là giai đoạn cuối của quá trình, trình duyệt sẽ hiển thị nội dung đến cho người dùng. Quá trình painting này cũng được làm theo thứ tự nhất định (từ trên xuống, trái qua phải, từ background colour => background image => border) và xuất ra dạng pixels hiển thị.

- Thời gian để painting sẽ phụ thuộc và kích thước của cấu trúc DOM, CSSOM. Một vài thuộc tính sẽ tốn thời gian painting hơn những thuộc tính khác (Ví dụ background-image sẽ chậm hơn solid background colour).
- Cũng lưu ý là tất cả những thay đổi của giao diện thì quá trính Painting cũng phải xử lý lại, Ví dụ khi bạn thay đổi style thì trình duyệt sẽ xử lý lại để restyle, repainting các element trên web. Khi bạn thay đổi vị trí của các elements thì cũng sẽ gây nên sự thay đổi về painting và re-layout. Việc thay đổi này là khó tránh khỏi, tuy nhiên có một số kỹ thuật trong lập trình giúp bạn chế việc re-painting này, bạn có thể tham khảo [tại đây] (https://www.sitepoint.com/10-ways-minimize-reflows-improve-performance/).