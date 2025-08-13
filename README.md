# 🚀 Hướng dẫn Cài đặt GitHub CLI & UV

## 1️⃣ Cài đặt GitHub CLI (`gh`)

```bash
# Cập nhật danh sách package
sudo apt update

# Cài GitHub CLI qua apt
sudo apt install gh

# Hoặc cài bằng snap
sudo snap install gh

# Kiểm tra phiên bản
gh --version
```

### Đăng nhập GitHub CLI

```bash
gh auth login
```

* Chọn **GitHub.com**
* Chọn **HTTPS**
* Xác thực tài khoản trên trình duyệt theo hướng dẫn.

---

## 2️⃣ Cài đặt UV (Astral UV)

Tải và cài đặt UV bằng `curl`:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

---

## 3️⃣ Khởi tạo dự án UV

Khởi tạo dự án: 

```bash
uv init project_name
```
Cài các thư viện Python cần thiết:

```bash
uv add pandas matplotlib seaborn
```

<img src="imgs/uv-add.png" height="400">

---

## New Project Workflow

```bash
uv init my-project
cd my-project
cursor .

uv add openai python-dotenv fastapi
uv add --dev ipykernel
echo "API_KEY=your-key" > .env

git init
git add .
git commit -m "Initial commit"

# Create new repo with GitHub CLI
gh repo create my-project --private --source=. --remote=origin --push
```

---

## 📌 Ghi chú

* `gh` giúp bạn quản lý repository GitHub ngay từ terminal.
* `uv` là trình quản lý gói và môi trường Python siêu nhanh, thay thế cho `pip` và `venv`.