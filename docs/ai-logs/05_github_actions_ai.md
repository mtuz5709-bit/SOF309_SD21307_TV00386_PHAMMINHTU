# MINH CHỨNG SỬ DỤNG AI: THIẾT LẬP CI/CD VỚI GITHUB ACTIONS (TUẦN 5 – Y5 & Y6)
> **Minh họa nội dung:** Tự động hóa chạy JUnit 5 (Y3) + TestNG Smoke (Y4) với Chrome Headless trên Ubuntu và upload báo cáo Artifacts

* **Sinh viên thực hiện:** Phạm Minh Tu – **MSSV:** TV00386 – **Lớp:** SD21307
* **Ngày thực hiện:** 07/12/2026

---

## 1. Ngữ cảnh & Mục tiêu
Cấu hình file workflow `.github/workflows/test.yml` để mỗi lần `push` hoặc `pull_request` vào nhánh `main`, GitHub Actions tự động:
1. Biên dịch dự án với **JDK 21 (Temurin)** và cache thư viện Maven.
2. Chạy toàn bộ **JUnit 5 Unit Tests (Y3)** bằng lệnh `mvn clean test`.
3. Chạy bộ **TestNG Smoke Suite (Y4)** bằng lệnh `mvn test -Ptestng -Dgroups=smoke` ở môi trường CI Headless (`CI=true`).
4. Đóng gói báo cáo `target/surefire-reports/` và thư mục `screenshots/` tải lên tab **Artifacts** (`if: always()`).

---

## 2. Câu lệnh gửi cho AI (Prompt)
```text
Hãy viết file .github/workflows/test.yml cho dự án Maven Java 21 (TiTanGEAR) thỏa mãn Tuần 5 SOF309:
- Kích hoạt khi push / pull_request vào main, master và cho phép chạy tay workflow_dispatch.
- Thiết lập JDK 21 temurin kèm cache maven.
- Chạy cả JUnit 5 (mvn clean test) và TestNG Smoke Suite (mvn test -Ptestng -Dgroups=smoke) với biến CI=true.
- Luôn upload target/surefire-reports/ và screenshots/ thành artifact tên test-execution-results.
```

---

## 3. File `.github/workflows/test.yml` hoàn thiện
```yaml
name: CI Automation Test

on:
  push:
    branches: [ main, master ]
  pull_request:
    branches: [ main, master ]
  workflow_dispatch:

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout Code
      uses: actions/checkout@v4

    - name: Set up JDK 21
      uses: actions/setup-java@v4
      with:
        java-version: '21'
        distribution: 'temurin'
        cache: maven

    - name: Run JUnit 5 Unit Tests (Y3)
      run: mvn clean test

    - name: Run TestNG Smoke Suite (Y4)
      env:
        CI: 'true'
      run: mvn test -Ptestng -Dgroups=smoke

    - name: Upload Test Report & Screenshots
      if: always()
      uses: actions/upload-artifact@v4
      with:
        name: test-execution-results
        path: |
          target/surefire-reports/
          screenshots/
```

---

## 4. Tinh chỉnh của Sinh viên & Kết quả
* AI bản đầu mới chỉ chạy `mvn clean test` (bỏ sót bộ TestNG Tuần 4) và chỉ upload `target/surefire-reports/`. Sinh viên đã bổ sung thêm bước `Run TestNG Smoke Suite (Y4)` với biến môi trường `CI: 'true'` và gộp cả thư mục `screenshots/` vào artifact `test-execution-results` đúng theo hướng dẫn Tuần 5.
* Kiểm chứng tương đương trên local trước khi push: `mvn clean test` (**114 tests, 0 Fail, 0 Error, 1 Skipped**) và `mvn test -Ptestng "-Dgroups=smoke"` (**5/5 PASS**).
