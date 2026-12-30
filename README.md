# TH7, lop NO3.TH2

# DỰ ÁN: CHƯƠNG TRÌNH QUẢN LÝ SINH VIÊN

## 1. Giới thiệu dự án

Dự án xây dựng chương trình quản lý sinh viên bằng ngôn ngữ lập trình Python.

Chương trình giúp người dùng quản lý thông tin sinh viên một cách đơn giản, thuận tiện thông qua các chức năng thêm, hiển thị, tìm kiếm, cập nhật và xóa thông tin sinh viên.

## 2. Mục tiêu dự án

- Xây dựng chương trình quản lý thông tin sinh viên bằng Python.
- Giúp người dùng thêm, tìm kiếm, cập nhật và xóa thông tin sinh viên.
- Rèn luyện kỹ năng phân rã bài toán thành các hàm có nhiệm vụ riêng biệt.
- Thực hành viết header và docstring cho từng hàm.
- Rèn luyện kỹ năng kiểm thử và phát hiện lỗi trong chương trình.
- Sử dụng Git và GitHub để quản lý mã nguồn và làm việc nhóm.

## 3. Mô tả bài toán

Chương trình quản lý sinh viên cho phép người dùng thực hiện các thao tác trên danh sách sinh viên.

Mỗi sinh viên có các thông tin cơ bản:

- Mã sinh viên.
- Họ và tên.
- Lớp.
- Điểm trung bình.

Khi chạy chương trình, người dùng có thể lựa chọn các chức năng:

1. Thêm sinh viên mới vào danh sách.
2. Hiển thị danh sách sinh viên.
3. Tìm kiếm sinh viên theo mã sinh viên.
4. Cập nhật thông tin sinh viên.
5. Xóa sinh viên khỏi danh sách.
6. Thoát chương trình.

Chương trình kiểm tra dữ liệu đầu vào để hạn chế thông tin không hợp lệ, chẳng hạn mã sinh viên bị trùng hoặc sinh viên không tồn tại.

## 4. Đầu vào và đầu ra

### 4.1. Đầu vào

- Lựa chọn chức năng từ menu.
- Mã sinh viên.
- Họ và tên sinh viên.
- Lớp của sinh viên.
- Điểm trung bình của sinh viên.

### 4.2. Đầu ra

- Danh sách sinh viên.
- Thông tin sinh viên tìm kiếm được.
- Thông báo thêm sinh viên thành công hoặc thất bại.
- Thông báo cập nhật thông tin thành công hoặc thất bại.
- Thông báo xóa sinh viên thành công hoặc thất bại.
- Thông báo khi dữ liệu nhập vào không hợp lệ.

## 5. Sơ đồ gọi hàm

Chương trình được phân rã thành 6 hàm chính:

```text
main()
│
├── hien_thi_menu()
│
├── them_sinh_vien(danh_sach)
│
├── hien_thi_danh_sach(danh_sach)
│
├── tim_sinh_vien(danh_sach, ma_sv)
│
├── cap_nhat_sinh_vien(danh_sach, ma_sv)
│
└── xoa_sinh_vien(danh_sach, ma_sv)
```

### 5.1. Đặc tả các hàm

| Tên hàm                              | Nhiệm vụ                         | Đầu vào   | Đầu ra         |
| ------------------------------------ | -------------------------------- | --------- | -------------- |
| main()                               | Điều phối hoạt động chương trình | Không có  | None           |
| hien_thi_menu()                      | Hiển thị menu chức năng          | Không có  | None           |
| them_sinh_vien(danh_sach)            | Thêm sinh viên mới               | list      | list           |
| hien_thi_danh_sach(danh_sach)        | Hiển thị danh sách sinh viên     | list      | None           |
| tim_sinh_vien(danh_sach, ma_sv)      | Tìm sinh viên theo mã            | list, str | dict hoặc None |
| cap_nhat_sinh_vien(danh_sach, ma_sv) | Cập nhật thông tin sinh viên     | list, str | bool           |
| xoa_sinh_vien(danh_sach, ma_sv)      | Xóa sinh viên theo mã            | list, str | bool           |

### 5.2. Kiểu dữ liệu sử dụng

- `list`: Lưu danh sách sinh viên.
- `dict`: Lưu thông tin của một sinh viên.
- `str`: Lưu mã sinh viên, họ tên và lớp.
- `float`: Lưu điểm trung bình.
- `bool`: Thể hiện kết quả cập nhật hoặc xóa thành công hay thất bại.

