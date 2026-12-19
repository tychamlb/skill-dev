---
name: search_bar_skill
description: >-
  Quy chuẩn thanh tìm kiếm đa thiết bị với hiệu ứng focus mượt, nút xóa nhanh và tự động mở rộng thông minh ở breakpoint 520px trên di động.
---

# Kỹ Năng Thiết Kế Thanh Tìm Kiếm Đa Thiết Bị: Breakpoint 520px & Full-Header Mobile

## 1. Nguyên Lý Thiết Kế & Responsive Breakpoint 520px
- **Màn hình lớn (`> 520px` - Desktop & Tablet)**:
  - Thanh tìm kiếm viên thuốc (`.search-container`, `border-radius: 15px`, `max-width: 350px`) nằm ở trung tâm Header (`.topbar__center`).
  - Micro-interaction khi focus: chữ thụt lề (`padding-left: 32px`), icon kính lúp/địa cầu trượt hiện ra (`opacity: 1; transform: translateY(-50%) scale(1)`).
  - Nút kính lúp Mobile (`.mobile-search-btn`) **ẩn hoàn toàn** (`display: none !important;`).
- **Màn hình nhỏ (`≤ 520px` - Mobile)**:
  - Thanh tìm kiếm dài mặc định **ẩn hoàn toàn** (`.search-container:not(.show) { display: none !important; }`).
  - Hiện nút kính lúp tròn `.mobile-search-btn` (`display: flex !important;`) ở cụm tác vụ bên phải (`.topbar__right`).

---

## 2. Chế Độ Tìm Kiếm Mobile Tràn Toàn Bộ Header (Full-Header Search)
Khi người dùng bấm vào `.mobile-search-btn` trên màn hình `≤ 520px`:
1. **Chiếm trọn Header (`100%`)**: `.topbar__center.mobile-search-full` mở rộng `flex: 1 1 100% !important; width: 100% !important; padding: 0 !important;`.
2. **Ẩn các cụm khác**: Ẩn hoàn toàn `.topbar__left` (Hamburger, Logo) và `.topbar__right` (Ngôn ngữ, Theme, Tài khoản).
3. **Nút Quay Về (`←` `.search-back-btn`)**: Đặt ở đầu bên trái thanh tìm kiếm; khi bấm (hoặc nhấn `ESC`) sẽ đóng tìm kiếm Mobile và khôi phục đầy đủ Header.
4. **Tự động Focus**: Gọi `input.focus()` ngay khi mở.

---

## 3. CSS Cốt Lõi

```css
.mobile-search-btn { display: none !important; }

@media (max-width: 520px) {
  .search-container:not(.show) { display: none !important; }
  .mobile-search-btn { display: flex !important; }
  .topbar__center.mobile-search-full {
    flex: 1 1 100% !important; width: 100% !important; max-width: 100% !important; padding: 0 !important;
  }
  .topbar__center.mobile-search-full .search-container.show {
    display: flex !important; width: 100% !important; max-width: 100% !important;
    border-radius: 9999px; z-index: 100;
  }
}
```
