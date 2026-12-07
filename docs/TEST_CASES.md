# HỒ SƠ ĐẶC TẢ KỊCH BẢN KIỂM THỬ BACK-END & TESTNG (TEST CASES)
### Dự án: TiTanGEAR E-Commerce System
> **Sinh viên thực hiện:** Phạm Minh Tu – **MSSV:** TV00386 – **Lớp:** SD21307

---

## 0. CHIẾN LƯỢC TEST & TRUY VẾT 2 CHIỀU (TRACEABILITY)

1. **Phạm vi kiểm thử Back-End (BE – JUnit 5):** Tập trung hoàn toàn vào **tầng Service (Business Logic & Data Validation)** trong `src/test/java/com/poly/sof309/services/` (`AuthServiceTest`, `ProductServiceTest`, `CartServiceTest`), cô lập CSDL bằng Mockito + danh sách giả lập và kiểm chứng trực tiếp bằng **Value cụ thể**.
2. **Hai mục tiêu của bộ Test Suite Back-End (30 ca JUnit 5):**
   * **Smoke Test Suite (`@Tag("smoke")` – 11 ca):** Các luồng nghiệp vụ sống còn (3 ca Auth + 4 ca Product + 4 ca Cart).
   * **Regression Test Suite (`@Tag("regression")` – 19 ca):** Các ca biên (`@ParameterizedTest` + `@CsvSource`), dữ liệu sai, trùng lặp, ngoại lệ nghiệp vụ `LoiNghiepVu` (10 ca Auth + 5 ca Product + 4 ca Cart).
3. **Truy vết 2 chiều với TestNG (`testng.xml` – Y4):** Mỗi Test Case ghi rõ phục vụ cho `Class.method()` nào và kết quả thực tế trả ra từ code (ngược lại trên mỗi hàm test cũng gắn mã `TC_...`).

---

## 1. SMOKE TEST SUITE BACK-END (`@Tag("smoke")` – 11 ca JUnit 5)

