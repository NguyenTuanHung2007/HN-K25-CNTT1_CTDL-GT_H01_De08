# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên:** Nguyễn Tuấn Hưng
- **Lớp:** HN_K25_CNTT1
- **Link repository:** [https://github.com/NguyenTuanHung2007/HN-K25-CNTT1_CTDL-GT_H01_De08.git](https://github.com/NguyenTuanHung2007/HN-K25-CNTT1_CTDL-GT_H01_De08.git)
- **Hệ điều hành (Windows/macOS):** Windows
- **Phiên bản Python (gõ `python --version`):** 3.11.9

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_don_giat | O(n) | Có thể phải duyệt qua tất cả n đơn giặt để tìm mã cần tìm. |
| loc_trung | O(n^2) | Với mỗi đơn giặt, phép kiểm tra not in ket_qua có thể duyệt hết danh sách kết quả. |
| goi_het | O(n^2) | Vòng lặp chạy n lần và pop(0) phải dịch chuyển các phần tử còn lại. |

## 4.2. Hàng đơn giặt chờ giặt

> Chấm trực tiếp trên file cleanpro/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size

## 4.3. Lịch nhận đồ có nút Hoàn tác

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [x] huy_nhan
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [x] hoan_tac đẩy thao tác vào _lam_lai
- [x] lam_lai
- [x] dat_nhan, huy_nhan xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file cleanpro/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
if len(ma) == 1:
    return True
if ma[0] != ma[-1]:
    return False
return la_doi_xung(ma[1:-1])

```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range

```

### b) Nguyên nhân

Khi mã rỗng ma == "", hàm không có điều kiện dừng cho độ dài 0 nên phép truy cập ma[0] hoặc ma[-1] gây IndexError.
