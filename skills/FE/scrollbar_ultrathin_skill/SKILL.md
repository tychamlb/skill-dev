---
name: scrollbar_ultrathin_skill
description: >-
  Quy chuẩn thanh cuộn siêu mảnh 5px đồng bộ thẩm mỹ cho bảng dữ liệu, danh sách và hộp thoại trên cả giao diện Sáng và Tối.
---

# Kỹ Năng Thiết Kế Thanh Cuộn Siêu Mảnh (Ultra-Thin 5px Scrollbar)

## 1. Thông Số Kỹ Thuật Chuẩn
- **Độ dày (Dọc & Ngang)**: **`5px`** (`width: 5px; height: 5px;`).
- **Màu con trượt (Thumb)**: `rgba(99, 102, 241, 0.25)`, bo góc `border-radius: 3px`.
- **Khi Hover**: `rgba(99, 102, 241, 0.45)`.
- **Rãnh cuộn (Track)**: `background: transparent`.
- **Cross-Browser**: Kết hợp `::-webkit-scrollbar` (Chrome/Safari/Edge) và `scrollbar-width: thin; scrollbar-color: rgba(99, 102, 241, 0.25) transparent;` (Firefox).

---

## 2. Mã Nguồn CSS Tái Sử Dụng (`.custom-scrollbar`, `.custom-table-scrollbar`)

```css
.custom-scrollbar::-webkit-scrollbar,
.custom-table-scrollbar::-webkit-scrollbar,
html::-webkit-scrollbar,
body::-webkit-scrollbar,
.modal-card::-webkit-scrollbar {
  width: 5px;
  height: 5px;
}

.custom-scrollbar::-webkit-scrollbar-track,
.custom-table-scrollbar::-webkit-scrollbar-track,
html::-webkit-scrollbar-track,
body::-webkit-scrollbar-track,
.modal-card::-webkit-scrollbar-track {
  background: transparent;
}

.custom-scrollbar::-webkit-scrollbar-thumb,
.custom-table-scrollbar::-webkit-scrollbar-thumb,
html::-webkit-scrollbar-thumb,
body::-webkit-scrollbar-thumb,
.modal-card::-webkit-scrollbar-thumb {
  background: rgba(99, 102, 241, 0.25);
  border-radius: 3px;
}

.custom-scrollbar::-webkit-scrollbar-thumb:hover,
.custom-table-scrollbar::-webkit-scrollbar-thumb:hover,
html::-webkit-scrollbar-thumb:hover,
body::-webkit-scrollbar-thumb:hover,
.modal-card::-webkit-scrollbar-thumb:hover {
  background: rgba(99, 102, 241, 0.45);
}

.custom-scrollbar,
.custom-table-scrollbar,
html,
body,
.modal-card {
  scrollbar-width: thin;
  scrollbar-color: rgba(99, 102, 241, 0.25) transparent;
}
```

---

## 3. Quy Tắc Chiều Cao Động Theo Viewport Cho Dropdown Menu
Đối với các menu thả xuống (`.dropdown-menu`, `.portal-filter-dropdown`), không đặt `max-height` cứng gây cuộn thừa trên màn hình lớn; sử dụng:
```css
max-height: calc(100vh - var(--header-height, 60px) - 10px);
overflow-y: auto;
overscroll-behavior-y: contain;
```