| Test Case ID | Hàm Automation thực thi (`Class.method`) | Mô tả ca kiểm thử BE | Dữ liệu đầu vào cụ thể (Value) | Kết quả mong đợi & Trả ra từ Code (Actual) | Trạng thái |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **TC_SMOKE_REG_01** | `AuthServiceTest.testDangKyThanhCong` | Đăng ký thành công với thông tin hợp lệ | `fullName = "Phạm Minh Tu"`, `email = "minhtu.new@titangear.vn"`, `phone = "0912345678"`, `passwordHash = "Titan@123"` | Code trả về `User` khác `null`, `role = "CUSTOMER"`, `isActive = true`; `findByEmail` đối chiếu khớp 100% | **PASS** |
| **TC_SMOKE_LOGIN_01** | `AuthServiceTest.testDangNhapThanhCong` | Đăng nhập thành công với tài khoản Admin | `email = "admin@titangear.vn"`, `rawPassword = "Admin@123"` | Code trả về `User` khác `null`, `fullName = "Admin TiTanGEAR"`, `role = "ADMIN"`, `isActive = true` | **PASS** |
| **TC_SMOKE_FLOW_01** | `AuthServiceTest.testDangKyRoiDangNhapNgay` | Luồng liên hoàn: Đăng ký xong $\rightarrow$ lấy ngược $\rightarrow$ đăng nhập ngay | `fullName = "Nguyễn Văn An"`, `email = "vanan@titangear.vn"`, `phone = "0987654321"`, `passwordHash = "Gear@2026"` | `register` tạo `User`, `findByEmail` tìm thấy, `login` trả về đúng `User.getId()` khớp 100% | **PASS** |
| **TC_SMOKE_PROD_01** | `ProductServiceTest.testThemSanPhamThanhCong` | Thêm mới sản phẩm hợp lệ xuống Service | `name = "Tai nghe HyperX Cloud III"`, `price = 2490000`, `stockQuantity = 10` | Code trả về `Product` khác `null`, `isActive = true`, `findById` khớp giá & tồn kho | **PASS** |
| **TC_SMOKE_PROD_02** | `ProductServiceTest.testLayDanhSachSanPhamDangBan` | Lấy danh sách sản phẩm đang bán | `dsSanPham` có 2 SP mẫu (`id = 1, 2`) | `getAllProducts()` trả về `List` kích thước `2`, phần tử đầu là `"Chuột ATK F1 Ultimate"` | **PASS** |
| **TC_SMOKE_PROD_03** | `ProductServiceTest.testCapNhatGiaSanPhamVaGhiLog` | Cập nhật giá SP #1 & ghi AuditLog đổi giá | `id = 1`, `price = 1750000` (cũ `1850000`) | `findById(1)` cập nhật giá `1750000` và gọi `auditLogService.ghi("SUA_GIA", ...)` | **PASS** |
| **TC_SMOKE_PROD_04** | `ProductServiceTest.testXoaMemSanPhamThanhCong` | Xóa mềm sản phẩm theo ID | `id = 2` (`"Bàn phím cơ ATK RS6 Air"`) | `findById(2)` trả `isActive = false`, `getAllProducts().size()` còn `1` | **PASS** |
| **TC_SMOKE_CART_01** | `CartServiceTest.testThemVaoGioThanhCong` | Thêm sản phẩm vào giỏ hàng | `userId = 1`, `productId = 1`, `quantity = 2`, `variantId = null` | `getCart(1)` trả về `1` dòng sản phẩm #1 với `quantity = 2` | **PASS** |
| **TC_SMOKE_CART_02** | `CartServiceTest.testThemTrungSanPhamCongDonSoLuong` | Thêm trùng sản phẩm $\rightarrow$ tự cộng dồn | Lần 1: `qty = 2`; Lần 2: `qty = 3` | `getCart(1)` vẫn có `1` dòng, `quantity` cộng dồn thành `5` | **PASS** |
| **TC_SMOKE_CART_03** | `CartServiceTest.testCapNhatSoLuongTrongGio` | Cập nhật số lượng sản phẩm trong giỏ | `userId = 1`, `productId = 1`, `2` $\rightarrow$ `4` | `getCart(1).get(0).getQuantity()` trả về `4` | **PASS** |
| **TC_SMOKE_CART_04** | `CartServiceTest.testXoaSanPhamKhoiGio` | Xóa sản phẩm khỏi giỏ hàng | `userId = 1`, `productId = 1`, `quantity = 2` | `removeItem` xóa khỏi `dsGioHang`, `getCart(1).isEmpty()` trả `true` | **PASS** |

---

## 2. REGRESSION TEST SUITE BACK-END (`@Tag("regression")` – 19 ca JUnit 5)

