# Lý thuyết

## Định nghĩa
- Views là các template Blade được sử dụng để tạo ra HTML hiển thị cho người dùng.
Để sử dụng một view trong ứng dụng Laravel, bạn cần trả về nó từ phương thức controller.

## Chức năng
- Tạo HTML động: Sử dụng Blade template để hiển thị dữ liệu từ cơ sở dữ liệu.
- Phân tách logic và giao diện: Giúp tách biệt xử lý trong Controller với phần hiển thị cho người dùng.
- Truyền dữ liệu dễ dàng: Cho phép gửi biến từ Controller sang View để hiển thị nội dung cụ thể.
- Blade Templating Engine: Cung cấp cú pháp ngắn gọn, hỗ trợ điều kiện và vòng lặp.
- Tái sử dụng: Có thể tạo template chung để dùng lại cho nhiều View, tiết kiệm thời gian và công sức.

Code

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Thu vien</title>
</head>
<body>
    <div>
        {{$trangName[0]}}

         {{$trangName[1]}}

          {{$trangName[2]}}
    </div>
</body>
</html>
```