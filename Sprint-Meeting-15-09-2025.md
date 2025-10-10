# User Story 8: Migration

**Migration (di chuyển, chuyển đổi)** là quá trình chuyển dữ liệu, hệ thống, hoặc nền tảng từ nơi này sang nơi khác — thường với mục tiêu **nâng cấp, tối ưu, hoặc thay đổi công nghệ**.

---

## 🎯 Mục đích chính của Migration

- **Áp dụng thay đổi cấu trúc:** Tạo bảng mới, thêm/xóa/cập nhật cột, tạo/chỉnh sửa ràng buộc, index, v.v.  
- **Cập nhật dữ liệu:** Chuyển đổi giá trị dữ liệu cũ sang định dạng mới, di chuyển dữ liệu giữa các bảng.  
- **Đảm bảo tính nhất quán:** Đảm bảo rằng cơ sở dữ liệu của tất cả các môi trường (phát triển, kiểm thử, sản xuất) đều ở trạng thái mong muốn và đồng bộ với mã nguồn.  
- **Quản lý thay đổi:** Theo dõi lịch sử các thay đổi đã được áp dụng cho cơ sở dữ liệu.  

---

## ⚙️ Quá trình Migration điển hình

1. Nhà phát triển tạo một **file migration mới** mô tả các thay đổi cần thực hiện (ví dụ: thêm một cột mới).  
2. File migration này được **kiểm tra và commit** vào hệ thống quản lý phiên bản (như Git).  
3. Khi ứng dụng được triển khai (deploy) lên môi trường mới, **công cụ migration** sẽ kiểm tra xem file đó đã được áp dụng chưa.  
4. Nếu chưa, công cụ sẽ **thực thi các lệnh** trong file migration để thay đổi cơ sở dữ liệu.  
5. Công cụ **ghi lại rằng migration đó đã được áp dụng** (thường vào một bảng đặc biệt trong cơ sở dữ liệu).  

---

##  Code Example

Tạo migration mới:

```bash
php artisan make:migration create_books_table
Ví dụ file migration:

php
Sao chép mã
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('books', function (Blueprint $table) {
            $table->id();
            $table->timestamps();
            $table->string('bookID');
            $table->string('bookName');
            $table->string('NXB');
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('books');
    }
};
```
# User Story 9: ORM
ORM (Object-Relational Mapping) là kỹ thuật trong lập trình dùng để thao tác với cơ sở dữ liệu quan hệ bằng cách sử dụng đối tượng hướng đối tượng (OOP), thay vì viết trực tiếp các câu lệnh SQL.

 Mục tiêu chính của ORM
Giảm thiểu việc viết SQL thủ công: Thay vì viết các truy vấn INSERT, SELECT, UPDATE, DELETE bằng SQL, lập trình viên thao tác qua đối tượng và phương thức.

Kết nối liền mạch giữa code và database: ORM đóng vai trò cầu nối giữa thế giới đối tượng (classes, objects) và thế giới quan hệ (tables, rows, columns).

Tăng năng suất phát triển: Tập trung vào logic ứng dụng, không cần lo chi tiết cú pháp SQL.

Tăng tính nhất quán và bảo trì: Dễ dàng đồng bộ hóa giữa code và database khi thay đổi cấu trúc.

Dễ dàng di chuyển giữa các DBMS: ORM xử lý sự khác biệt giữa MySQL, PostgreSQL, SQLite, SQL Server, ...

 Cách ORM hoạt động
Định nghĩa Model:

Lập trình viên tạo các class (model) tương ứng với bảng trong CSDL.

Các thuộc tính (properties) của class tương ứng với cột trong bảng.

Một object (instance) tương ứng với một hàng (row).

Tạo ánh xạ (Mapping):

ORM ánh xạ tự động giữa class ↔ bảng, thuộc tính ↔ cột.

Thao tác đối tượng:

ORM dịch các hành động trong code sang câu lệnh SQL tương ứng:

Tạo đối tượng mới → INSERT

Lấy đối tượng dựa trên ID → SELECT

Cập nhật giá trị → UPDATE

Xóa đối tượng → DELETE

 Thực hiện
Bước 1: key:generate
Mục đích: Tạo khóa bí mật (secret key) cho ứng dụng Laravel, dùng cho cookie, token, v.v.

Cách thực hiện:

bash
Sao chép mã
```
php artisan key:generate
```
Kết quả: Sinh khóa ngẫu nhiên và thêm vào biến APP_KEY trong file .env.

Bước 2: migrate
Mục đích: Áp dụng các file migration để tạo hoặc thay đổi cấu trúc bảng trong cơ sở dữ liệu.

Cách thực hiện:

bash
Sao chép mã
```
php artisan migrate
```
Bước 3: db:seed
Mục đích: Chạy các file Seeder để chèn dữ liệu mẫu hoặc dữ liệu khởi tạo vào CSDL.

Cách thực hiện:

bash
Sao chép mã
```
php artisan db:seed
```
📜 Tóm tắt lệnh
bash
Sao chép mã
# 1. Tạo/Thiết lập khóa ứng dụng
php artisan key:generate

# 2. Áp dụng các file migration để tạo cấu trúc CSDL
php artisan migrate

# 3. Chạy các file Seeder để thêm dữ liệu mẫu

```
php artisan db:seed
```

# Hoặc chạy một Seeder cụ thể

```
php artisan db:seed --class=NameOfYourSeeder
```

Review
Read Controller Example
php
Sao chép mã
public function book(){
    // Read in CRUD
    $books = Book::all();

    return view('books', compact('books'));
}
View Example
html
Sao chép mã
<div>
    {{ $books }}
    <p>===========================================</p>

    @foreach($books as $book)
        <div class="row">
            {{$book->bookID}}
        </div>
        <div class="row">
            {{$book->bookName}}
        </div>
        <div class="row">
            {{$book->NXB}}
        </div>
    @endforeach
</div>