---
name: google_seo_multiproject_skill
description: Quy chuẩn kiến trúc SEO Hybrid SSR cho SPA Đa Dự Án (Dynamic Video/Image Sitemap, Robots.txt theo Domain, Keyword-First URL Slug tương thích ngược, Schema.org JSON-LD Rich Snippets, OpenGraph/Hreflang, Semantic Noscript Prerender & Tích hợp Google Search Console không cần sửa code).
---

# Kỹ Thuật Chuẩn SEO Google Cho SPA Đa Dự Án (Hybrid SSR SEO, Video Sitemap & Rich Snippets Architecture)

Tài liệu đóng gói toàn bộ kiến trúc & quy trình kỹ thuật giải quyết triệt để điểm yếu cố hữu của ứng dụng **Single-Page Application (React / Vite / Vue)** khi lập chỉ mục trên **Google Search, Google Video, Google Images, Bing** và khi chia sẻ link trên **Zalo, Facebook, Telegram, X/Twitter** — đặc biệt hỗ trợ mô hình **1 Mã Nguồn / Đa Dự Án / Đa Tên Miền (Multi-Project & Multi-Domain)**.

---

## 1. Vì Sao SPA Thuần Bị Mất Thứ Hạng Trên Google & Giải Pháp Hybrid SSR Injection

| Điểm yếu của SPA thuần (`index.html` tĩnh) | Giải pháp Hybrid SSR Injection trong Skill này |
| :--- | :--- |
| Mọi URL (`/`, `/movie/...`, `/watch/...`) đều trả về cùng 1 thẻ `<title>` và `<div id="root"></div>` rỗng ở Wave-1 crawl. | Express intercept request HTML (`app.get('*', renderProjectSpaHtml)`), nhận diện đúng **Dự án theo Domain (`Host`)** + tra cứu RAM Cache (`< 1ms`) để bơm sẵn `<title>`, `<meta>`, `canonical`, `og:image`, `JSON-LD` và `<noscript>` ngữ nghĩa ngay từ phản hồi HTTP đầu tiên. |
| Script khởi tạo phía Client ghi đè lại `document.title` về tên trang chủ trước khi React tải xong dữ liệu phim, làm Googlebot Wave-2 ghi nhận sai tiêu đề. | Cờ bảo vệ `window.__FG_CUSTOM_SEO_TITLE__ = true` được bơm từ Server cho các route chi tiết (`/movie/...`, `/watch/...`, `/trending/...`), ngăn script boot ghi đè `<title>` chuẩn SEO. |
| URL chỉ chứa mã định danh kỹ thuật (`/movie/mov_179743...`) không có từ khóa tìm kiếm. | Chuẩn **Keyword-First Double-Hyphen Slug**: `/movie/tien-nghich--mov_179743...` và `/watch/tien-nghich-tap-168--mov_179743...` — đặt từ khóa ngay đầu đường dẫn, tương thích ngược 100% với link cũ không có slug. |
| Thiếu Sitemap động theo từng tên miền dự án hoặc thiếu metadata Video/Hình ảnh. | Endpoint `/robots.txt` và `/sitemap.xml` động theo `Host`, tích hợp chuẩn **Google Image Sitemap (`xmlns:image`)** và **Google Video Sitemap (`xmlns:video`)**. |
| Mỗi lần xác minh Google Search Console cho dự án mới phải sửa `index.html` và deploy lại. | Tự động đọc biến `GOOGLE_SITE_VERIFICATION` từ **Encrypted `.env` Vault** và bơm `<meta name="google-site-verification" ...>` động ở phía Server (`0ms`, không cần sửa code hay redeploy). |

---

## 2. Chuẩn Định Tuyến URL Slug Thân Thiện Từ Khóa (`--` Double-Hyphen)

### Nguyên tắc thiết kế
1. **Đặt từ khóa không dấu ngay sau tiền tố route**, phân tách với mã ID gốc bằng dấu gạch nối kép `--`:
   - Chi tiết bộ nội dung: `/movie/<ten-phim-khong-dau>--<movieId>`
   - Trang phát tập video: `/watch/<ten-phim-tap-x>--<movieId>`
   - Trang video ngắn / Reels: `/trending/<ten-phim-tap-x>--<movieId>`
2. **Tương thích ngược tuyệt đối (100% Backwards-Compatible)**:
   - Nếu URL có `--` ➔ cắt phần đuôi sau `--` làm `movieId`.
   - Nếu URL cũ không có `--` (`/movie/mov_123456_abc`) ➔ giữ nguyên `mov_123456_abc`.
3. **Tự động nâng cấp thanh địa chỉ phía Client**:
   - Khi người dùng mở link ngắn `/movie/mov_123456_abc`, ngay khi tải xong metadata, gọi `window.history.replaceState(...)` chuyển mượt sang `/movie/tien-nghich--mov_123456_abc` mà không reload trang — giúp mọi link người dùng copy chia sẻ đều mang sẵn từ khóa SEO.

