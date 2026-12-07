# MINH CHỨNG SỬ DỤNG AI: CODE REVIEW & TỐI ƯU MÃ NGUỒN TEST (TUẦN 6 – Y6)
> **Minh họa nội dung:** Nhờ AI rà soát mã nguồn kiểm thử JUnit 5, TestNG, Selenium POM và tài liệu `TEST_CASES.md` trước khi đóng gói bảo vệ

* **Sinh viên thực hiện:** Phạm Minh Tu – **MSSV:** TV00386 – **Lớp:** SD21307
* **Ngày thực hiện:** 07/12/2026

---

## 1. Ngữ cảnh & Mục tiêu
Trước khi chốt bài nộp Tuần 6 và bước vào Tuần 7 bảo vệ Assignment, gửi toàn bộ các class test (`services/`, `controllers/`, `ui/pages/`, `ui/tests/`, `ui/listeners/`) và `docs/TEST_CASES.md` cho AI review để phát hiện code thừa, locator thiếu tối ưu hoặc thiếu liên kết truy vết giữa tài liệu và code.

---

## 2. Câu lệnh gửi cho AI (Prompt Code Review)
```text
Hãy review toàn bộ mã nguồn test của dự án TiTanGEAR (JUnit 5 BE Services, Selenium POM Pages,
TestNG classes và docs/TEST_CASES.md) theo các tiêu chí:
1. Kiểm tra biến thừa, import thừa hoặc Page Object chưa được sử dụng.
2. Kiểm tra xem trong Selenium POM có chỗ nào dùng Thread.sleep() không (phải dùng WebDriverWait).
3. Kiểm tra tính truy vết 2 chiều giữa docs/TEST_CASES.md và tên hàm trong JUnit 5 / TestNG.
4. Giữ code ngắn gọn, dễ hiểu đúng trình độ sinh viên.
```

---

## 3. Các điểm AI phát hiện & Sinh viên đã tinh chỉnh (Human Refinement)

| STT | File phát hiện vấn đề | Vấn đề khi AI Review | Cách Sinh viên đã chỉnh sửa |
| :---: | :--- | :--- | :--- |
| **1** | `LoginPage.java` | Biến `private final WebDriver driver;` được lưu nhưng không dùng (vì mọi thao tác đều đi qua `WebDriverWait wait`). | Xóa biến `driver` thừa trong `LoginPage.java` cho đồng nhất với `RegisterPage.java` và `ProductPage.java`. |
| **2** | `SeleniumLoginTestNG.java` | Biến `registerPage` được khởi tạo trong `@BeforeMethod` nhưng chưa có ca test nào gọi tới. | Bổ sung ca test `testRegisterDuplicateEmailUi()` (`TC_NG_UI_REG_01`, `groups = {"ui", "regression"}`) sử dụng `registerPage.register(...)` & `getErrorMessage()`. |
| **3** | `AuthDataDrivenTestNG.java` & `TEST_CASES.md` | Thiếu mã truy vết 2 chiều giữa bảng đặc tả `TEST_CASES.md` và hàm test cụ thể trong code. | Bổ sung cột **Hàm Automation thực thi (`Class.method`)** + bảng **TestNG Suite** trong `TEST_CASES.md`, đồng thời gắn mã `TC_NG_...` vào thuộc tính `description` của các hàm `@Test` trong `AuthDataDrivenTestNG.java` & `SeleniumLoginTestNG.java`. |
| **4** | Toàn bộ `ui/pages/` & `services/` | Kiểm tra `Thread.sleep()` và độ chặt của assertion. | Xác nhận **0 lệnh `Thread.sleep()`** (100% dùng `WebDriverWait`), toàn bộ ca BE dùng `assertEquals` từng ký tự và đã vượt qua Mutation Check (`Vui lòng...` vs `Vui lohng...`). |

---

## 4. Kết quả sau Code Review (Sẵn sàng nộp Tuần 6 & Bảo vệ)
* **Hồ sơ `docs/ai-logs/`:** Đủ **6/6 file** minh chứng (`01` đến `06`).
* **JUnit 5 Suite (`mvn clean test`):** **114 tests run, 0 Failures, 0 Errors, 1 Skipped (`LoginTest` `@Disabled`)** — **`BUILD SUCCESS`**.
* **TestNG Suite (`mvn test -Ptestng`):** **7/7 PASS** (`0 Failures, 0 Errors`) — **`BUILD SUCCESS`**.
* **TestNG Smoke (`mvn test -Ptestng -Dgroups=smoke`):** **5/5 PASS** — **`BUILD SUCCESS`**.
