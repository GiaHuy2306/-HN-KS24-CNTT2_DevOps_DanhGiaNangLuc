# Bài làm DevOps – ShopLite

Họ tên:
Mã sinh viên:
Lớp:
Repository:

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [ ] 4.1.1 Git  - [ ] 4.1.2 Nginx  - [ ] 4.1.3 PostgreSQL
- [ ] 4.2.1 Dockerfile  - [ ] 4.2.2 docker-compose  - [ ] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `docker compose -f junior/docker-compose.yml up` không tạo đủ dịch vụ; cấu hình `web` tham chiếu dịch vụ `api` không tồn tại. | Tên dịch vụ thực tế là `shop`. | Cho `web.depends_on` tham chiếu `shop`. | `docker compose -f junior/docker-compose.yml config` và `docker compose -f junior/docker-compose.yml ps` |
| 2 | Proxy không chuyển tiếp đúng; cấu hình và healthcheck dịch vụ chưa có, shop có thể khởi động trước PostgreSQL. | Nginx chuyển tới cổng 8080 trong khi app nghe cổng 9090; mount cả thư mục nginx vào đường dẫn tệp; thông tin `POSTGRES_DB`/`DB_NAME` lệch nhau; `depends_on` chưa đợi DB khỏe. | Proxy tới `shop:9090`, mount đúng `default.conf`, đồng bộ DB `shoplite`, thêm healthcheck cho DB/shop và chờ `service_healthy`. | `docker compose -f junior/docker-compose.yml config`; sau khi chạy: `docker compose -f junior/docker-compose.yml ps`, `curl -i http://localhost:8085/api/products`, `curl http://localhost:8085/actuator/health` |

### Pipeline phát hành (release.yml): lỗi đã sửa

- Workflow cũ chỉ chạy khi published release, thiếu quyền `packages: write`, và cấu hình `push: false` nên không đẩy image. Đổi trigger sang tag `phat-hanh-*`, chạy test trước build, đăng nhập GHCR bằng `GITHUB_TOKEN`, rồi đẩy tag phiên bản và `latest`. Build arg `APP_VERSION` lấy từ tên tag. Lần chạy đầu báo tên image không hợp lệ vì owner GitHub có chữ hoa; thêm bước chuyển `GITHUB_REPOSITORY_OWNER` thành chữ thường trước khi tạo tên image.
- Đã kiểm tra trên GitHub: CI xanh trên commit mới nhất; release `phat-hanh-2` xanh; package `shoplite-shop` ở chế độ Public, có tag `phat-hanh-2` và `latest`. Chưa chạy thử `docker run` hoặc Compose của Junior tại máy do môi trường này không có Docker CLI hoạt động.
- Mục nâng cao: `junior/docker-compose.yml` chỉ publish cổng của `web`, đặt restart policy cho cả ba dịch vụ, giới hạn `shop` ở 512 MB; release đẩy cả tag phiên bản và `latest`, đồng thời đặt `APP_VERSION` theo tag.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Sau khi hết Pha 1, nhờ AI giúp hoàn thiện các mục còn thiếu của bài. | AI rà soát cấu hình Junior, Compose, CI và phát hành; chỉ ra tham chiếu dịch vụ sai, lệch cổng proxy, mount Nginx sai kiểu, thông tin DB chưa đồng nhất, thiếu healthcheck và chờ DB sẵn sàng; đề xuất workflow theo tag, quyền GHCR và build có APP_VERSION. | Giữ và áp dụng sau khi đối chiếu từng giá trị với yêu cầu đề; dùng `shop:9090`, DB `shoplite` và `service_healthy`. Chưa xác nhận các lệnh Docker/GitHub chạy thành công, nên cần kiểm chứng trên Codespace và Actions. |
