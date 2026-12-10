# NIT Landing – Tuyển sinh 2026 (demo giảng dạy)

Landing page tuyển sinh của trường hư cấu **Nexus Institute of Technology (NIT)**, dùng để minh hoạ quy trình:

landing page → form đăng ký → Google Sheet + HubSpot CRM

- `index.html` – toàn bộ trang (HTML, CSS, JS thuần, không cần build)
- `vercel.json` – header chặn máy tìm kiếm (`X-Robots-Tag: noindex`)
- `robots.txt` – chặn bot thu thập
- `*.jpg` – ảnh minh hoạ

Mỗi lần đẩy code lên nhánh `main`, Vercel tự cập nhật trang.
