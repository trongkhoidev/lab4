# BÁO CÁO LAB 4: Cấu hình CI/CD Pipeline với GitHub Actions

## PHẦN A – MINH CHỨNG BẮT BUỘC
(Sinh viên thực hiện và chụp ảnh màn hình chèn vào phần dưới đây)

### 1. Unit Test Local
**Hướng dẫn chụp:** 
Mở Terminal, chạy `python -m unittest test_main.py`. Chụp màn hình cho thấy dòng chữ "Ran 2 tests" và "OK".

`<chèn ảnh chạy test local ra chữ OK vào đây>`

### 2. Cấu trúc Pipeline
**Hướng dẫn chụp:** 
Chụp ảnh cây thư mục trong VS Code hiển thị rõ các file `.github/workflows/python-ci.yml`.

`<chèn ảnh cấu trúc thư mục vào đây>`

### 3. Nội dung YAML
**Hướng dẫn chụp:** 
Mở file `python-ci.yml` và chụp màn hình toàn bộ đoạn mã cấu hình YAML bên trong.

`<chèn ảnh nội dung file yml vào đây>`

### 4. Pipeline chạy thành công
**Hướng dẫn chụp:** 
Chụp tab **Actions** trên GitHub, hiển thị một workflow (dấu tích xanh) đã được chạy thành công trên máy ảo.

`<chèn ảnh workflow chạy thành công vào đây>`

### 5. Pipeline FAIL
**Hướng dẫn chụp:** 
Chụp Pull Request của Dev A sau khi cố tình làm sai code. Màn hình phải hiện dòng "All checks have failed" và vòng tròn đỏ/chữ X đỏ của GitHub Actions.

`<chèn ảnh Pull request bị Fail vào đây>`

### 6. Nhật ký lỗi (Logs)
**Hướng dẫn chụp:** 
Chụp màn hình chi tiết lỗi (Details) khi nhấn vào dấu X đỏ. Có dòng báo `AssertionError: 2.45 != 2.8`

`<chèn ảnh nhật ký lỗi vào đây>`

### 7. Sửa lỗi
**Hướng dẫn chụp:** 
Chụp màn hình commit của Dev A sau khi đã sửa lại công thức hệ số 4 đúng chuẩn trên VS Code.

`<chèn ảnh commit sửa lỗi vào đây>`

### 8. Pipeline PASS
**Hướng dẫn chụp:** 
Chụp lại trang Pull Request, hệ thống chuyển sang dấu tích xanh lá cây với dòng chữ "All checks have passed".

`<chèn ảnh Pull Request chuyển màu xanh PASS vào đây>`

### 9. Merge thành công
**Hướng dẫn chụp:** 
Chụp ảnh PR đã được Reviewer nhấn Merge thành công (có màu tím).

`<chèn ảnh PR đã Merge vào đây>`

---

## PHẦN B – CÂU HỎI THU HOẠCH

**1. CI là gì?**
CI (Continuous Integration - Tích hợp liên tục) là phương pháp tự động hóa quá trình tích hợp mã nguồn của nhiều lập trình viên vào một kho chung thường xuyên. Trong quá trình này, các công cụ CI (như GitHub Actions) sẽ tự động build ứng dụng và chạy các bộ kiểm thử (tests) để phát hiện lỗi ngay từ sớm.

**2. CD là gì?**
CD (Continuous Delivery/Deployment - Triển khai liên tục) là quá trình tự động phân phối và triển khai phần mềm (sau khi đã vượt qua vòng CI thành công) tới các môi trường kiểm thử, staging, và cuối cùng là lên server Production để người dùng sử dụng mà không cần quá nhiều sự can thiệp thủ công.

**3. GitHub Actions đã thực hiện công việc gì trong bài thực hành này?**
Nó đóng vai trò là một Robot/Hệ thống CI tự động:
- Cấp phát một máy chủ ảo Ubuntu (runs-on: ubuntu-latest).
- Kéo source code mới nhất về máy ảo.
- Cài đặt Python 3.10.
- Tự động chạy lệnh gõ phím `python -m unittest test_main.py` để kiểm tra độ chính xác của logic toán học.

