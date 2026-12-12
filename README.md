# Chợ Đồ Zin – Legal

Điều khoản sử dụng và Chính sách bảo mật của ứng dụng **Chợ Đồ Zin**.

## Deploy lên GitHub Pages (5 bước)

1. Tạo repo mới trên GitHub, ví dụ: `chodozin-legal` (để **Public**)
2. Push toàn bộ folder này lên repo:
   ```bash
   git init
   git add .
   git commit -m "Initial legal pages"
   git branch -M main
   git remote add origin https://github.com/<USERNAME>/chodozin-legal.git
   git push -u origin main
   ```
3. Vào repo → **Settings** → **Pages**
4. Mục **Source**, chọn:
   - Branch: `main`
   - Folder: `/ (root)`
   - Save
5. Chờ ~1 phút, sẽ có link public:
   - Trang chủ: `https://<USERNAME>.github.io/chodozin-legal/`
   - Điều khoản: `https://<USERNAME>.github.io/chodozin-legal/terms.html`
   - Chính sách bảo mật: `https://<USERNAME>.github.io/chodozin-legal/privacy.html`

## Dùng trên Google Play Console

Khi submit app:
- **App content → Privacy policy** → điền link `privacy.html`
- **Store listing** nếu muốn cả 2 link, ghép vào description hoặc website field

## Cập nhật nội dung

Chỉnh sửa `terms.html` / `privacy.html` → commit → push. GitHub Pages tự deploy lại trong vài giây.
