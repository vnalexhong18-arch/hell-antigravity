# Hướng dẫn nhanh sử dụng Git & GitHub CLI cho dự án mới

Tài liệu này hướng dẫn cách tạo, quản lý và đẩy mã nguồn lên GitHub cho các dự án tiếp theo. Do cấu hình SSH và `gh` CLI đã được cài đặt, tất cả các thao tác sẽ hoạt động mặc định qua SSH.

---

## 1. Bắt đầu một dự án mới hoàn toàn trên máy và đưa lên GitHub

**Bước 1: Khởi tạo Git local và viết code**
```bash
# Di chuyển vào thư mục dự án của bạn
cd /path/to/your/project

# Khởi tạo Git repository
git init

# Thêm tất cả các tệp hiện tại vào Git staging
git add .

# Thực hiện commit đầu tiên
git commit -m "initial commit"
```

**Bước 2: Tạo repository trên GitHub và liên kết (sử dụng GitHub CLI)**
```bash
# Tạo một repository mới trên GitHub (public hoặc private)
# Lệnh này sẽ tự động liên kết (add remote origin) với local repo của bạn
gh repo create tên-dự-án --public --source=. --remote=origin
```

*Lưu ý:* Nếu muốn tạo repository riêng tư, thay `--public` bằng `--private`.

**Bước 3: Đẩy code lên GitHub**
```bash
# Đẩy nhánh main lên GitHub
git push -u origin main
```

---

## 2. Tạo repository trên GitHub trước, sau đó phát triển sau

**Cách A: Tạo và clone trực tiếp qua GitHub CLI**
```bash
# Tạo và clone repository về máy chỉ bằng 1 lệnh
gh repo create tên-dự-án --public --clone

# Di chuyển vào thư mục vừa tạo và bắt đầu code
cd tên-dự-án
```

**Cách B: Clone một dự án có sẵn trên GitHub về máy**
```bash
# Sử dụng địa chỉ SSH
git clone git@github.com:vnalexhong18-arch/tên-dự-án.git
```

---

## 3. Quy trình làm việc hàng ngày (Pull/Push)

Mỗi lần làm việc với dự án, hãy áp dụng quy trình 3 bước sau:

**Bước 1: Cập nhật code mới nhất từ GitHub (nếu có làm việc ở máy khác)**
```bash
git pull origin main
```

**Bước 2: Viết code và commit local**
```bash
# Xem trạng thái các file đã thay đổi
git status

# Đưa các thay đổi vào staging area
git add .

# Commit lưu trữ các thay đổi kèm mô tả ngắn
git commit -m "mô tả việc vừa làm (ví dụ: thêm tính năng đăng nhập)"
```

**Bước 3: Đẩy các thay đổi lên GitHub**
```bash
git push
```

---

## 4. Các lệnh kiểm tra hữu ích

- **Kiểm tra trạng thái kết nối SSH:**
  ```bash
  ssh -T git@github.com
  ```
- **Kiểm tra trạng thái đăng nhập GitHub CLI:**
  ```bash
  gh auth status
  ```
- **Kiểm tra các remote liên kết của dự án hiện tại:**
  ```bash
  git remote -v
  ```
