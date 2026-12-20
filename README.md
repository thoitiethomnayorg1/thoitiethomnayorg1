# Thời Tiết Hôm Nay — thoitiethomnay.org

Dự báo thời tiết Việt Nam cho **34 tỉnh, thành phố** và **3.321 xã, phường,
đặc khu** theo đơn vị hành chính sau sáp nhập 2025.

🌐 https://thoitiethomnay.org/

## Cấu trúc dự báo

Mỗi tỉnh, thành phố có 9 mốc thời gian, mỗi mốc là một trang riêng:

| Mốc | Đường dẫn |
|---|---|
| Hiện tại | `/{tinh}/` |
| Theo giờ | `/{tinh}/hang-gio/` |
| Ngày mai | `/{tinh}/ngay-mai/` |
| 3 ngày tới | `/{tinh}/3-ngay-toi/` |
| 5 ngày tới | `/{tinh}/5-ngay-toi/` |
| 7 ngày tới | `/{tinh}/7-ngay-toi/` |
| 10 ngày tới | `/{tinh}/10-ngay-toi/` |
| 15 ngày tới | `/{tinh}/15-ngay-toi/` |
| 30 ngày tới | `/{tinh}/30-ngay-toi/` |

Cấp xã, phường và đặc khu dùng đường dẫn `/{tinh}/xa-{ten}/` và
`/{tinh}/phuong-{ten}/`.

Ví dụ: [Hà Nội](https://thoitiethomnay.org/ha-noi/) ·
[TP. Hồ Chí Minh](https://thoitiethomnay.org/tp-ho-chi-minh/) ·
[Đà Nẵng](https://thoitiethomnay.org/da-nang/)

## Chỉ số hiển thị

Nhiệt độ và nhiệt độ cảm nhận, khả năng mưa, độ ẩm, gió, tầm nhìn, lượng mây,
giờ mọc và lặn của mặt trời, chỉ số UV, cùng chất lượng không khí với các
thành phần PM2.5, PM10, NO₂, O₃, CO và SO₂.

## Nguồn dữ liệu và phương pháp

| Hạng mục | Nguồn |
|---|---|
| Nhận định xu thế dài hạn; cảnh báo bão, lũ, sạt lở | Trung tâm Dự báo Khí tượng Thủy văn quốc gia (NCHMF) |
| Tính AQI từ PM2.5 | Bảng breakpoint của US EPA |
| Tên 6 mức AQI tiếng Việt | Quyết định 1459/QĐ-TCMT (2019), Tổng cục Môi trường |
| Thang phân loại chỉ số UV | Tổ chức Y tế Thế giới (WHO) |
| Ngưỡng cảnh báo mưa lớn, gió mạnh, nắng nóng, rét, sương mù | Quyết định 18/2021/QĐ-TTg |
| Danh sách đơn vị hành chính | vietnamadminunits (giấy phép MIT), đối chiếu Nghị quyết 1654–1687/NQ-UBTVQH15 |

Tài liệu đầy đủ: https://thoitiethomnay.org/nguon-du-lieu/

## Tần suất cập nhật

| Dữ liệu | Tần suất |
|---|---|
| Trang cấp tỉnh | Khoảng 1 giờ/lần |
| Trang cấp xã, phường, đặc khu | Khoảng 1 ngày/lần |
| Chất lượng không khí cấp xã | Khoảng 1–3 ngày/lần |
| Bảng tổng hợp "Cả nước hôm nay" | Khoảng 10 phút/lần |

## Giới hạn đã biết

- Số liệu dự báo là kết quả mô hình, không phải số đo trạm quan trắc, và
  không được hiệu chỉnh thủ công.
- Chưa áp dụng hiệu chỉnh theo độ cao, nên nhiệt độ khu vực miền núi có thể
  lệch đáng kể.
- Giá trị PM là ước lượng từ mô hình.
- Từ ngày thứ 11 trở đi trên tab 15 ngày và 30 ngày chỉ mang tính xu thế.
- Trang không phát hành cảnh báo thiên tai chính thức. Khi số liệu khác với
  bản tin của cơ quan chức năng, bản tin chính thức là căn cứ.

---

**Thời Tiết Hôm Nay** is a Vietnamese weather forecast site covering all 34
provinces and 3,321 communes, wards and special zones of Vietnam, with
hourly, next-day and 3/5/7/10/15/30-day outlooks, UV index and air quality.
Methodology, data sources and known limitations are documented at
[/nguon-du-lieu/](https://thoitiethomnay.org/nguon-du-lieu/).
