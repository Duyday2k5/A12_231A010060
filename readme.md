# Báo cáo Bài tập Lab A12 - SQLite và SharedPreferences

**Dự án / Mã số:** A12_231A010060

---

## Mô tả các bài nâng cao đã thực hiện

### 1. Bài NC1: Lưu tên lớp mặc định bằng SharedPreferences
* **Mục đích:** Ghi nhớ tên lớp vừa nhập để tự động điền sẵn cho những lần thêm sinh viên sau, giúp giảm bớt thao tác gõ lặp lại.
* **Cách thực hiện:**
  * **Đọc dữ liệu:** Khi mở ứng dụng (`onCreate`), hệ thống kiểm tra và đọc tên lớp đã lưu trong `SharedPreferences` (tên file `"cai_dat"`, khóa `"lop_mac_dinh"`) để hiển thị sẵn lên ô nhập lớp.
  * **Ghi dữ liệu:** Sau mỗi lần thêm sinh viên thành công, ứng dụng lấy giá trị tên lớp hiện tại và lưu vào `SharedPreferences`.

---

### 2. Bài NC2: Thống kê số sinh viên đạt và điểm cao nhất
* **Mục đích:** Thống kê thêm các chỉ số đánh giá kết quả học tập gồm số sinh viên đạt yêu cầu và mức điểm cao nhất.
* **Cách thực hiện:**
  * **Truy vấn CSDL:** Trong `SinhVienDao`, bổ sung 2 phương thức sử dụng `rawQuery` để đếm số sinh viên có điểm lớn hơn hoặc bằng 5 (`COUNT(*) WHERE diem >= 5`) và lấy điểm số lớn nhất (`MAX(diem)`).
  * **Hiển thị giao diện:** Cập nhật dòng chữ thống kê (`tvThongKe`) hiển thị tổng hợp 4 thông số: Tổng số sinh viên, Điểm trung bình, Số sinh viên đạt (điểm từ 5 trở lên), và Điểm cao nhất mỗi khi danh sách được nạp lại.
