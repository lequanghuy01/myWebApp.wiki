# **PhP programming**
## Chương 1: Giới thiệu về PHP và Lavravel khóa Coursera (Khóa 1)
https://www.coursera.org/learn/laravel-framework-and-php/home/module/1
### 1.1 Giới thiệu PHP 
 - PHP là một ngôn ngữ lập trình phía máy chủ, được sử dụng rộng rãi để phát triển các ứng dụng web động.
 - Nó có khả năng tương tác với cơ sở dữ liệu và hỗ trợ nhiều tính năng mạnh mẽ cho việc xây dựng trang web.
### 1.2 Cú pháp PHP
Mã PHP được đặt trong cặp thẻ như sau:
```
<?php

```

Khai báo biến

+ Biến bắt đầu với ký hiệu $, ví dụ: $ten = "phenikaa";
+ Câu lệnh kết thúc bằng dấu ;

```
$ten = "Phenikaa";
```



Chú thích:

+ Một dòng: // đây là chú thích

+ Nhiều dòng: /* chú thích nhiều dòng */

  ```
  //đây là chú thích một dòng
  /*
   * đây là chú thích nhiều dòng
   */
  
  ```

### 1.3 Cấu trúc điều khiển
PHP hỗ trợ đầy đủ các cấu trúc điều khiển như các ngôn ngữ lập trình phổ biến khác:

#### if .. elseif ...else

Câu lệnh điều kiện: 

```
if ($tuoi >= 18)
  { echo "Đã đủ tuổi."; }
elseif ($tuoi == 17)
  { echo "Gần đủ tuổi."; }
else
  { echo "Chưa đủ tuổi."; }

```
#### Loop : For / while /do...while

Câu lệnh lặp: // for 
```
for ($i = 0; $i < 5; $i++)
    { echo $i; }

```

// while

```

while $i = 0;
while ($i < 5)
{
  echo $i;
  $i++;
}

```

// do...while
```


$i = 0;
do {
  echo $i;
  $i++;
}
while ($i < 5);

```

//Re nhanh switch..case


switch...case: 
```
$ngay = "thu hai";
switch ($ngay)
{ case "thu hai":
  echo "Hôm nay là đầu tuần.";
  break;

  case "thu ba":
  echo "Hôm nay là thứ 3.";
  break;

  default: echo "Không rõ ngày.";
}

```
### 1.4 Hàm trong PHP

+ Giống Methods trong Class
+ Hàm là khối mã thực hiện một nhiệm vụ cụ thể, tái sử dụng.

Ví dụ: 
```
function chao($ten)
{
   return "Xin chào, " . $ten;

}

```

echo chao("Minh");

Đặc điểm:

+ Có thể có hoặc không tham số.

+ Có thể trả về giá trị bằng return.

PHP cũng hỗ trợ hàm ẩn danh (anonymous functions) và các hàm callback.

### 1.5 Vai trò của PHP trong phát triển ứng dụng Web
 - PHP đóng vai trò quan trọng trong việc phát triển các ứng dụng web động, cho phép lập trình viên tạo ra các trang web tương tác và có khả năng xử lý   dữ liệu từ người dùng.
 - Với khả năng kết nối dễ dàng đến các cơ sở dữ liệu như MySQL, PHP giúp lưu trữ và truy xuất dữ liệu một cách hiệu quả, từ đó tạo ra các ứng dụng như hệ thống quản lý nội dung, thương mại điện tử, và nhiều loại ứng dụng web khác.
 - PHP cũng hỗ trợ nhiều framework mạnh mẽ như Laravel, giúp tăng tốc độ phát triển và cải thiện chất lượng mã nguồn, đồng thời cung cấp các tính năng bảo mật và hiệu suất cao.