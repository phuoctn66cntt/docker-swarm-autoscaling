# DOCKER SWARM AUTOSCALING – NGOC PHUOC

## 1. Giới thiệu

Đây là bộ tài liệu, mã nguồn và dữ liệu bàn giao của đồ án:
"Auto-scaling cho ứng dụng Web trên nền tảng Docker Swarm".

Sinh viên: Trần Ngọc Phước
Khoa: Công nghệ thông tin
Lớp: 66-TTMMT

## 2. Cấu trúc thư mục

- 01_BAO_CAO: Báo cáo đồ án.
- 02_KIEN_TRUC_HE_THONG: Sơ đồ và tài liệu kiến trúc.
- 03_SOURCE_CODE: Mã nguồn Web 1, Web 2 và Auto-scaler.
- 04_DEMO_DOCKER: Docker images và dữ liệu sao lưu.
- 05_HUONG_DAN_SU_DUNG: Hướng dẫn cài đặt, triển khai và kiểm tra.

## 3. Các thành phần hệ thống

### Web 1 – NgocPhuoc Store
Ứng dụng cửa hàng trực tuyến bán mô hình One Piece.
Sử dụng Flask và MySQL.

### Web 2 – Monitoring Dashboard
Ứng dụng giám sát Docker Swarm.
Theo dõi trạng thái service, replica và lịch sử scaling.
Sử dụng Flask và SQLite.

### Webapp – Nginx Demo
Ứng dụng Nginx dùng để trình diễn cơ chế Auto-scaling.

### Auto-scaler
- autoscaler.py: Điều chỉnh replica của service webapp.
- store_autoscaler.py: Chương trình mô phỏng scaling cho NgocPhuoc Store.

## 4. Các Docker service

| Service | Chức năng | Cổng |
|---|---|---|
| ngocphuoc_mysql | Cơ sở dữ liệu MySQL | Nội bộ 3306 |
| ngocphuoc_store_web | Website cửa hàng | 8081 |
| web2_monitoring | Dashboard giám sát | 8082 |
| webapp | Nginx demo | 8080 |

Tên service cần được giữ nguyên khi triển khai để tương thích với cấu hình mã nguồn.

## 5. Dữ liệu bàn giao

Thư mục 04_DEMO_DOCKER gồm:

- IMAGES: Các Docker image được lưu thành file TAR.
- DATABASE/ngocphuoc_store.sql: Bản sao lưu MySQL.
- DATABASE/monitoring.db: Cơ sở dữ liệu SQLite.

File SHA256SUMS.txt dùng để kiểm tra tính toàn vẹn của các file image TAR.

## 6. Lưu ý bảo mật

Các giá trị Docker Secret không được xuất ra bộ bàn giao.
Khi triển khai trên máy mới, cần tạo Docker Secret mới và cấu hình
mật khẩu MySQL tương ứng.

Không chia sẻ mật khẩu, khóa bí mật hoặc thông tin đăng nhập
trong báo cáo và mã nguồn công khai.

## 7. Lưu ý về Auto-scaling

autoscaler.py điều khiển scaling cho service webapp.

store_autoscaler.py hiện sử dụng DRY_RUN = True,
do đó chỉ mô phỏng quyết định scaling và không thay đổi replica
thực tế của ngocphuoc_store_web.

Các sự kiện scale up/down đã lưu trong monitoring.db là kết quả
kiểm tra bằng thao tác scale thủ công đối với service webapp,
không được hiểu là sự kiện do Auto-scaler tự động thực hiện.

## 8. Hướng dẫn triển khai

Đọc tài liệu trong thư mục 05_HUONG_DAN_SU_DUNG
trước khi triển khai trên máy Ubuntu mới.