## 6. Thành viên và phân công nhiệm vụ

Nhóm gồm 2 thành viên, phân chia công việc như sau:

| Thành viên                | Nhiệm vụ                                                                          | Tệp phụ trách      |
| ------------------------- | --------------------------------------------------------------------------------- | ------------------ |
| Thành viên 1: [Họ và tên] | Xây dựng chức năng thêm sinh viên, tìm kiếm sinh viên và kiểm tra dữ liệu đầu vào | quan_ly_du_lieu.py |
| Thành viên 2: [Họ và tên] | Xây dựng chức năng hiển thị danh sách, cập nhật và xóa sinh viên                  | xu_ly_sinh_vien.py |

Cả hai thành viên phối hợp xây dựng hàm `main()` trong tệp `main.py`, tích hợp các chức năng và kiểm thử toàn bộ chương trình.

## 7. Cấu trúc thư mục dự án

```text
quan-ly-sinh-vien/
│
├── README.md
├── .gitignore
├── main.py
├── quan_ly_du_lieu.py
├── xu_ly_sinh_vien.py
└── kiem_tra.py
```

## 8. Kiểm thử chương trình

Nhóm thực hiện kiểm thử các chức năng để đảm bảo chương trình hoạt động chính xác.

### 8.1. Các trường hợp kiểm thử

| STT | Chức năng      | Dữ liệu đầu vào                 | Kết quả mong đợi                |
| --- | -------------- | ------------------------------- | ------------------------------- |
| 1   | Thêm sinh viên | Mã SV: SV01, tên: Nguyễn Văn An | Thêm thành công                 |
| 2   | Thêm sinh viên | Mã SV đã tồn tại: SV01          | Thông báo mã sinh viên bị trùng |
| 3   | Tìm kiếm       | Mã SV: SV01 đã tồn tại          | Hiển thị thông tin sinh viên    |
| 4   | Tìm kiếm       | Mã SV: SV99 không tồn tại       | Thông báo không tìm thấy        |
| 5   | Cập nhật       | Mã SV: SV01                     | Cập nhật thành công             |
| 6   | Xóa sinh viên  | Mã SV: SV01 đã tồn tại          | Xóa thành công                  |
| 7   | Xóa sinh viên  | Mã SV: SV99 không tồn tại       | Thông báo không tìm thấy        |

### 8.2. Ghi nhận kết quả kiểm thử

Sau khi chạy chương trình, nhóm ghi lại kết quả thực tế và so sánh với kết quả mong đợi để xác định chương trình hoạt động đúng hay sai.

Mỗi thành viên thực hiện ít nhất 3 ca kiểm tra phù hợp với chức năng được phân công, bao gồm trường hợp thông thường và trường hợp biên nếu áp dụng được.

## 9. Hướng dẫn chạy chương trình

### 9.1. Yêu cầu môi trường

- Cài đặt Python 3.
- Cài đặt Git.
- Có tài khoản GitHub.
- Sử dụng Visual Studio Code hoặc trình soạn thảo tương đương.

### 9.2. Các bước chạy chương trình

**Bước 1:** Clone kho GitHub về máy tính.

```bash
git clone [ĐƯỜNG_DẪN_GITHUB]
```

**Bước 2:** Di chuyển vào thư mục dự án.

```bash
cd quan-ly-sinh-vien
```

**Bước 3:** Chạy chương trình.

```bash
python3 main.py
```

Trên Windows có thể sử dụng:

```bash
python main.py
```

## 10. Công nghệ sử dụng

- Ngôn ngữ lập trình: Python 3.
- Quản lý phiên bản: Git.
- Lưu trữ mã nguồn: GitHub.
- Trình soạn thảo: Visual Studio Code.
- Công cụ hỗ trợ: AI hỗ trợ viết và kiểm tra mã nguồn.

## 11. Kết luận

Dự án quản lý sinh viên giúp nhóm vận dụng kiến thức Python để xây dựng chương trình có tính ứng dụng thực tế.

Thông qua bài thực hành, nhóm rèn luyện kỹ năng phân rã bài toán, xây dựng hàm, viết docstring, kiểm thử chương trình và sử dụng Git, GitHub để quản lý mã nguồn cũng như phối hợp làm việc nhóm.
