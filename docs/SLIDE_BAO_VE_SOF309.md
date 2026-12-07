# ĐỀ CƯƠNG SLIDE THUYẾT TRÌNH BẢO VỆ ASSIGNMENT SOF309
> **Môn học:** SOF309 – Kiểm thử Nâng cao cùng AI  
> **Đề tài:** Hệ thống Thương mại Điện tử Phụ kiện Gaming **TiTanGEAR**  
> **Sinh viên:** Phạm Minh Tu – **MSSV:** `TV00386` – **Lớp:** `SD21307`

---

### Slide 1: Thông tin Sinh viên & Giới thiệu Đề tài
- **Đề tài Web:** **TiTanGEAR E-Commerce System** (Java 21, Spring MVC 6.1, Hibernate 6.4, SQL Server).
- **Các module chính kiểm thử:**
  1. Xác thực người dùng (`UserService`: Đăng ký, Đăng nhập, phân quyền `ADMIN`/`CUSTOMER`, mã hóa BCrypt).
  2. Quản lý sản phẩm (`ProductService`: CRUD sản phẩm, AuditLog đổi giá, xóa mềm).
  3. Giỏ hàng (`CartService`: Thêm mới, cộng dồn số lượng, cập nhật, xóa, giới hạn tối đa `10`/đơn).

### Slide 2: Kiến trúc Kiểm thử Tự động (JUnit 5 + Selenium POM + TestNG + CI/CD)
- **Tầng Back-End Unit Test (Y3):** JUnit 5 + Mockito cô lập CSDL bằng `List` giả lập (`AuthServiceTest`, `ProductServiceTest`, `CartServiceTest`).
- **Tầng UI & Test Framework (Y4):** Selenium WebDriver 4.20 theo mô hình **Page Object Model (POM)** (`LoginPage`, `RegisterPage`, `ProductPage`, `DriverManager`) kết hợp **TestNG 7.10.2** (`@DataProvider`, `groups`, `dependsOnMethods`, `ITestListener`).
- **CI/CD (Y5):** GitHub Actions chạy tự động cả JUnit 5 & TestNG Headless trên Ubuntu, xuất Artifacts.

### Slide 3: Kế hoạch Kiểm thử & Truy vết 2 chiều (`TEST_PLAN.md` & `TEST_CASES.md`)
- Áp dụng **Phân vùng tương đương (EP)** và **Phân tích giá trị biên (BVA)** với **Value cụ thể** cho toàn bộ 30 ca Back-End + 5 ca TestNG.
- Phân tách rõ 2 mục tiêu Suite:
  - **Smoke Test Suite (`11` ca JUnit / `5` ca TestNG):** Các luồng sống còn phải chạy thông.
  - **Regression Test Suite (`19` ca JUnit / `2` ca TestNG):** Dữ liệu biên, trùng lặp, tài khoản khóa, giá `<= 0`, vượt tồn kho/giới hạn.
- **Truy vết 2 chiều:** Mỗi dòng trong `TEST_CASES.md` gắn với đúng tên hàm `Class.method()` và kết quả thực tế trả ra từ code.

### Slide 4: Kết quả Unit Test Back-End & Mutation Check (Y3)
- **Kết quả chạy:**
  - `AuthServiceTest`: **13/13 PASS** (`3` Smoke + `10` Regression).
  - `ProductServiceTest`: **9/9 PASS** (`4` Smoke + `5` Regression).
  - `CartServiceTest`: **8/8 PASS** (`4` Smoke + `4` Regression).
  - Toàn bộ dự án (`mvn clean test`): **114 tests run, 0 Failures, 0 Errors, 1 Skipped**.
- **Chứng minh Test không bị "xanh giả" (Mutation Check):** Cố tình cài lỗi gõ nhầm `"Vui lohng nhập họ và tên."` ở dòng 37 `UserService.java` $\rightarrow$ `TC_REG_VAL_01a` bắt **FAIL** chính xác từng ký tự $\rightarrow$ sửa lại $\rightarrow$ **PASS 100%**.

### Slide 5: TestNG Framework, Selenium POM & Chụp ảnh lỗi (Y4)
- **Tách riêng POM:** Locator thật theo JSP (`By.name("username")`, `By.cssSelector("button.btn-auth[type='submit']")`), 100% dùng `WebDriverWait` (không `Thread.sleep()`).
- **TestNG (`testng.xml`):**
  - `@DataProvider("loginAccounts")` chạy lặp 4 bộ tài khoản (`7/7 PASS`).
  - `dependsOnMethods = {"testDangKyTaiKhoanMoi"}` đảm bảo đăng nhập/chặn trùng chạy sau bước đăng ký.
  - `TestListener implements ITestListener` tự động chụp ảnh `.png` lưu vào `screenshots/` khi fail (`testChupAnhManHinhKhiFailDemo_20261128_010824.png`).

### Slide 6: Tự động hóa CI/CD với GitHub Actions (Y5)
- File `.github/workflows/test.yml` kích hoạt khi `push` / `pull_request` vào `main`.
- Chạy song song 2 bước kiểm chứng trên `ubuntu-latest` + JDK 21:
  1. `mvn clean test` (JUnit 5 Y3).
  2. `mvn test -Ptestng -Dgroups=smoke` với `CI=true` (Chrome `--headless=new` cho TestNG Y4).
- Upload `target/surefire-reports/` & `screenshots/` thành Artifact `test-execution-results`.

### Slide 7: Minh chứng làm việc cùng AI – Đủ 6/6 File (`docs/ai-logs/` – Y6)
- Đầy đủ 6 nhật ký theo chuẩn Prompt $\rightarrow$ Raw Output $\rightarrow$ Tinh chỉnh của SV:
  1. `01_test_design_ai.md` *(RAG sinh Test Plan & Test Case)*
  2. `02_junit_script_ai.md` *(Unit Test JUnit 5 & Mockito)*
  3. `03_selenium_pom_ai.md` *(Selenium POM & TestNG)*
  4. `04_debug_logs_ai.md` *(Debug `NoSuchDriverException`, tách Maven profile `junit5`/`testng`)*
  5. `05_github_actions_ai.md` *(Workflow CI/CD + Artifacts)*
  6. `06_code_review_ai.md` *(Code Review: xóa biến thừa `driver` ở `LoginPage`, dùng `registerPage`, gắn mã truy vết 2 chiều)*
- **Điểm tự tay sửa lỗi của AI:** Sửa `Exception.class` thành `LoiNghiepVu.class`; tách provider Surefire thành 2 profile để JUnit 5 và TestNG không chạy đè nhau; chuyển `EdgeDriver` lỗi endpoint sang `ChromeDriver` (Chrome for Testing).

### Slide 8: Tổng kết & Chuẩn bị Vấn đáp (Tuần 7)
- **Demo trực tiếp:**
  1. Chạy Task `Test: Tat ca Backend ServiceTest (BE - 30 ca)` & `TestNG: Chay testng.xml (-Ptestng)`.
  2. Demo cài bug dòng 37 `UserService.java` $\rightarrow$ Fail $\rightarrow$ `Ctrl + Z` $\rightarrow$ Pass.
  3. Mở tab **GitHub Actions** & ảnh chụp lỗi trong `screenshots/`.
- **Repo GitHub:** `https://github.com/mtuz5709-bit/SOF309_SD21307_TV00386_PHAMMINHTU`
