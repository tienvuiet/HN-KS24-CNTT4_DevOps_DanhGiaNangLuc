# Bài làm DevOps – ShopLite

- Họ tên … Vũ Việt Tiến
- Mã sinh viên … (sinh viên điền)
- Lớp ghi trên repository … HN-KS24-CNTT4
- [Repository ShopLite](https://github.com/tienvuiet/HN-KS24-CNTT4_DevOps_DanhGiaNangLuc)

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [ ] 4.1.1 Git
- [ ] 4.1.2 Nginx
- [ ] 4.1.3 PostgreSQL
- [ ] 4.2.1 Dockerfile
- [ ] 4.2.2 Docker Compose
- [ ] 4.2.3 CI

Lịch sử Git đã có merge `1bdc2e6`, revert `7e7962e`, commit bỏ theo dõi `secrets.properties` `1aa24f4` và tag có chú thích `v2.0.0`. Hai script Intern và Dockerfile ban đầu đã có ở `bb66101`. Đối chiếu các mục trên với commit hệ thống chốt ở mốc 1 trước khi đánh dấu.

## Pha 2 (được dùng AI)

### Phần Fresher làm tiếp

- `app/Dockerfile` dùng Gradle 8.10.2 và JDK 17 để đóng gói. Giai đoạn chạy dùng JRE 17 và UID 1001. CI dùng Gradle Wrapper với cùng phiên bản.
- `docker-compose.yml` ánh xạ bốn khóa trong `.env`, dùng volume có tên cho PostgreSQL và chờ PostgreSQL nhận kết nối TCP trước khi chạy API.
- `ci.yml` chạy khi push lên `main`, khi có pull request vào `main` và khi chạy tay. CI cache Gradle, chạy test, build JAR và lưu artifact `shoplite-build`.

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng và nơi xem | Nguyên nhân | Cách sửa | Lệnh kiểm chứng |
|---|---|---|---|---|
| 1 | Bước build API không tìm thấy thư mục context trong `docker compose up --build`. | Đường dẫn `./app` trong Compose Junior được tính từ `junior/`. | Đổi context thành `../app`. | `docker compose -f junior/docker-compose.yml build api` |
| 2 | API không kết nối được đến máy chủ cơ sở dữ liệu. Xem log API. | `api` chỉ thuộc mạng `backend`, còn `postgres` thuộc mạng `data`. | Cho `api` tham gia cả hai mạng. `gateway` kết nối với API qua mạng `backend`. | `docker compose -f junior/docker-compose.yml exec api nslookup postgres` |
| 3 | API kết nối sai cổng PostgreSQL. Xem log Spring/Hikari. | `DB_PORT` là `5433`, còn PostgreSQL nghe ở `5432` trong container. | Đặt `DB_PORT` thành `5432`. | `docker compose -f junior/docker-compose.yml logs api` và `curl -fsS http://localhost:8090/actuator/health` |
| 4 | Cổng `8090` không trả được phản hồi HTTP từ Nginx. | Compose chuyển tiếp vào cổng `8080` của gateway, trong khi Nginx nghe ở cổng `80`. | Ánh xạ `8090:80`. | `docker compose -f junior/docker-compose.yml port gateway 80` và `curl -i http://localhost:8090/api/products` |
| 5 | API có thể chạy quá sớm khi dùng volume mới. Gateway có thể nhận yêu cầu khi API chưa sẵn sàng. | `depends_on` dạng ngắn chỉ đợi container chạy. Gateway cũng thiếu điều kiện chờ API. | Kiểm tra PostgreSQL bằng `pg_isready` qua TCP để bỏ qua tiến trình khởi tạo tạm qua socket Unix. Kiểm tra API bằng Actuator. Dùng `service_healthy` cho cả hai quan hệ phụ thuộc. | `docker compose -f junior/docker-compose.yml up -d --build --wait`, `docker compose -f junior/docker-compose.yml ps` và `docker inspect "$(docker compose -f junior/docker-compose.yml ps -q api)" --format '{{.RestartCount}}'` |
| 6 | Compose có thể thay `DB_PASSWORD` bị thiếu bằng giá trị rỗng trước khi PostgreSQL khởi tạo. | Nội suy biến không yêu cầu giá trị. | Dùng cú pháp bắt buộc có giá trị và nạp từ `junior/.env`. | `cp junior/.env.example junior/.env` rồi `docker compose -f junior/docker-compose.yml config --quiet` |

Gateway mở cổng ra máy. Cả ba dịch vụ dùng `unless-stopped` và API có giới hạn bộ nhớ 512 MiB.

### Pipeline phát hành (`release.yml`)

| # | Hiện tượng và nơi xem | Nguyên nhân | Cách sửa | Lệnh kiểm chứng |
|---|---|---|---|---|
| 1 | Job có thể chờ runner mà không được thực thi. Xem job trong tab Actions. | Nhãn `ubuntu-lastest` sai chính tả. | Dùng `ubuntu-latest`. | `actionlint .github/workflows/release.yml` |
| 2 | Bước Test không tìm thấy `./gradlew`. | Wrapper nằm dưới `app/`, còn bước chạy từ thư mục gốc. | Đặt `working-directory: app` và dùng JDK 17. | `cd app && ./gradlew --no-daemon test` |
| 3 | Bước build có thể báo không tìm thấy Dockerfile. | Đường dẫn `file: Dockerfile` trỏ vào thư mục gốc. | Chỉ định `file: ./app/Dockerfile` và `context: ./app`. | `docker build -f app/Dockerfile -t shoplite app` |
| 4 | Bước Build and push trả 403 trong lượt deploy-1 dù bước Login báo thành công. | Workflow đăng nhập vào ghcr.com nhưng đẩy lên ghcr.io. Workflow gốc cũng thiếu quyền ghi package. | Đăng nhập vào ghcr.io và cấp quyền packages: write cho GITHUB_TOKEN. | gh run list --workflow release.yml --limit 5 để kiểm tra lượt deploy-2 |
| 5 | Image thiếu tag `latest` và trả `dev` tại `/api/version`. | Chưa có tag thứ hai và chưa truyền tên tag vào image. | Test chạy trước bước đẩy image. Gắn tag phát hành và `latest`, truyền tên tag qua build arg `APP_VERSION`. | `docker build --build-arg APP_VERSION=deploy-verify -t shoplite:deploy-verify app`, chạy với `SPRING_PROFILES_ACTIVE=local` rồi gọi `curl -fsS http://localhost:8080/api/version` |

Workflow kiểm tra commit của tag thuộc lịch sử `main` trước khi phát hành. Sau lần phát hành đầu tiên, chủ repository có thể đặt gói `shoplite-api` thành Public trong Package settings rồi xác minh kéo image bằng tài khoản chưa đăng nhập. [Quyền truy cập gói GHCR](https://docs.github.com/en/packages/learn-github-packages/configuring-a-packages-access-control-and-visibility)

### Kết quả kiểm chứng

- CI chạy test, build JAR và tải artifact `shoplite-build` thành công. [ShopLite CI](https://github.com/tienvuiet/HN-KS24-CNTT4_DevOps_DanhGiaNangLuc/actions/runs/46834015318)
- Lượt `deploy-2` đã đẩy image công khai với hai tag `deploy-2` và `latest`. Truy cập ẩn danh xác nhận hai tag có cùng digest. [Lượt phát hành](https://github.com/tienvuiet/HN-KS24-CNTT4_DevOps_DanhGiaNangLuc/actions/runs/46834024005) · [Gói GHCR](https://github.com/tienvuiet/HN-KS24-CNTT4_DevOps_DanhGiaNangLuc/pkgs/container/shoplite-api)
- Kiểm thử Linux xác nhận hai script Intern chạy được hai lần. Image GHCR kéo được khi chưa đăng nhập, có UID 1001, dưới 350 MB, chạy profile `local` và trả phiên bản `deploy-2`. Compose Fresher giữ dữ liệu sản phẩm qua `down` và `up` với cấu hình `.env` khác giá trị mẫu. Compose Junior dùng volume mới, API trả HTTP 200 qua cổng 8090 và cả API lẫn PostgreSQL đều healthy. API có số lần khởi động lại bằng 0. [Kiểm thử Docker trên Linux](https://github.com/tienvuiet/HN-KS24-CNTT4_DevOps_DanhGiaNangLuc/actions/runs/46834476264)

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Đối chiếu đề với repository và hoàn thành phần còn dở, giữ nguyên lịch sử Git. | Bổ sung Compose gốc và CI. Dùng biến môi trường theo đề, volume có tên, test và JAR artifact. | Giữ các cấu hình này. Dùng chính bản Gradle 8.10.2 của builder để build image và dùng Wrapper trong CI. |
| 2 | Tìm và sửa lỗi khởi động hệ thống Junior. | Sửa đường dẫn build, mạng, cổng và điều kiện sẵn sàng. Dùng `pg_isready` và Actuator. | Giữ việc chờ healthcheck, chọn TCP cho PostgreSQL vì tiến trình khởi tạo tạm dùng socket Unix. Giữ cấu hình proxy và sửa cổng ở Compose để khớp với Nginx. |
| 3 | Hoàn thiện workflow phát hành và các tiêu chí nâng cao. | Sửa runner, đường dẫn, quyền GHCR. Chạy test trước khi đẩy image và truyền tên tag vào `APP_VERSION`. | Giữ các thay đổi và thêm kiểm tra tag thuộc `main`. Việc phát hành và công khai package thuộc chủ repository. |
