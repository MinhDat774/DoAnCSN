# Thiết Kế Hệ Thống Mạng Cho Trung Tâm Đào Tạo Ngoại Ngữ

## 1. Thông tin sinh viên
- **Họ và tên:** Mai Minh Đạt
- **MSSV:** 110124025
- **Lớp:** DA24TTB
- **Tài khoản GitHub:** MinhDat774
- **Giảng viên hướng dẫn:** Dương Ngọc Vân Khanh

## 2. Cấu trúc thư mục
- `DoAnCSN.pkt`: File mô phỏng Cisco Packet Tracer.
- `README.md`: Tài liệu mô tả và hướng dẫn mở bài nộp.

## 3. Yêu cầu & Hướng dẫn mở file
- **Phần mềm:** Cisco Packet Tracer.
- **Cách mở:** Tải file `.pkt` về máy -> mở trực tiếp bằng Cisco Packet Tracer.

## 4. Kiến trúc & Phân hoạch hệ thống mạng

### 4.1. Sơ đồ mạng
![Sơ đồ mạng](so-do-mang.png)

### 4.2. Kết nối biên & Bảo mật (Outside / Firewall / Core)
- **Internet & Router biên (`ISP`):**
  - Kết nối Cloud-PT (`INTERNET`) qua cổng `Se0/0/0`.
  - Kết nối xuống Firewall ASA (`Gig1/1`) qua cổng `Gig0/0` — dải mạng **`209.165.200.224/29`** *(OUTSIDE)*.
- **Tường lửa (`ASA`):**
  - `Gig1/1`: Vùng **Outside** nối ra Router biên.
  - `Gig1/2`: Vùng **DMZ** nối sang Switch `S1` (2960-24TT) — dải mạng **`192.168.2.0/29`**.
  - `Gig1/3`: Kết nối xuống **`Core SW1`** (`1.1.1.1`).
  - `Gig1/4`: Kết nối xuống **`Core SW2`** (`2.2.2.2`).
- **Lõi mạng (Core Layer):** Gồm 2 Switch Layer 3 dự phòng là **`Core SW1`** và **`Core SW2`**, nối cáp xuống toàn bộ các Switch tầng (Access Layer) để đảm bảo tính sẵn sàng cao.

### 4.3. Vùng DMZ (`192.168.2.0/29`)
Kết nối qua Switch `S1` (2960-24TT), bao gồm các máy chủ công khai và cấu hình NAT:
| Thiết bị | Vai trò / Dịch vụ | Địa chỉ NAT (Outside) |
| :--- | :--- | :--- |
| `DNS WEB SERVER` | Máy chủ DNS & Web Server | `209.165.200.227` |
| `FTP SERVER` | Máy chủ truyền tệp FTP | `209.165.200.228` |
| `PC-Kỹ Thuật` | Máy trạm quản trị kỹ thuật trong DMZ | — |

### 4.4. Phân hoạch VLAN nội bộ (Access Layer)
| VLAN | Khu vực / Chức năng | Dải mạng IPv4 | Thiết bị đầu cuối chính |
| :--- | :--- | :--- | :--- |
| **VLAN 10** | Tầng 1: Tư Vấn + Phòng IT | `192.168.10.0/24` | PC-Tư Vấn, Server-PT IoT, Laptop-IT, Smartphone-IT, Webcam CAM1, Laptop1, WiFi Free T1, Access Point |
| **VLAN 20** | Tầng 2: Phòng Hành Chính + Giáo Viên | `192.168.20.0/24` | PC-Hành Chính, Laptop-Hành Chính, Laptop-Giáo Viên (1, 2), Webcam CAM, WiFi Free T2, AP WiFi(GV) |
| **VLAN 30** | Tầng 3: Phòng Lab Đa phương tiện | `192.168.30.0/24` | PC-PhòngLab, Laptop-PhòngLab, Smartphone-PhòngLab, Webcam CAM(2), WiFi Free T3, AP WiFi(PhòngLab) |
| **VLAN 40** | Tầng 4-5: Phòng Học Lý Thuyết + Thư Viện | `192.168.40.0/24` | PC-Thư Viện, Laptop-Lý Thuyết, Smartphone-Lý Thuyết, Webcam CAM(3), WiFi Free T4-5, AP WiFi(6, 7) |
| **VLAN 50** | Tầng 6: Hội trường Sự kiện CLB Tiếng Anh | `192.168.50.0/24` | Laptop0, Smartphone0, Webcam CAM(4), AP WiFi(8), AP WiFi(Hội Trường) |

## 5. Tài khoản đăng nhập thiết bị (nếu có)
- Tường Lửa ASA : cisco123
- CoreSW1 : cisco123
- CoreSW2 : Cisco123
- R1 : 123abc
