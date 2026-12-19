---
name: sticky_elastic_controls_skill
description: >-
  Quy chuẩn thanh công cụ điều khiển ghim cuộn (sticky) và co giãn đàn hồi lấp đầy không gian trên mọi kích thước màn hình.
---

# Kỹ Năng Thanh Điều Khiển Đa Năng Co Giãn & Dính Cuộn (`.main_controls` / Sticky Elastic Controls)

## 1. Nguyên Lý Kỹ Thuật Cốt Lõi

### A. Co Giãn Đàn Hồi Lấp Đầy 100% Không Gian (Elastic Full-Span)
- Container `.main_controls`: `display: flex; flex-wrap: wrap; align-items: center; width: 100%; box-sizing: border-box; gap: 8px;`.
- Mỗi nút `.menu_btn`: `flex: 1 1 160px; display: inline-flex; align-items: center; justify-content: center;`.
- Trên Desktop: Các nút tự dãn đều lấp trọn 100% bề ngang. Khi thu hẹp (Tablet/Mobile): tự chia cột cân đối (2x2, 3x2) hoặc full dòng (`flex: 1 1 100%`), không bao giờ để thừa khoảng trống lệch.
- Thanh tìm kiếm `.main_controls .search_bar`: `flex-grow: 1; min-width: 180px;`; ở màn hình `≤ 600px` đẩy xuống hàng cuối (`order: 10; width: 100%;`).

### B. Cơ Chế Cuộn Dính Đẩy Dạt (Sticky Scroll Push & Overflow Gotcha)
1. **Tọa độ dính chuẩn (Chạm dừng 0px dưới Header)**:
   - `position: sticky; top: var(--header-height, 60px); z-index: 40; backdrop-filter: blur(12px);`.
   - Thanh công cụ chỉ trượt đi khi toàn bộ container cha cuộn qua hoặc section kế tiếp ở dưới trồi lên đẩy nó đi.
2. **Cạm bẫy `overflow` ở thẻ cha (Critical Gotcha)**:
   - Bất kỳ thẻ tổ tiên nào (`html`, `body`, `.app-layout`, `.main-wrapper`) khai báo `overflow: hidden`, `overflow: auto`, `overflow: scroll` hoặc `overflow-x: hidden` sẽ **vô hiệu hóa hoàn toàn `position: sticky`** của phần tử con.
   - Bắt buộc giữ ngữ cảnh cuộn sạch trên các thẻ bao ngoài.

---

## 2. Cấu Trúc CSS Chuẩn

```css
.main_controls {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px;
  width: 100%;
  margin: 0 0 16px 0;
  padding: 10px 14px;
  background-color: var(--bg-card, #1e293b);
  border: 1px solid var(--border-color, #334155);
  border-radius: var(--radius-md, 8px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  position: sticky;
  top: var(--header-height, 60px);
  z-index: 40;
  backdrop-filter: blur(12px);
}

.menu_btn {
  flex: 1 1 160px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  padding: 8px 14px;
  height: 38px;
  border-radius: 6px;
  font-size: 13px;
  font-weight: 500;
  white-space: nowrap;
  transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
}

.menu_btn.active {
  background-color: var(--accent-color, #3b82f6);
  color: #ffffff;
  border-color: var(--accent-color, #3b82f6);
}
```
