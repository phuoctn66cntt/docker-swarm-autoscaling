# HƯỚNG DẪN TRIỂN KHAI DOCKER SWARM

## 1. Mục đích

Tài liệu hướng dẫn khôi phục hệ thống trên một máy Ubuntu mới
từ bộ mã nguồn, Docker image và dữ liệu sao lưu.

Việc triển khai được thực hiện trên máy mới.
Không chạy lại các lệnh tạo service trên máy nguồn đang hoạt động.

## 2. Yêu cầu máy đích

- Ubuntu 24.04 LTS.
- Docker Engine và Docker CLI.
- Docker Swarm ở trạng thái Manager.
- Python 3.
- Dung lượng trống đủ để lưu trữ và giải nén các Docker image.
- Quyền sudo và quyền quản lý Docker.

## 3. Cấu trúc bộ bàn giao

- 03_SOURCE_CODE: Mã nguồn ứng dụng và Auto-scaler.
- 04_DEMO_DOCKER/IMAGES: Các Docker image dạng TAR.
- 04_DEMO_DOCKER/DATABASE: Dữ liệu MySQL và SQLite.
- 05_HUONG_DAN_SU_DUNG: Tài liệu triển khai.

## 4. Các image cần nạp

| File | Image tag cần sử dụng |
|---|---|
| autoscaling-web-v1.tar | autoscaling-web:v1 |
| mysql-8.4.tar | mysql:8.4 |
| nginx-alpine.tar | nginx:alpine |
| ngocphuoc-monitoring-v1.tar | ngocphuoc-monitoring:v1 |
| ngocphuoc-store-web-v5.tar | ngocphuoc-store-web:v5 |

Hai image mysql:8.4 và nginx:alpine được lưu không kèm RepoTag.
Sau khi nạp cần gắn tag tương ứng.

## 5. Tên service cần giữ nguyên

- ngocphuoc_mysql
- ngocphuoc_store_web
- web2_monitoring
- webapp

Không tự ý đổi tên vì mã nguồn và cấu hình Auto-scaler
đang tham chiếu đến các tên service này.

## 6. Thứ tự triển khai

1. Cài Docker và khởi tạo Swarm Manager.
2. Nạp các Docker image.
3. Tạo overlay network ngocphuoc_net.
4. Tạo volume ngocphuoc_mysql_data.
5. Tạo Docker Secret mới trên máy đích.
6. Khởi chạy MySQL và chờ database sẵn sàng.
7. Khôi phục dữ liệu từ ngocphuoc_store.sql.
8. Khởi chạy ngocphuoc_store_web.
9. Khởi chạy webapp.
10. Khởi chạy web2_monitoring.
11. Kiểm tra trạng thái service và truy cập ứng dụng.
12. Chạy Auto-scaler khi cần kiểm thử.

## 7. Bảo mật và khôi phục dữ liệu

Không sử dụng mật khẩu cũ được suy đoán từ Docker image
hoặc file cấu hình.

Cần tạo Docker Secret mới trên máy đích.
Mật khẩu ứng dụng MySQL phải đồng nhất giữa MySQL và Web 1.

Không ghi giá trị bí mật vào file hướng dẫn hoặc mã nguồn.

File ngocphuoc_store.sql dùng để khôi phục dữ liệu MySQL.
File monitoring.db dùng để khôi phục lịch sử giám sát SQLite.

## 8. Lưu ý về Auto-scaler

autoscaler.py điều khiển service webapp.

store_autoscaler.py đang đặt DRY_RUN = True.
Chương trình chỉ mô phỏng quyết định scaling cho Store.

Không xem các sự kiện scale thủ công đã lưu trong dashboard
là kết quả do Auto-scaler tự động thực hiện.

## 9. Kiểm tra sau triển khai

Sử dụng các lệnh sau trên máy đích:

    docker node ls
    docker service ls
    docker service ps ngocphuoc_mysql
    docker service ps ngocphuoc_store_web
    docker service ps web2_monitoring
    docker service ps webapp

Kiểm tra các ứng dụng bằng trình duyệt:

- http://IP_MAY_DICH:8080
- http://IP_MAY_DICH:8081
- http://IP_MAY_DICH:8082

Thay IP_MAY_DICH bằng địa chỉ IP thực tế của máy Ubuntu mới.
