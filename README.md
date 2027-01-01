# Danh mục Đơn vị Hành chính Việt Nam 34 Tỉnh/Thành phố (JSON & Excel)

Kho dữ liệu mở cập nhật danh mục **34 Tỉnh/Thành phố** và **3.321 Xã/Phường/Đặc khu** kèm Mã ĐVHC 5 chữ số và bảng ánh xạ từ **63 tỉnh/thành cũ** sang mô hình hành chính 2 cấp mới nhất.

> **Công cụ chuyển đổi hàng loạt tự động:** Nếu bạn đang có file Excel/CSV chứa hàng nghìn địa chỉ khách hàng cũ và cần tự động làm sạch, loại bỏ cấp Quận/Huyện cũ sang chuẩn 34 tỉnh mới trong vài giây mà không cần viết code, hãy sử dụng trực tiếp tại: **[IDCheck Address](https://diachi.idcheck.vn)** (Miễn phí cho file ≤ 20 dòng).

---

## Cấu trúc dữ liệu trong Repository

- `dvhc_vietnam_34_tinh_thanh_2026.json`: Danh sách đầy đủ 34 Tỉnh/Thành phố và 3.321 Xã/Phường/Đặc khu trực thuộc kèm mã định danh 5 chữ số.
- `dvhc_mapping_63_to_34_provinces_2026.json`: Bảng đối chiếu ánh xạ từ 63 tỉnh/thành phố trước đây sang 34 tỉnh/thành phố mới.

### Ví dụ cấu trúc JSON

```json
{
  "province_code": "01",
  "province_name": "Thành phố Hà Nội",
  "ward_code": "00004",
  "ward_name": "Phường Ba Đình"
}
```

---

## Tra cứu & Tải file Excel (.xlsx) theo từng Tỉnh/Thành

Bạn có thể tra cứu trực tuyến hoặc tải miễn phí file Excel danh mục xã/phường mới của từng địa phương tại hệ thống **IDCheck Address**:

- **Trang chủ & Chuẩn hóa Excel hàng loạt:** [https://diachi.idcheck.vn](https://diachi.idcheck.vn)
- **Danh mục Hà Nội (126 xã/phường):** [https://diachi.idcheck.vn/danh-sach-xa-phuong-moi-ha-noi](https://diachi.idcheck.vn/danh-sach-xa-phuong-moi-ha-noi)
- **Danh mục TP. Hồ Chí Minh (168 xã/phường):** [https://diachi.idcheck.vn/danh-sach-xa-phuong-moi-tp-ho-chi-minh](https://diachi.idcheck.vn/danh-sach-xa-phuong-moi-tp-ho-chi-minh)
- **Danh mục Đà Nẵng (94 xã/phường):** [https://diachi.idcheck.vn/danh-sach-xa-phuong-moi-da-nang](https://diachi.idcheck.vn/danh-sach-xa-phuong-moi-da-nang)
- **Xem toàn bộ 34 Tỉnh/Thành phố:** Truy cập mục Danh mục 34 Tỉnh/TP tại trang chủ.

---

## Tính năng nổi bật của IDCheck Address

- **Xử lý tới 50.000 dòng/file:** Hỗ trợ định dạng `.xlsx`, `.xls`, `.csv` với tốc độ xử lý vài giây.
- **Tự động làm sạch dữ liệu:** Nhận diện từ viết tắt, bỏ cấp Quận/Huyện cũ và bổ sung 5 cột địa chỉ chuẩn hóa ngay cạnh cột gốc.
- **Bảo mật dữ liệu:** Dữ liệu xử lý cục bộ và tự động xóa vĩnh viễn sau 24 giờ.

## Giấy phép (License)

Dữ liệu trong repository này được chia sẻ miễn phí cho mục đích phát triển phần mềm, nghiên cứu và thống kê. Vui lòng dẫn nguồn về **[diachi.idcheck.vn](https://diachi.idcheck.vn)** khi sử dụng lại.