```javascript
// Chuẩn hóa chuỗi tiếng Việt / đa ngôn ngữ sang ASCII Slug
function slugifySeoText(input = '') {
  const s = String(input || '')
    .normalize('NFD')
    .replace(/[\u0300-\u036f]/g, '')
    .replace(/[đĐ]/g, 'd')
    .toLowerCase()
    .replace(/[^a-z0-9]+/g, '-')
    .replace(/^-+|-+$/g, '')
    .slice(0, 72)
    .replace(/-+$/g, '');
  return s || 'item';
}

// Giải mã ID gốc an toàn cho cả URL mới lẫn URL cũ
function extractIdFromSeoSegment(rawSegment = '') {
  const clean = decodeURIComponent(String(rawSegment || '').trim()).replace(/\/+$/, '');
  if (!clean) return '';
  if (clean.includes('--')) return clean.split('--').pop().trim();
  return clean;
}
```

---

## 3. `/robots.txt` & `/sitemap.xml` Động Đa Dự Án (Kèm Image & Video Sitemap)

### 3.1. Quy chuẩn `/robots.txt`
- **Cho phép (`Allow`)**: `/`, `/movie/`, `/watch/`, `/trending`, `/privacy`, `/terms`, và **bắt buộc mở đường dẫn ảnh thu nhỏ / logo công khai** (`/api/movies/*/thumbnail`, `/api/project/logo*`) để `Googlebot-Image` và `Googlebot-Video` thu thập được poster hiển thị trên kết quả tìm kiếm!
- **Chặn (`Disallow`)**: Toàn bộ khu vực quản trị & dữ liệu cá nhân (`/admin/`, `/account/`, `/api/admin/`, `/api/auth/`, `/api/account/`), kết hợp thẻ `<meta name="robots" content="noindex, nofollow">` cho các đường dẫn này.
- **Khai báo `Sitemap` động theo đúng `Origin` của request**: `Sitemap: https://<current-project-domain>/sitemap.xml`.

### 3.2. Quy chuẩn `/sitemap.xml` (3-in-1: Web + Image + Video)
- Khai báo đầy đủ 3 namespace chuẩn của Google:
  - `xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"`
  - `xmlns:image="http://www.google.com/schemas/sitemap-image/1.1"` (gắn `<image:image>` cho từng trang bộ phim)
  - `xmlns:video="http://www.google.com/schemas/sitemap-video/1.1"` (gắn `<video:video>` kèm `thumbnail_loc`, `title`, `description`, `player_loc`, `duration`, `publication_date` cho từng tập phim để xuất hiện trực tiếp trên tab **Video** của Google!)
- **Bảo vệ hiệu năng CSDL**: Cache danh mục phim đã xuất bản trong RAM theo `projectSlug` (`TTL = 120 giây`) và tự động xóa cache (`invalidateSeoCache()`) ngay khi thêm/sửa/xóa/đồng bộ phim.

---

## 4. Bộ Dữ Liệu Có Cấu Trúc Schema.org JSON-LD & Đa Ngôn Ngữ

Mỗi loại trang công khai bắt buộc xuất đúng khối `<script type="application/ld+json">`:
1. **Trang chủ (`/`)**:
   - `WebSite` kèm **`SearchAction`** (`target: "https://<domain>/?q={search_term_string}"`) — kích hoạt ô tìm kiếm Sitelinks trực tiếp trên Google, đồng bộ với `URLSearchParams('q')` trong SPA.
   - `ItemList` liệt kê top danh mục phim/nội dung mới nhất kèm đường dẫn canonical.
2. **Trang chi tiết bộ nội dung (`/movie/...`)**:
   - `TVSeries` (nếu nhiều tập) hoặc `Movie` (nếu phim lẻ) + `BreadcrumbList`.
   - **Trường `alternateName` đa ngôn ngữ**: Đưa toàn bộ tên bản địa hóa (`vi`, `en`, `zh`, `ja`, `ko`, `hmn`) vào mảng `alternateName` và `<meta name="keywords">` để khi người dùng tìm trên Google bằng **tên Tiếng Việt, Tiếng Anh hay tên gốc Tiếng Trung/Nhật/Hàn** đều khớp chính xác cùng 1 trang!
3. **Trang phát video (`/watch/...` & `/trending/...`)**:
   - `VideoObject` (`name`, `alternateName`, `description`, `thumbnailUrl`, `uploadDate`, `duration` chuẩn ISO-8601 `PT25M`, `embedUrl`, `inLanguage`) + `BreadcrumbList`.
4. **Khối `<noscript>` ngữ nghĩa (Wave-1 & Non-JS Crawler Fallback)**:
   - Chứa thẻ `<article>`, `<h1>`, danh sách tên đa ngôn ngữ, tóm tắt nội dung và danh sách `<a href="/watch/...">` của các tập phim — không ảnh hưởng 1px nào tới giao diện người dùng nhưng giúp bot không chạy JS (Bing, Cốc Cốc, DuckDuckGo, trình thu thập MXH) đọc trọn vẹn 100% cấu trúc liên kết nội bộ.

