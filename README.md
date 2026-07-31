# Landing page — Tặng 888 Cửa hàng CTV V | Siêu thị Vietwise

Trang đăng ký chương trình "Cộng hưởng vì cộng đồng yếu thế — Tặng 888 Cửa hàng
Cộng tác viên (CTV V)" nhân dịp sinh nhật 1 tuổi Siêu thị Vietwise (08.08.2026).

## Nội dung

| File | Vai trò |
|---|---|
| `index.html` | Landing page chính (1 file, CSS + JS inline) |
| `chinh-sach-bao-mat.html` | Trang chính sách bảo mật |
| `dieu-khoan-su-dung.html` | Trang điều khoản dịch vụ |
| `assets/` | Logo Vietwise + 2 logo bảo trợ (VASPD, TDSV) |

Web tĩnh thuần (HTML/CSS/JS), không cần server.

## Form đăng ký lưu ở đâu

Form gửi dữ liệu về **Google Sheet** qua Google Apps Script (Web App).
Cấu hình nằm ở cuối `index.html`:

```js
var WEBHOOK_URL = 'https://script.google.com/macros/s/..../exec';
var GAS_SECRET  = '...';
```

Mỗi lượt đăng ký = 1 dòng mới trong Sheet (tab `Leads`).

## Chạy thử tại máy

Mở trực tiếp `index.html` bằng trình duyệt, hoặc chạy 1 web server tĩnh bất kỳ.

## Xuất bản (GitHub Pages)

Repo bật GitHub Pages (Settings → Pages → Branch: `main` / root) → trang chạy tại
`https://<user>.github.io/<repo>/`. File `.nojekyll` để GitHub Pages phục vụ file y nguyên.

## Ghi chú

- Logo VASPD / TDSV là của tổ chức có thật — chỉ hiển thị công khai khi đã được
  2 đơn vị đồng ý bảo trợ và cho phép dùng logo.
- Trang chưa gắn mã theo dõi quảng cáo (Meta Pixel/CAPI, TikTok) — có thể bổ sung sau.
