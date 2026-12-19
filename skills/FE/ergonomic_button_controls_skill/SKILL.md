---
name: ergonomic_button_controls_skill
description: Quy chuẩn thiết kế nút bấm công thái học (Ergonomic Buttons & Controls), nút Icon-Only, số mũ nổi, co giãn 1 dòng và thẻ thống kê Gradient Glassmorphism.
---

# KỸ NĂNG THIẾT KẾ NÚT BẤM CÔNG THÁI HỌC & ICON CONTROLS

## 1. Nguyên Lý Thiết Kế Cốt Lõi
1. **Quy tắc Icon-Only**: Các nút hành động phổ biến (`↻` Làm mới, `🔍` Tìm kiếm, `✕` Xóa/Đóng, `⚙️` Cài đặt) chỉ hiển thị icon hoặc tự động ẩn nhãn chữ trên màn hình nhỏ.
2. **Prefix Icon Cho Bộ Lọc (`select`)**: Trang bị prefix icon bên trái (`👥` vai trò, `🎯` trạng thái) giúp nhận diện tức thì.
3. **Tooltip Đa Ngôn Ngữ Bắt Buộc**: Mọi nút Icon-Only bắt buộc có `title` / `data-i18n-title` và `aria-label` qua `t('key')` thuần khiết 1 ngôn ngữ.
4. **Nút Thao Tác Ngữ Cảnh Trên Header**: Chỉ hiển thị khi đang ở đúng trang/view đó (`currentView === '...'`) và ẩn khi chuyển trang.

---

## 2. Kích Thước Đa Thiết Bị & Hiệu Ứng Aura Glow
- **3 bậc kích thước**:
  - `> 1500px`: Cao `34-36px`, Icon-Only `34x34px`, font `13px`.
  - `520px - 1500px`: Cao `30-32px`, Icon-Only `32x32px`, font `12px`.
  - `< 520px`: Cao `24-26px`, Icon-Only `24x24px`, font `11px`.
- **Aura Glow & Hover Synergy**:
  - Thường: `filter: drop-shadow(0 0 6px rgba(255, 68, 0, 0.4))`.
  - Hover: `transform: translateY(-2px) scale(1.08); background: rgba(239,68,68,0.15); border-color: #ef4444; color: #ef4444; filter: drop-shadow(0 0 12px rgba(234,179,8,0.85));`.
  - Active: `transform: scale(0.92)`.
- **Chuyển tiếp chống giật (Crossfade)**: Khi đổi ngôn ngữ hoặc Theme Sáng/Tối, giảm `opacity: 0.7` trong `200ms` rồi phục hồi `opacity: 1`.

---

## 3. Số Mũ Nổi Trên Nút (Floating Zero-Space Badge)
1. **Không chiếm chiều ngang**: Nút cha `position: relative; overflow: visible;`. Badge định vị tuyệt đối `position: absolute; top: -7px; right: -5px;`.
2. **Xuyên click**: `pointer-events: none !important;`.
3. **Kích thước chuẩn**: `min-width: 16px; height: 16px; font-size: 0.58rem; padding: 2px 4px; border-radius: 9999px;`. Đơn vị dài rút gọn (`1.17 GB` -> `1.17G`).

---

## 4. Khóa 1 Dòng & Tự Động Thu Nhỏ Về Icon (1-Line Flexible Collapse)
1. Khung chứa nhóm nút: `flex-wrap: nowrap !important; overflow-x: auto; scrollbar-width: thin;`.
2. Bọc nhãn chữ trong `<span class="btn-text">...</span>`, giữ nguyên thẻ `<i class="..."></i>` và `data-i18n-title`.
3. **Media Queries thu gọn lũy tiến**:
   - `≤ 1000px`: Ẩn `.btn-text` của nút phụ/chế độ (`.proxy-mode-btn .btn-text { display: none !important; }`).
   - `≤ 768px` (hoặc `≤ 520px` cho sub-tabs ngắn): Ẩn toàn bộ `.btn-text` về **Icon-only**, đảm bảo dãy nút luôn nằm trên **1 dòng duy nhất**.

---

## 5. Thẻ Thống Kê & Bộ Lọc Gradient (Ultra Stat Cards `.stats` / `.stat`)
- **Bố cục**: `.stats { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 14px; }`.
- **Bảng màu chuẩn**:
  - Card 1 (Blue): `--c1a: #2f5bea; --c1b: #5b8def;`
  - Card 2 (Green): `--c2a: #0b8a63; --c2b: #22b985;`
  - Card 3 (Orange): `--c3a: #c4700a; --c3b: #eaa20f;`
  - Card 4 (Red): `--c4a: #d4352b; --c4b: #f26a4f;`
- **Hiệu ứng**: Vầng sáng tròn `.stat::before`, vệt sáng quét ngang `.stat::after` khi hover, hộp icon kính mờ `.stat .ico` (`backdrop-filter: blur(6px)`), đếm số mượt `animateNum(el, toVal)` (Cubic ease-out 600ms).
- **Responsive 3 tầng**: `≤ 1000px` thu gọn padding/font; `≤ 759px` ẩn `.lbl` giữ 1 hàng; `≤ 440px` xếp dọc `flex-direction: column`.
