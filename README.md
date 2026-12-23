Canvas LMS
======

Canvas is a modern, open-source [LMS](https://en.wikipedia.org/wiki/Learning_management_system)
developed and maintained by [Instructure Inc.](https://www.instructure.com/) It is released under the
AGPLv3 license for use by anyone interested in learning more about or using
learning management systems.

[Please see our main wiki page for more information](http://github.com/instructure/canvas-lms/wiki)

Chạy Canvas bằng Docker (hướng dẫn cho nhóm)
============

Làm theo thứ tự từ trên xuống. Lần đầu mất khoảng 30 phút đến hơn 1 giờ, tùy máy và mạng. Đây là bản để thử
trên máy cá nhân, không dùng làm máy chủ thật.

### Cần có

 * [Git](https://git-scm.com) và [Docker Desktop](https://www.docker.com/products/docker-desktop/)
 * Docker được cấp ít nhất 8 GB RAM (máy đã chạy thử được cấp 11,5 GB) và khoảng 30 GB ổ đĩa trống
 * Cổng 3000 đang trống

Mở Docker Desktop và đợi hiện **Engine running** rồi mới làm tiếp.

Trên Windows, chạy các lệnh dưới đây trong **Git Bash** (cài kèm Git), riêng bước 4 dùng **PowerShell**.
Trên macOS và Linux, dùng Terminal cho mọi bước.

### Bước 1. Tải code

```bash
git clone --depth 1 -c core.autocrlf=false -c core.eol=lf https://github.com/Tung205/canvas-lms.git
cd canvas-lms
```

Trên Windows không được bỏ hai tùy chọn `-c`. Thiếu chúng, script sẽ bị đổi kiểu xuống dòng và lỗi trong Docker.

### Bước 2. Tạo cấu hình và build image

Dán cả khối này:

```bash
cp docker-compose/config/*.yml config/

cat > config/domain.yml <<'EOF'
development:
  domain: "localhost:3000"
test:
  domain: localhost
EOF

cat > docker-compose.override.yml <<'EOF'
services:
  web:
    build:
      context: .
      dockerfile: Dockerfile.run
    ports:
      - "127.0.0.1:3000:80"
    environment:
      ENCRYPTION_KEY: facdd3a131ddd8988b14f6e4e01039c93cfa0160
      RAILS_ENV: development
EOF

cp Dockerfile Dockerfile.run
cat >> Dockerfile.run <<'EOF'

COPY --chown=docker:docker . /usr/src/app/

# Git trên Windows chép symlink thành file chữ, nên tạo lại symlink thật
RUN cd public/images && for f in apple-touch-icon.png favicon.ico mediaelement/flashmediaelement.swf mediaelement/silverlightmediaelement.xap; do \
      if [ ! -L "$f" ] && [ "$(wc -c < "$f")" -lt 300 ]; then t="$(cat "$f")"; rm "$f"; ln -s "$t" "$f"; fi; \
    done
EOF
```

Build và bật container:

```bash
docker compose build --pull web postgres
docker compose up -d web
```

`ENCRYPTION_KEY` ở trên là khóa mẫu có sẵn trong mã nguồn Canvas, ai cũng biết, nên chỉ dùng để chạy thử.

### Bước 3. Cài thư viện, dựng giao diện, tạo database

```bash
docker compose exec web ./script/install_assets.sh
docker compose exec web bundle exec rake db:create db:migrate
```

Lệnh đầu là phần lâu nhất và in nhiều dòng `warning`, đó là bình thường. Trên Windows, nếu gặp lỗi
`the input device is not a TTY` thì thêm `-T` ngay sau `exec`.

### Bước 4. Tạo tài khoản admin

Database nằm trên từng máy, nên **mỗi người tự tạo tài khoản admin của mình**; tài khoản trên máy người khác
không dùng được. Trên Windows, mở PowerShell trong thư mục `canvas-lms`. Tắt bộ gõ tiếng Việt rồi chạy:

```bash
docker compose exec web bundle exec rake db:initial_setup
```

| Câu hỏi | Trả lời |
|---|---|
| `What email address...` / `Please confirm` | Email admin, nhập 2 lần giống hệt nhau. Ví dụ `admin@vinuni.edu.vn` |
| `What password...` / `Please confirm` | Mật khẩu tự đặt, từ 8 ký tự, nhập 2 lần. Màn hình chỉ hiện dấu `*` |
| `What do you want users to see as the account name?` | Tên trường, ví dụ `CECS` |
| `Opt in / Only send anonymized data / Opt out completely` | Gõ `3` để không gửi số liệu về Instructure |

Email chỉ là tên đăng nhập trên máy bạn, không cần có thật. Không ghi mật khẩu vào repo này vì repo đang công khai.

### Bước 5. Mở Canvas

```bash
docker compose restart web
```

Mở http://localhost:3000 và đăng nhập bằng email, mật khẩu vừa tạo. Trang đầu tiên có thể tải chậm.

### Tắt và bật lại

Chạy trong thư mục `canvas-lms`, không phải cài lại:

```bash
docker compose stop
docker compose up -d web
```

**Không chạy `docker compose down` và không xóa container trong Docker Desktop.** Thư viện và giao diện đã cài nằm
trong container `web`, xóa là phải làm lại bước 3. Xóa container `postgres` thì Canvas sẽ khởi động với database trống.

### Khi gặp lỗi

| Hiện tượng | Cách xử lý |
|---|---|
| `Cannot connect to the Docker daemon` | Mở Docker Desktop, đợi **Engine running** |
| `port is already allocated` | Cổng 3000 đang bận. Tắt chương trình đang dùng cổng đó rồi chạy lại `docker compose up -d web` |
| Bị hỏi lại email dù đã nhập đúng | Hai lần nhập khác nhau, có thể do bộ gõ tiếng Việt hoặc phím xóa chèn ký tự ẩn. Chuyển sang tiếng Anh, gõ liền một mạch |
| `Killed` khi dựng giao diện | Thiếu RAM. Cấp thêm RAM cho Docker rồi chạy lại lệnh đầu của bước 3 |
| `bash\r: No such file or directory` | Đã clone thiếu hai tùy chọn `-c`. Clone lại theo bước 1 |
| Lỗi khác | Xem log bằng `docker compose logs --tail 100 web` |

### Chưa bật trong bản này

 * Gửi email thật.
 * Tiến trình chạy nền, nên các việc như nhập khóa học hay gửi thông báo sẽ nằm chờ.
 * Truy cập từ máy khác: Canvas chỉ mở được trên chính máy đang chạy.

Installation
=======

Detailed instructions for installation and configuration of Canvas are provided
on our wiki.

 * [Quick Start](http://github.com/instructure/canvas-lms/wiki/Quick-Start)
 * [Production Start](http://github.com/instructure/canvas-lms/wiki/Production-Start)