**4. Vì sao Reviewer không nên merge khi Pipeline đang FAIL?**
Khi Pipeline FAIL, đồng nghĩa với việc bộ Unit Test đã phát hiện ra lỗi nghiêm trọng (bug) trong code của Dev (chẳng hạn tính sai GPA). Nếu cố tình merge, dòng code lỗi này sẽ lây nhiễm vào nhánh `main`, làm sập hoặc làm sai lệch hệ thống đang hoạt động, ảnh hưởng trực tiếp đến người dùng cuối.

**5. Hệ thống CI/CD đã phát hiện bug bằng cách nào?**
Hệ thống tải mã lệnh của nhánh đang có Pull Request, sau đó tự động kích hoạt bộ `unittest`. Bài test `test_gpa_tuyen_tinh` đã chạy và đối chiếu kết quả thực tế của hàm khi điểm truyền vào là 7.0 (thực tế lúc Dev A làm sai ra 2.45) với kết quả kỳ vọng đúng lý thuyết (2.8). Vì `2.45 != 2.8`, Unit Test báo FAIL và CI thông báo chặn lại.

**6. Nếu không có file `test_main.py` thì Pipeline còn ý nghĩa không? Vì sao?**
Không có nhiều ý nghĩa. Bản chất CI không thể tự biết code "đúng logic nghiệp vụ" hay không. Nó chỉ thực thi kịch bản (Test script). Nếu không có file `test_main.py`, máy chủ chạy hoàn tất quá trình cài đặt môi trường nhưng chẳng có gì để "kiểm tra", do đó Pipeline luôn trả về PASS ngay cả khi Developer viết một thuật toán rác phá hỏng cơ sở dữ liệu.

**7. Nếu lập trình viên cố tình viết sai nhưng cũng sửa luôn Unit Test để PASS thì hệ thống có phát hiện được không?**
Hệ thống CI sẽ không tự động phát hiện được, vì CI chỉ so sánh kết quả thực hiện với kết quả trong Unit Test. Nếu cả hai bị "gian lận" khớp nhau thì Pipeline sẽ PASS. Để chống lại điều này, Reviewer bằng sức người (Code Review) sẽ phải đọc kỹ nội dung thay đổi ở cả file code nghiệp vụ VÀ file test để đảm bảo không ai "chỉnh sửa khống" yêu cầu.

**8. Điều này cho thấy tầm quan trọng của hoạt động nào trong quy trình đảm bảo chất lượng phần mềm?**
Hoạt động Viết bộ Test tiêu chuẩn (Test Cases/TDD) phải đầy đủ và khách quan; hoạt động Code Review (Duyệt code thủ công của con người kết hợp tự động của máy móc).

**9. So sánh sự khác nhau giữa Kiểm thử thủ công, Unit Test, CI/CD:**
- **Kiểm thử thủ công (Manual Testing):** Con người tự bật ứng dụng lên, nhập dữ liệu bằng tay và xem bằng mắt. Tốn thời gian, dễ sót lỗi và khó lặp lại liên tục với 1000 chức năng.
- **Unit Test:** Con người viết một đoạn mã lập trình để nó tự động kiểm tra một hàm nhỏ (Unit) cực nhanh.
- **CI/CD:** Hệ thống máy chủ tự động "Bóp cò" gọi các bài Unit Test kia chạy một cách âm thầm mỗi khi có ai đó tải code lên mạng, tự động nhắc nhở và tự động cảnh báo lỗi thay vì con người phải nhớ gõ lệnh trên máy.

**10. Theo nhóm của bạn, lợi ích lớn nhất của CI/CD đối với dự án có nhiều thành viên là gì?**
Bảo vệ nhánh `main` luôn hoạt động ổn định. Nó đóng vai trò là một "Người gác cổng không biết mệt mỏi", bắt lỗi một cách khách quan không vị nể ai, giảm thiểu rủi ro con người tích hợp nhầm code thảm họa lên hệ thống, đồng thời tiết kiệm thời gian vận hành dự án.