| Test Case ID | Hàm Automation thực thi (`Class.method`) | Mô tả ca kiểm thử biên & ngoại lệ | Dữ liệu đầu vào cụ thể (Value) | Ngoại lệ & Thông điệp thực tế từ Code (Actual) | Trạng thái |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **TC_REG_DUP_01** | `AuthServiceTest.testDangKyTrungEmail` | Đăng ký thất bại do trùng email | `email = "admin@titangear.vn"`, `passwordHash = "Titan@123"` | Code ném `LoiNghiepVu`: `"Email đã được sử dụng!"`, `dsUser.size() == 2` | **PASS** |
| **TC_REG_VAL_01a** | `AuthServiceTest.testDangKyDuLieuBienKhongHopLe` | Bỏ trống họ và tên (`@CsvSource`) | `fullName = ""`, `email = "hople@titangear.vn"`, `phone = "0912345678"`, `password = "Titan@123"` | Code ném `LoiNghiepVu`: `"Vui lòng nhập họ và tên!"` *(bắt cả lỗi gõ sai chính tả nếu dev gõ nhầm)* | **PASS** |
| **TC_REG_VAL_01b** | `AuthServiceTest.testDangKyDuLieuBienKhongHopLe` | Họ tên `< 2` ký tự (`@CsvSource`) | `fullName = "A"` | Code ném `LoiNghiepVu`: `"Họ tên phải có ít nhất 2 ký tự!"` | **PASS** |
| **TC_REG_VAL_01c** | `AuthServiceTest.testDangKyDuLieuBienKhongHopLe` | Email sai định dạng (`@CsvSource`) | `email = "khong_co_acong.vn"` | Code ném `LoiNghiepVu`: `"Email không hợp lệ!"` | **PASS** |
| **TC_REG_VAL_01d** | `AuthServiceTest.testDangKyDuLieuBienKhongHopLe` | SĐT không đủ 10 chữ số (`@CsvSource`) | `phone = "091234567"` | Code ném `LoiNghiepVu`: `"Số điện thoại phải đúng 10 chữ số!"` | **PASS** |
| **TC_REG_VAL_01e** | `AuthServiceTest.testDangKyDuLieuBienKhongHopLe` | Mật khẩu `< 6` ký tự (`@CsvSource`) | `password = "12345"` | Code ném `LoiNghiepVu`: `"Mật khẩu phải có ít nhất 6 ký tự!"` | **PASS** |
| **TC_LOGIN_FAIL_01** | `AuthServiceTest.testDangNhapSaiMatKhau` | Đăng nhập sai mật khẩu | `email = "admin@titangear.vn"`, `rawPassword = "SaiMatKhau@999"` | Code ném `LoiNghiepVu`: `"Email hoặc mật khẩu không đúng!"` | **PASS** |
| **TC_LOGIN_FAIL_02** | `AuthServiceTest.testDangNhapTaiKhoanBiKhoa` | Đăng nhập tài khoản bị khóa | `email = "locked@titangear.vn"`, `rawPassword = "Locked@123"` | Code ném `LoiNghiepVu`: `"Tài khoản của bạn đã bị khóa!"` | **PASS** |
| **TC_LOGIN_FAIL_03** | `AuthServiceTest.testDangNhapBoTrongTruong` | Bỏ trống email hoặc mật khẩu (`@CsvSource`) | 1) `email = ""`, `pass = "Admin@123"`<br>2) `email = "admin@titangear.vn"`, `pass = ""` | 1) `"Vui lòng nhập email!"`<br>2) `"Vui lòng nhập mật khẩu!"` | **PASS** |
| **TC_REG_PROD_01a–d** | `ProductServiceTest.testThemSanPhamDuLieuBienKhongHopLe` | 4 ca biên thêm sản phẩm (`@CsvSource`) | `name = ""`; `price = 0`; `price = -50000`; `stockQuantity = -5` | Ném `LoiNghiepVu` tương ứng (`"Tên sản phẩm..."`, `"Giá sản phẩm phải lớn hơn 0!"`, `"Số lượng tồn kho không được âm!"`) | **PASS** |
| **TC_REG_PROD_02** | `ProductServiceTest.testCapNhatSanPhamKhongTonTai` | Cập nhật sản phẩm ID không tồn tại | `id = 999`, `price = 1000000` | Ném `RuntimeException`: `"Không tìm thấy sản phẩm #999"` | **PASS** |
| **TC_REG_CART_01a–b** | `CartServiceTest.testThemSoLuongKhongHopLe` | Thêm số lượng `<= 0` (`@CsvSource`) | `quantity = 0`, `quantity = -3` | Ném `LoiNghiepVu`: `"Số lượng phải lớn hơn 0."`, `dsGioHang` vẫn trống | **PASS** |
| **TC_REG_CART_02** | `CartServiceTest.testThemVuotGioiHanToiDa` | Thêm vượt giới hạn tối đa (`10`/đơn) | `userId = 1`, `productId = 1`, `quantity = 11` | Ném `LoiNghiepVu`: `"Bạn chỉ được mua tối đa 10 sản phẩm này trong 1 đơn hàng."` | **PASS** |
| **TC_REG_CART_03** | `CartServiceTest.testThemSanPhamNgungBan` | Thêm sản phẩm ngừng bán | `userId = 1`, `productId = 99` (`isActive = false`), `quantity = 1` | Ném `IllegalArgumentException`: `"Sản phẩm không tồn tại hoặc đã ngừng bán."` | **PASS** |

---

## 3. TESTNG FRAMEWORK SUITE (`testng.xml` & `testng-ui.xml` – Tuần 4 Y4)

