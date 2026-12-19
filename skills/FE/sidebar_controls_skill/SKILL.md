---
name: sidebar_controls_skill
description: >-
  Quy chuẩn thiết kế Sidebar điều hướng bên trái với thanh cuộn ẩn mượt mà và cơ chế thu phóng công thái học.
---

# Kỹ Năng Thiết Kế Sidebar Trái: Thanh Cuộn Vô Hình & Thu Phóng Công Thái Học

## 1. Nguyên Lý & Giải Pháp Kỹ Thuật Cốt Lõi

### A. Ẩn Thanh Cuộn Nhưng Vẫn Cuộn Mượt Mà (`.hide-scrollbar`)
```css
.hide-scrollbar {
  overflow-y: auto;
  overscroll-behavior-y: contain;
  scrollbar-width: none; /* Firefox */
  -ms-overflow-style: none; /* IE/Edge */
}
.hide-scrollbar::-webkit-scrollbar { display: none; }
```

### B. Nút Quai Bấm Mép Sidebar & Aura Glow
- **Floating Edge Tab (`.btn-sidebar-edge-toggle`)**: `position: fixed; top: 50%; left: <sidebarWidth>; transform: translateY(-50%); z-index: 105; border-radius: 0 8px 8px 0;`.
- **Aura Glow**: Mặc định `filter: drop-shadow(0 0 6px rgba(255, 68, 0, 0.4))`. Khi hover: phóng nhẹ `scale(1.08)`, viền/chữ đỏ `#ef4444`, hào quang vàng `filter: drop-shadow(0 0 12px rgba(234, 179, 8, 0.85))`.
- **Mũi tên xoay 180°**: Dùng `transform: rotate(180deg); transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1);` thay vì đổi icon.

### C. Kích Thước & Căn Giữa Khi Thu Gọn (Icon-only Mode)
- **Chiều rộng Sidebar**:
  - Desktop (`> 900px`): Mở rộng `256px` | Thu gọn `80px`.
  - Tablet (`520px – 900px`): Drawer rộng `250px`.
  - Mobile nhỏ (`< 520px`): Drawer rộng `220px` (tối ưu thao tác ngón cái, vẫn thấy backdrop phía sau).
- **Icon Container cố định `24x24px`**: `width: 24px; height: 24px; flex-shrink: 0;` giúp icon luôn đứng tâm, không giật khi ẩn/hiện chữ.
- **Nút khi thu gọn**: Chuyển thành khối tròn/vuông `width: 44px; height: 44px; margin: 0 auto; justify-content: center; border-radius: 50%;`.

### D. Khung Nút Viên Thuốc & Hiệu Ứng Hover Ấm (`li.nav-item`)
- `li.nav-item`: `border-radius: 48px 0 0 48px;`. Khi hover chuyển nền vàng kem nhạt (`#FFF2C6` trên Light, `rgba(255, 242, 198, 0.12)` trên Dark).
- `li.nav-item a`: `border-radius: 48px;`. Khi hover chữ/icon đổi sang đỏ `#e50914` và dịch phải `transform: translateX(4px)`.

---

## 2. Phân Tách Hành Vi Desktop vs Mobile Drawer
1. **Desktop (`> 900px`)**: Cho phép thu gọn/mở rộng (`80px` ⇋ `256px`) qua nút quai bấm mép phải.
2. **Mobile / Tablet (`≤ 900px`)**:
   - Ẩn nút quai bấm (`display: none !important;`), chỉ mở qua nút Hamburger `☰` trên Header.
   - Chế độ Drawer (`position: fixed; z-index: 150 !important;`) kèm Backdrop (`z-index: 140`).
   - Luôn hiển thị đầy đủ **Icon + Tên chữ** (`.nav-item-text { display: inline-block !important; }`), không thu nhỏ icon-only trên Mobile.
