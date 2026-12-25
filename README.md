# [Thiết Kế Hệ Thống Mạng Cho Trung Tâm Đào Tạo Ngoại Ngữ]

## 1. Thông tin sinh viên
- **Họ và tên:** [Mai Minh Đạt]
- **MSSV:** [110124025]
- **Lớp:** [DA24TTB]
- **Tài khoản GitHub:** MinhDat774
- **Giảng viên hướng dẫn:** Dương Ngọc Vân Khanh

## 2. Cấu trúc thư mục
- `[DoAnCSN].pkt`: File mô phỏng Cisco Packet Tracer (phiên bản [VD: 8.2.2]).
- `README.md`: Tài liệu mô tả và hướng dẫn mở bài nộp.

## 3. Yêu cầu & Công cụ mở file
- Phần mềm: **Cisco Packet Tracer** (khuyến nghị phiên bản tương đương hoặc mới hơn bản tạo file để tránh lỗi tương thích).
- Cách mở: Tải file `.pkt` về máy -> mở trực tiếp bằng Cisco Packet Tracer.

## 4. Tóm tắt mô hình & Cấu hình chính
- **Sơ đồ / Thành phần:** [VD: Router, Switch, ASA Firewall, Server Farm, DMZ, PC...]
- **Phân hoạch địa chỉ IP / VLAN:**
  | VLAN | Tên phòng ban / Khu vực | Dải mạng IPv4 | Gateway |
  | :--- | :--- | :--- | :--- |
  | 10 | [Tên VLAN 1] | [VD: 192.168.10.0/24] | [192.168.10.1] |
  | 20 | [Tên VLAN 2] | [VD: 192.168.20.0/24] | [192.168.20.1] |
- **Giao thức / Dịch vụ đã cấu hình:** [VD: OSPF / Static Route, DHCP, DNS, HTTP, SSH, ACL...]

## 5. Tài khoản đăng nhập thiết bị (nếu có)
- **Console / Enable secret:** `[Mật khẩu]` (hoặc ghi "Không đặt mật khẩu")
- **SSH / Admin:** User `[admin]` / Pass `[matkhau]`