---

## 5. Tham Chiếu Triển Khai & Lưu Ý Khi Có Nginx Reverse Proxy (Docker / Render)
- Tầng Backend SSR, Robots, Video/Image Sitemap & JSON-LD: `backend/src/utils/seoEngine.js` & `backend/server.js`
- Tầng Client Slug & Live Meta Sync: `frontend/src/utils/seoClient.js`, `frontend/index.html`, `frontend/src/App.jsx`, `frontend/src/components/movie-detail/MovieDetailPage.jsx`
- **Bắt buộc trên Nginx (`docker/nginx.conf.template`)**:
  - Tuyệt đối **KHÔNG dùng `try_files $uri $uri/ /index.html;`** ở `location /` vì Nginx sẽ trả file `index.html` tĩnh cho cả `/sitemap.xml` (gây lỗi *"Loại: Không xác định / Sitemap is HTML"* trên Google Search Console) và bỏ qua toàn bộ SSR SEO của Backend!
  - Bắt buộc proxy `/sitemap.xml`, `/robots.txt` và `@backend` (`try_files $uri @backend;`) về Node.js (`127.0.0.1:5000`), đồng thời giữ nguyên `X-Forwarded-Proto` gốc từ Cloudflare/Render (`map $http_x_forwarded_proto $forwarded_proto`) để mọi URL `<loc>` trong `sitemap.xml` luôn là `https://`.
  - Trong `<video:video>`, thẻ `<video:player_loc>` phải khác URL trang `<loc>` (ví dụ thêm `?embed=1`) để vượt qua bộ kiểm tra Video Sitemap của Google.

---

## 6. Quy Trình Đưa Dự Án Lên Google Search Console & Bing (Checklist Vận Hành)

Mỗi khi triển khai một dự án / tên miền mới (ví dụ `flixgate.nexw.de`, `hhtq.nexw.de`):
1. **Kiểm tra nhanh 2 endpoint nền tảng**:
   - Mở `https://<domain>/robots.txt` ➔ xác nhận có dòng `Sitemap: https://<domain>/sitemap.xml`.
   - Mở `https://<domain>/sitemap.xml` ➔ xác nhận hiển thị danh sách `<url>`, `<image:image>`, `<video:video>`.
2. **Xác minh quyền sở hữu trên Google Search Console (Không cần sửa code / DNS)**:
   - Truy cập `https://search.google.com/search-console` ➔ **Thêm tài sản (Add property)** ➔ chọn ô **Tiền tố URL (URL Prefix)** và nhập `https://<domain>/` (ví dụ `https://flixgate.nexw.de/`).
   - Ở màn hình xác minh, chọn phương thức **Thẻ HTML (HTML tag)** ➔ copy riêng đoạn mã trong `content="МА_XAC_MINH"` (không lấy cả thẻ `<meta>`).
   - Vào trang quản trị dự án **Cài Đặt Hệ Thống (`/admin/settings` — Biến Môi Trường `.env`)** ➔ bấm **`+ Thêm biến`**:
     - `KEY`: `GOOGLE_SITE_VERIFICATION` (hỗ trợ điền nhiều mã cho nhiều domain cách nhau bởi dấu phẩy `,`, hoặc đặt riêng theo mã dự án `GOOGLE_SITE_VERIFICATION_HHTQ`)
     - `VALUE`: `<dán mã content vừa copy>` (ví dụ: `ma_flixgate,ma_hhtq`)
     - Bấm **Lưu thay đổi** (hệ thống tự nạp nóng `0ms` và đồng bộ cho các dự án).
   - Quay lại Google Search Console bấm **Xác minh (Verify)** ➔ Thành công ngay lập tức!
3. **Nộp Sitemap & Yêu cầu lập chỉ mục tức thì**:
   - Trong Google Search Console ➔ menu trái **Sơ đồ trang web (Sitemaps)** ➔ nhập `sitemap.xml` ➔ bấm **Gửi (Submit)**.
   - Trên thanh **Kiểm tra URL (URL Inspection)** ở đầu trang GSC, dán `https://<domain>/` và 1–2 link phim tiêu biểu ➔ bấm **Yêu cầu lập chỉ mục (Request Indexing)** để kích hoạt Googlebot quét ngay trong vài giờ đầu thay vì chờ tự nhiên nhiều ngày.
4. **Đồng bộ 1 chạm sang Bing / Cốc Cốc / DuckDuckGo / ChatGPT Search**:
   - Truy cập `https://www.bing.com/webmasters` ➔ chọn **Import from Google Search Console** ➔ đăng nhập tài khoản Google vừa xác minh ➔ Bing tự động nhập toàn bộ domain và `sitemap.xml` trong 30 giây (dữ liệu Bing đồng thời cấp nguồn tìm kiếm cho DuckDuckGo, Yahoo và tìm kiếm web AI).
