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

Trên Windows, chạy các lệnh dưới đây trong **Git Bash** (cài kèm Git). Trên macOS và Linux, dùng Terminal.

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

Database nằm trên từng máy, nên mỗi máy phải tự tạo tài khoản. Lệnh này tạo admin mẫu và đặt tên trường là `CECS`:

```bash
docker compose exec -T \
  -e CANVAS_LMS_ADMIN_EMAIL=admin@vinuni.edu.vn \
  -e CANVAS_LMS_ADMIN_PASSWORD=admincecs123 \
  -e CANVAS_LMS_ACCOUNT_NAME=CECS \
  -e CANVAS_LMS_STATS_COLLECTION=opt_out \
  web bundle exec rake db:initial_setup
```

Muốn dùng email và mật khẩu riêng thì sửa hai dòng `ADMIN` trước khi chạy.

### Bước 5. Tạo tài khoản giảng viên và sinh viên

Lệnh này tạo một khóa học thử, 3 giảng viên và 5 sinh viên. Chạy lại không tạo trùng.

```bash
docker compose exec -T web bundle exec rails runner - <<'EOF'
abort "Chỉ dùng cho máy thử" unless Rails.env.development?
acc = Account.default
course = acc.courses.active.find_by(course_code: "CECS-THU")
course ||= acc.courses.create!(name: "Khóa học thử CECS", course_code: "CECS-THU")
course.offer! unless course.available?
list = (1..3).map { |i| ["Giảng viên #{i}", "giangvien#{i}@cecs.test", "giangvien123", "TeacherEnrollment"] } +
       (1..5).map { |i| ["Sinh viên #{i}", "sinhvien#{i}@cecs.test", "sinhvien123", "StudentEnrollment"] }
list.each do |name, email, pass, type|
  user = acc.pseudonyms.active.by_unique_id(email).first&.user
  unless user
    user = User.create!(name: name)
    user.register!
    user.pseudonyms.create!(unique_id: email, password: pass, password_confirmation: pass, account: acc)
    user.communication_channels.create!(path: email) { |cc| cc.workflow_state = "active" }
  end
  course.enroll_user(user, type, enrollment_state: "active") unless course.enrollments.active.where(user_id: user, type: type).exists?
  puts "OK #{email}"
end
EOF
```

### Tài khoản mẫu

| Vai trò | Email | Mật khẩu |
|---|---|---|
| Admin | `admin@vinuni.edu.vn` | `admincecs123` |
| Giảng viên | `giangvien1@cecs.test` đến `giangvien3@cecs.test` | `giangvien123` |
| Sinh viên | `sinhvien1@cecs.test` đến `sinhvien5@cecs.test` | `sinhvien123` |

Đây là tài khoản thử, chỉ có trong Canvas trên máy bạn, không phải tài khoản thật của VinUni. Repo này công khai nên ai cũng
biết các mật khẩu trên: không dùng lại chúng ở nơi khác,
và phải đổi hết nếu đưa Canvas lên mạng.

### Bước 6. Mở Canvas

```bash
docker compose restart web
```

Mở http://localhost:3000 và đăng nhập bằng một tài khoản mẫu ở trên. Trang đầu tiên có thể tải chậm.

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
