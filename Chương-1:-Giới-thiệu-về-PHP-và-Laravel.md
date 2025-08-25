Welcome to the myWebApp wiki!
### Chương 1: Giới thiệu về PHP và Laravel
https://www.coursera.org/learn/laravel-framework-and-php/home/module/1
Khoá Coursera (Khóa 1):

### Module 1:
### 1.1 Giới thiệu PHP
- PHP là một ngôn ngữ lập trình phía máy chủ, được sử dụng rộng rãi để phát triển các ứng dụng web động.
- Nó có khả năng tương tác với cơ sở dữ liệu và hỗ trợ nhiều tính năng mạnh mẽ cho việc xây dựng trang web.
### 1.2 Cú pháp PHP
Mã PHP được đặt trong cặp thẻ như sau:

<?php

Khai báo biến

Biến bắt đầu với ký hiệu $, ví dụ: $ten = "phenikaa";
Câu lệnh kết thúc bằng dấu ;
$ten = "Phenikaa";
Chú thích:

Một dòng: // đây là chú thích

Nhiều dòng: /* chú thích nhiều dòng */

//đây là chú thích một dòng
/*
 * đây là chú thích nhiều dòng
 */

### 1.3 Cấu trúc điều khiển 
PHP hỗ trợ đầy đủ cấu trúc điều khiển giống C/Java:
- If - else
if ($tuoi >= 18) {
    echo "Bạn đã trưởng thành";
} else {
    echo "Bạn chưa đủ tuổi";
}
- swich
switch ($ngay) {
  case 2: echo "Thứ hai"; break;
  case 3: echo "Thứ ba"; break;
  default: echo "Không rõ";
}
- Vòng lặp: for, while, do...while, foreach.
for ($i=1; $i<=5; $i++) {
    echo $i."<br>";
}

### 1.4 Hàm
- Hàm trong PHP là một khối mã có thể tái sử dụng, giúp tổ chức mã và thực hiện các tác vụ cụ thể.
- PHP cung cấp nhiều hàm tích hợp sẵn và cho phép người dùng định nghĩa hàm riêng để tối ưu hóa mã nguồn.

### 1.5 Vai trò của PHP trong phát triển lập trình web
- PHP đóng vai trò quan trọng trong việc phát triển các ứng dụng web động, cho phép lập trình viên tạo ra các trang web tương tác và có khả năng xử lý dữ liệu từ người dùng.
- Với khả năng kết nối dễ dàng đến các cơ sở dữ liệu như MySQL, PHP giúp lưu trữ và truy xuất dữ liệu một cách hiệu quả, từ đó tạo ra các ứng dụng như hệ thống quản lý nội dung, thương mại điện tử, và nhiều loại ứng dụng web khác.
- PHP cũng hỗ trợ nhiều framework mạnh mẽ như Laravel, giúp tăng tốc độ phát triển và cải thiện chất lượng mã nguồn, đồng thời cung cấp các tính năng bảo mật và hiệu suất cao.