| Test Case ID | Hàm TestNG (`Class.method`) & Group | Kỹ thuật TestNG áp dụng | Dữ liệu đầu vào cụ thể (Value) | Kết quả trả ra từ Code (Actual) | Trạng thái |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **TC_NG_LOGIN_01** | `AuthDataDrivenTestNG.testDangNhapNhieuTaiKhoan`<br>*(`testng.xml`, group `smoke`)* | `@DataProvider("loginAccounts")` | 4 bộ: `admin@titangear.vn / Admin@123`; `SaiMatKhau@999`; `locked@titangear.vn`; `khongtontai@titangear.vn` | Đúng trả về `User(ADMIN)`, sai ném đúng từng thông báo `LoiNghiepVu` (4/4) | **PASS** |
| **TC_NG_REG_01** | `AuthDataDrivenTestNG.testDangKyTaiKhoanMoi`<br>*(`testng.xml`, group `smoke`)* | `Assert.assertNotNull` & `findByEmail` | `fullName = "Nguyễn Văn An"`, `email = "vanan.testng@titangear.vn"`, `phone = "0987654321"`, `pass = "Gear@2026"` | Trả về `User` khác `null`, `role = "CUSTOMER"`, đối chiếu khớp danh sách | **PASS** |
| **TC_NG_FLOW_01** | `AuthDataDrivenTestNG.testDangNhapTaiKhoanVuaDangKy`<br>*(`testng.xml`, group `regression`)* | `dependsOnMethods = {"testDangKyTaiKhoanMoi"}` | `email = "vanan.testng@titangear.vn"`, `rawPassword = "Gear@2026"` | Chỉ chạy sau `TC_NG_REG_01`, `login` trả về đúng `User` vừa đăng ký | **PASS** |
| **TC_NG_DUP_01** | `AuthDataDrivenTestNG.testDangKyTrungEmailBiChan`<br>*(`testng.xml`, group `regression`)* | `dependsOnMethods = {"testDangKyTaiKhoanMoi"}` | `email = "vanan.testng@titangear.vn"` | Ném `LoiNghiepVu`: `"Email đã được sử dụng!"` | **PASS** |
| **TC_NG_UI_DEMO_01** | `SeleniumLoginTestNG.testChupAnhManHinhKhiFailDemo`<br>*(`testng-ui.xml`, group `screenshot-demo`)* | `Selenium POM` + `TestListener (ITestListener)` | `email = "admin@titangear.vn"`, `password = "SaiMatKhau@999"` | Chủ động FAIL để `TestListener.onTestFailure` chụp ảnh lưu vào `screenshots/*.png` | **DEMO FAIL + CAPTURED** |

---

## 4. CÁCH CHẠY TỪNG SUITE & KIỂM CHỨNG BẮT BUG

### Lệnh chạy nhanh:
* **Smoke Suite BE (11 ca):** `mvn test "-Dgroups=smoke"`
* **Regression Suite BE (19 ca):** `mvn test "-Dgroups=regression"`
* **Toàn bộ JUnit 5 (Y3):** `mvn test`
* **TestNG Suite (Y4 – `testng.xml`, 7 ca):** `mvn test -Ptestng`
* **TestNG Smoke (`-Dgroups=smoke`, 5 ca):** `mvn test -Ptestng "-Dgroups=smoke"`

### Minh chứng kiểm thử bắt Bug thực tế (Mutation Check):
1. **Pha 1 (Pass 100%):** Cả 3 lớp Service BE đạt **30/30 PASS** và TestNG `testng.xml` đạt **7/7 PASS**.
2. **Pha 2 (Cố tình cài bug gõ nhầm vào dòng 37 `UserService.java`):** Sửa `"Vui lòng nhập họ và tên!"` $\rightarrow$ `"Vui lohng nhập họ và tên."` $\rightarrow$ `mvn test "-Dtest=AuthServiceTest"` báo **FAIL** tại `TC_REG_VAL_01a`: `expected: <Vui lòng nhập họ và tên!> but was: <Vui lohng nhập họ và tên.>`.
3. **Pha 3 (Fix bug & chạy lại):** Sửa lại chuỗi chuẩn $\rightarrow$ toàn bộ **100% PASS (`BUILD SUCCESS`)**.
