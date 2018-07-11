![browser](http://taligarsiel.com/Projects/layers.png)

**User Interface** : Nơi tương tác giữa người dùng và trình duyệt. Nó gồm các thành phần như thanh Address, nút Reload - Back - Home v.v.v.

**Browser Engine**: Nơi cung cấp các hành động để giao tiếp và xử lý dữ liệu từ tầng **Rendering Engine** lên tầng **User Interface** và ngược lại chuyển đổi những hành động người dùng thao tác treen tầng **User Interface** xuống **Rendering Engine**.

**Rendering Engine**: Đây là tầng quan trọng, nó đóng vai trò xử lý các thẻ HTML, CSS, JS để tạo giao diện hiển thị lên tầng **User Interface**, những gì người dùng trình duyệt sẽ thấy và tương tác. Các trình duyệt họ dùng những bộ xử lý Rendering Engine không giống nhau như sau ( đây cũng là lý do trang web trên trình duyệt khác nhau lại hiển thị khác nhau): 

![Rendering Engine](https://viblo.asia/uploads/2a8da560-771b-4712-ac6e-968964fcd62a.png)

**Neworking**: Có nhiệm vụ gọi các ggiao thức về mạng. 

**UI Backend** Có chức năng xử lý và hiển thị các UI components như combo-boxes, textbox, dropdown hiển thị trên web. 

**Javascript Interpeter**: Xử lý và thực hiện các đoạn mã JS để hiển thị lên trang web. 

**Data persistence**: Có chức năng lưu thông tin và dữ liệu trên client. Những dữ liệu này là **Cache**, **Cookies**, **localStorage**, **indexedDB**, **WebSQL**, và FileSystem tùy vào từng trình duyệt.