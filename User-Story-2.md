## Laravel framework Web (repo Project)
* Trong User Story 1, ta đã học:

* Cú pháp PHP:

* PHP

* php echo "Xin chào";
* Cấu trúc điều khiển: if, for, foreach…

* Hàm: có thể return hoặc không trả về gì (void).

* Vai trò PHP: xử lý logic, tương tác CSDL, quản lý session, tạo API.

* Khi áp dụng vào Project Laravel (web bán điện thoại & laptop):

* Cú pháp PHP → thay bằng Blade Template:

* Blade

* {{ $product->name }}
* (tương đương với php echo $product->name;)

* Cấu trúc điều khiển → trong Blade:

* Blade

* @foreach($products as $product)

* {{ $product->name }} - {{ number_format($product->price) }} VND

* @endforeach
* Hàm → chính là các method trong Controller:

* PHP

* public function index() {

* $products = Product::all();

* return view('products.index', compact('products'));

* }
* Vai trò PHP trong web → Laravel tổ chức thành MVC:

* Model: Product, User, Order.

* Controller: ProductController, CartController.

**View: Blade templates (products/index.blade.php).

* Ghép nối kiến thức của User Story 1 với minh họa cụ thể từ Project vừa tạo
* Bước 1: Tạo route trong routes/web.php

* PHP

* Route::get('/products', [ProductController::class, 'index']);
* Bước 2: Tạo Controller

* PHP

* <?php

* namespace App\Http\Controllers;

* use App\Models\Product;

* class ProductController extends Controller

* {

* public function index() {

* $products = Product::all(); // Lấy dữ liệu từ DB

* return view('products.index', compact('products'));

* }

* }
* Bước 3: Tạo View với Blade

* HTML

* <title>Danh sách sản phẩm</title>

* <h1>Điện thoại & Laptop</h1>

* @foreach($products as $product)

* {{ $product->name }} - {{ number_format($product->price) }} VND

* @endforeach
* Phân tích Project Framework
* Laravel tổ chức project thành 3 phần chính:

* Model (M)

* Đại diện cho dữ liệu, ánh xạ tới bảng trong DB.

* Ví dụ: Product quản lý bảng products.

* Eloquent ORM giúp thao tác dữ liệu ngắn gọn:

* PHP

* $products = Product::all();
* View (V)

* Hiển thị giao diện cho người dùng.

* Dùng Blade Template: dễ nhúng biến, viết cấu trúc điều khiển.

* Ví dụ:

* Blade

* {{ $product->name }}
* Controller (C)

* Xử lý request, gọi Model lấy dữ liệu, trả về View.

* Ví dụ:

* PHP

* public function index() {

* $products = Product::all();

* return view('products.index', compact('products'));

* }