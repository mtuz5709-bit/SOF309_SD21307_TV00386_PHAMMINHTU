# MINH CHỨNG SỬ DỤNG AI: PHÂN TÍCH STACK TRACE & DEBUG LỖI (TUẦN 5 – Y6)
> **Minh họa nội dung:** Gửi log lỗi thực tế cho AI phân tích nguyên nhân gốc (Root Cause) và xác minh sau khi sửa lỗi

* **Sinh viên thực hiện:** Phạm Minh Tu – **MSSV:** TV00386 – **Lớp:** SD21307
* **Ngày thực hiện:** 07/12/2026

---

## 1. Ngữ cảnh & Các lỗi thực tế gặp phải khi chạy Test Automation
Trong quá trình nâng cấp sang **TestNG + Selenium 4.20.0** ở Tuần 4 và cấu hình CI/CD ở Tuần 5, dự án gặp 3 lỗi thực tế từ môi trường Windows và Maven Surefire:

### Lỗi 1: `NoSuchDriverException` khi Selenium Manager gọi URL của EdgeDriver
```text
org.openqa.selenium.remote.NoSuchDriverException:
Unable to obtain: msedgedriver, error Command failed with code: 65, executed: [--browser, MicrosoftEdge, ...]
error sending request for url (https://msedgedriver.azureedge.net/LATEST_RELEASE_158_WINDOWS)
```

### Lỗi 2: Xung đột Provider giữa JUnit 5 và TestNG trong Maven Surefire
```text
[INFO] Using configured provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] Using configured provider org.apache.maven.surefire.testng.TestNGProvider
```
Khi chạy `mvn test -Ptestng -Dgroups=smoke`, Surefire chạy cả 2 provider dẫn đến gộp nhầm 11 ca JUnit 5 + 5 ca TestNG.

### Lỗi 3: Maven báo `Unknown lifecycle phase ".xml"` trong PowerShell
```text
[ERROR] Unknown lifecycle phase ".xml". You must specify a valid lifecycle phase...
```

---

## 2. Câu lệnh gửi cho AI (Prompt Debug)
```text
Khi chạy lệnh:
mvn test -Ptestng -DsuiteXmlFile=testng-ui.xml -Dgroups=screenshot-demo -Dheadless=true
tôi gặp 3 lỗi trên (NoSuchDriverException với msedgedriver.azureedge.net,
Surefire nạp đồng thời cả JUnitPlatformProvider và TestNGProvider, và lỗi phase ".xml" trong PowerShell).
Hãy giải thích nguyên nhân gốc và đề xuất cách sửa gọn nhất mà không làm hỏng bộ JUnit 5 cũ.
```

---

## 3. Phân tích của AI & Cách Sinh viên sửa triệt để
1. **Với `NoSuchDriverException`:**
   - **Nguyên nhân:** Endpoint `msedgedriver.azureedge.net` không phản hồi cho phiên bản Edge 158 trên Selenium 4.20.0, trong khi endpoint **Chrome for Testing** (`googlechromelabs.github.io`) hoạt động ổn định.
   - **Cách sửa trong [DriverManager.java](../../src/test/java/com/poly/sof309/ui/pages/DriverManager.java):** Chuyển sang dùng thuần `ChromeDriver` (Selenium Manager tự tải Chrome for Testing & ChromeDriver tương thích) kèm cờ `--headless=new --no-sandbox --disable-dev-shm-usage`.
2. **Với xung đột Surefire Provider:**
   - **Nguyên nhân:** `surefire-junit-platform` khai báo trực tiếp trong `<build><plugins>` sẽ bị gộp chung với `surefire-testng` của `<profile>testng</profile>`.
   - **Cách sửa trong [pom.xml](../../pom.xml):** Tách `surefire-junit-platform` vào profile `junit5` (`<activeByDefault>true</activeByDefault>`). Khi chạy `mvn test` mặc định chỉ chạy JUnit 5; khi truyền `-Ptestng` Maven tự tắt `junit5` và chỉ dùng `TestNGProvider`.
3. **Với lỗi `Unknown lifecycle phase ".xml"`:**
   - **Nguyên nhân:** Windows PowerShell tách đối số chứa dấu chấm `-DsuiteXmlFile=testng-ui.xml` thành hai token.
   - **Cách sửa:** Bọc tham số trong dấu ngoặc kép `"-DsuiteXmlFile=testng-ui.xml"` trong lệnh và `.vscode/tasks.json`.

---

## 4. Kết quả kiểm chứng sau khi sửa lỗi
* Chạy `mvn test -Ptestng "-DsuiteXmlFile=testng-ui.xml" "-Dgroups=screenshot-demo" "-Dheadless=true"`:
  * Trình duyệt Chrome Headless khởi chạy thành công, điền form và `TestListener` chụp thành công ảnh lỗi `screenshots/testChupAnhManHinhKhiFailDemo_20261128_010824.png` (`12,223 bytes`).
* Chạy `mvn test -Ptestng`: **7/7 PASS (`BUILD SUCCESS`)** chỉ qua `TestNGProvider`.
* Chạy `mvn test`: **114 tests run, 0 Failures, 0 Errors, 1 Skipped (`LoginTest` `@Disabled`)** chỉ qua `JUnitPlatformProvider`.
