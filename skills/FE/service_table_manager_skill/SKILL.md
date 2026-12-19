---
name: service_table_manager_skill
description: "Đặc tả chuẩn mực cấu trúc bảng quản lý dịch vụ & quản trị: Card container bo góc 12px, cụm Tiêu đề + Badge đếm bo tròn + Nút Phóng to/Thu gọn 4 góc [⛶] 26x26px, Portal Dropdown định vị 4 hướng (Dưới > Phải > Trái > Trên) cách nút 1px cách mép 2px, sắp xếp chu kỳ 3 nấc và Inline Edit tại chỗ."
---

# SERVICE TABLE MANAGER SKILL (QUY CHUẨN BẢNG DỊCH VỤ & QUẢN TRỊ)

## 1. Cấu Trúc Vùng Chứa & Header Bảng
- **Card Container**: Bo góc `12px`, viền mờ `rgba(255,255,255,0.08)`, cuộn nội bộ co giãn (`max-height: 220px` ⇋ `350px` với `transition: max-height 0.25s ease-in-out`), `thead` cố định (`position: sticky; top: 0; z-index: 10`).
- **Cụm Tiêu đề (`Header Title Group`)**:
  - **Tiêu đề**: `font-size: 15px; font-weight: 800; color: var(--text-primary)`, không chèn icon/emoji thừa.
  - **Badge đếm (`.table-count-badge`)**: Bo tròn `border-radius: 50%; min-width: 24px; height: 24px`, nền gradient indigo/violet thích ứng Dark/Light mode.
  - **Nút Mở rộng 4 góc (`.table-expand-btn`)**: `28x28px`, `border-radius: 7px`, hiển thị SVG 4 góc bung ra (mở rộng) hoặc chụm vào (thu gọn).
- **Quick Tips Toolbar**: 3 badge hướng dẫn nhanh (`↕️ Sắp xếp cột`, `🌐 Lọc thông minh`, `⚡ Click đúp sửa nhanh`).

---

## 2. Quy Chuẩn Bố Cục Cột, Căn Lề & Huy Hiệu Tương Tác
1. **Padding & `<colgroup>`**:
   - `th, td`: `padding: 10px 10px; vertical-align: middle; white-space: nowrap;`.
   - Cột thông tin chính (Tên, Email, Tài nguyên): `width: auto; text-align: left`.
   - Cột thuộc tính ngắn & Thao tác (`Role`, `Status`, `Sessions`, `Actions`): **Bắt buộc căn giữa đồng bộ cả `<th>` và `<td>`** (`text-align: center`, `justify-content: center`), độ rộng cố định vừa vặn (`100px - 150px`).
2. **Chỉ Báo Sắp Xếp (Sort Indicator)**:
   - Tuyệt đối không chèn text cứng `(A-Z / Z-A)` vào `<th>`. Chỉ hiển thị ký hiệu `↑`, `↓` hoặc `↕`; chi tiết ngữ nghĩa đặt trong `title` qua `t('...')`.
3. **Huy Hiệu Vai Trò & Trạng Thái (`.user-role-badge`, `.status-badge`)**:
   - Mặc định: Chỉ hiện SVG icon hoặc chấm tròn (`status-dot`), ẩn nhãn chữ (`max-width: 0; opacity: 0`).
   - Khi Hover: Trượt mở rộng nhãn chữ (`max-width: 100px; opacity: 1; transition: 0.24s`).
   - Khi Double-click: Kích hoạt đổi nhanh vai trò/trạng thái (nếu vượt qua kiểm tra an toàn).

---

## 3. Định Vị Dropdown Lọc Portal 4 Hướng (`calculateSmartPosition`)
- Render trực tiếp vào `document.body` (`position: fixed; z-index: 99999`) để không bị cắt bởi `overflow` của bảng.
- **Thứ tự ưu tiên**: `Dưới (bottom) > Phải (right) > Trái (left) > Trên (top)`.
- **Khoảng cách chuẩn**: Cách nút kích hoạt đúng **`1px`** (`gap = 1`), cách 4 mép màn hình tối thiểu **`2px`** (`pad = 2`), `width: 240px`, `minHeight: 200px`.
- Nút đóng trong Dropdown dùng `.filter-portal-close-btn` (`22x22px`, xoay 90° đỏ `#ff0000` khi hover theo chuẩn `popover_modal_skill`).

---

## 4. Inline Editing & Kiểm Soát An Toàn (`Action Permission Guards`)
- **Inline Editing**: `onDoubleClick` vào ô dữ liệu -> `focus()` + `select()`. Nhấn `Enter`/`onBlur` để lưu (Optimistic Update), nhấn `Escape` để hủy.
- **Bảo vệ 2 tầng (FE + BE)**:
  1. **Tài khoản bản thân (`isSelf`)**: Vô hiệu hóa đổi vai trò, khóa hoặc xóa chính mình (`disabled`, nhãn `(Bạn)`, tooltip giải thích).
  2. **Quản trị viên duy nhất (`isLastAdmin`)**: Vô hiệu hóa hạ quyền, khóa hoặc xóa khi `totalAdmins <= 1`.
  3. **CSS `.disabled` / `:disabled`**: `opacity: 0.38; filter: grayscale(0.8); cursor: not-allowed !important; pointer-events: auto;` (giữ `pointer-events: auto` để hiện tooltip giải thích lý do cấm).
