---
name: fe_guidelines
description: >-
  Danh mục quy chuẩn thiết kế giao diện Frontend, nút bo tròn công thái học, chọn ngôn ngữ cờ quốc gia, bảng dữ liệu, thanh cuộn mảnh và trải nghiệm đa thiết bị.
---

# Skill thiết kế giao diện Frontend cho FlixGate

## 1. Nút ưu tiên bo tròn
- Các nút hành động chính (Sign In, Sign Up, CTA Watch Now) và nút icon tròn (Theme toggle, Language Flag button) sử dụng bo tròn hoàn toàn `border-radius: var(--radius-full)`.

## 2. Nút chọn ngôn ngữ & Thuật toán Cờ Unicode Tự Động
- **Hiển thị trên nút chọn:** Chỉ hiển thị duy nhất icon lá cờ Emoji Unicode (ví dụ: `🇻🇳`, `🇬🇧`, `🇯🇵`).
- **Thuật toán chuyển đổi động:**
  - Nhận mã ISO-2 (quốc gia: `VN`, `GB`, `JP`, `CN`, `KR`... hoặc mã viết tắt ngôn ngữ: `VI`, `EN`, `JA`, `ZH`, `KO`).
  - Ánh xạ sang mã quốc gia và tính theo công thức độ bù Unicode: `127397 + ASCII`.
  - Không hardcode ảnh PNG/SVG tĩnh.
- **Ngoại lệ ngôn ngữ đặc thù:** Ngôn ngữ không thuộc ISO-2 quốc gia (ví dụ: Tiếng H'Mông `HMN`) được gán icon trực tiếp (`🌄`).
- **Khi click mở dropdown:** Hiển thị danh sách gồm: `[Lá cờ Emoji]` + `[Tên quốc gia/dân tộc]` (Ví dụ: `🇻🇳 Việt Nam`, `🇬🇧 United Kingdom / Global`, `🇯🇵 日本 (Japan)`...).

## 3. Modal & Popover
- Modal sử dụng glassmorphism với backdrop blur mờ ảo.
- Cho phép đóng bằng nút ✕ hoặc click ra vùng overlay bên ngoài (Light dismiss).
- Chi tiết kỹ thuật Native Popover API: [.agents/skills/FE/popover_modal_skill/SKILL.md](file:///d:/ICDingHoc/Project-2026/FlixGate/.agents/skills/FE/popover_modal_skill/SKILL.md)

## 4. Hiệu ứng & Animation
### Flow
- Button, link, icon có micro-animation hover và transform nhẹ nhàng.
- Chuyển đổi ngôn ngữ mượt mà không reload trang.
- Tự động fallback sang Tiếng Anh (`en`) nếu một cụm từ chưa có trong từ điển ngôn ngữ được chọn.


## 5. Sidebar trái (Scrollbar + Nút thu/phóng + Nút Hamburger Menu) 
- Chi tiết kỹ thuật & thiết kế chuẩn: [.agents/skills/FE/sidebar_controls_skill/SKILL.md](file:///d:/ICDingHoc/Project-2026/FlixGate/.agents/skills/FE/sidebar_controls_skill/SKILL.md)

## 6. Thanh tìm kiếm đa thiết bị (Breakpoint 520px & Mobile Search Full Header)
- Chi tiết kỹ thuật & thiết kế chuẩn: [.agents/skills/FE/search_bar_skill/SKILL.md](file:///d:/ICDingHoc/Project-2026/FlixGate/.agents/skills/FE/search_bar_skill/SKILL.md)

## 7. Modal Popover Native (HTML5 Popover API)
- Chi tiết kỹ thuật & thiết kế chuẩn: [.agents/skills/FE/popover_modal_skill/SKILL.md](file:///d:/ICDingHoc/Project-2026/FlixGate/.agents/skills/FE/popover_modal_skill/SKILL.md)

## 8. Thanh cuộn siêu mảnh 5px (Ultra-Thin 5px Scrollbar Song Song Dọc & Ngang)
- Chi tiết kỹ thuật & thiết kế chuẩn: [.agents/skills/FE/scrollbar_ultrathin_skill/SKILL.md](file:///d:/ICDingHoc/Project-2026/FlixGate/.agents/skills/FE/scrollbar_ultrathin_skill/SKILL.md)

## 9. Bộ lọc thời gian phân đoạn: Tất cả - Năm - Tháng - Ngày (Segmented Time Filter & Dynamic Pickers)
- Chi tiết kỹ thuật & thiết kế chuẩn: [.agents/skills/FE/time_filter_segmented_skill/SKILL.md](file:///d:/ICDingHoc/Project-2026/FlixGate/.agents/skills/FE/time_filter_segmented_skill/SKILL.md)

## 10. Thanh điều khiển co giãn & dính cuộn (.main_controls / Sticky Elastic Control Bar)
- Chi tiết kỹ thuật & thiết kế chuẩn: [.agents/skills/FE/sticky_elastic_controls_skill/SKILL.md](file:///d:/ICDingHoc/Project-2026/FlixGate/.agents/skills/FE/sticky_elastic_controls_skill/SKILL.md)

## 11. Bảng quản lý dịch vụ: Bộ lọc Portal 4 hướng, Sắp xếp chu kỳ & Sửa nhanh tại chỗ (Service Table Manager)
- Chi tiết kỹ thuật & thiết kế chuẩn: [.agents/skills/FE/service_table_manager_skill/SKILL.md](file:///d:/ICDingHoc/Project-2026/FlixGate/.agents/skills/FE/service_table_manager_skill/SKILL.md)

## 12. Nút bấm công thái học, Số mũ nổi & Cố định thanh công cụ 1 dòng linh hoạt (Ergonomic Buttons, Floating Badges & 1-Line Flex Toolbar)
- Chi tiết kỹ thuật & thiết kế chuẩn: [.agents/skills/FE/ergonomic_button_controls_skill/SKILL.md](file:///home/ubuntu/proxy-system/.agents/skills/FE/ergonomic_button_controls_skill/SKILL.md)
- Bao gồm quy chuẩn huy hiệu số mũ nổi tuyệt đối (`position: absolute; pointer-events: none;`), không chiếm diện tích ngang, và cơ chế responsive tự động thu nhỏ nhãn chữ về Icon-only để đảm bảo thanh công cụ luôn nằm gọn gàng trên 1 dòng duy nhất.

## 13. Huy hiệu co giãn đàn hồi đa tầng (Multi-Tier Elastic Badges & Non-Wrapping Card Header)
- Chi tiết kỹ thuật & thiết kế chuẩn: [.agents/skills/FE/multi_tier_elastic_badges_skill/SKILL.md](file:///home/ubuntu/proxy-system/.agents/skills/FE/multi_tier_elastic_badges_skill/SKILL.md)
- Cơ chế co rút gọn đa tầng theo thứ tự ưu tiên (Mức 1: WireGuard -> WG; Mức 2: Quốc gia -> Cờ + ISO; Mức 3: Loại -> Cư/DC; Mức 4: Rút gọn ISP) và phân tách rành mạch dòng 1 (header thuộc tính chính + nút thao tác) và dòng 2 (ISP + phân loại).


## 13. Hộp thoại xác nhận dùng chung duy nhất (Single Universal Confirm Modal)
- Toàn bộ hệ thống chỉ sử dụng 1 modal xác nhận duy nhất, truyền động mọi thông số qua `showConfirm({ title, message, icon, confirmText, cancelText, confirmBtnClass, onConfirm })`.
- Chi tiết kỹ thuật & thiết kế chuẩn: [.agents/skills/FE/universal_confirm_modal_skill/SKILL.md](file:///home/ubuntu/proxy-system/.agents/skills/FE/universal_confirm_modal_skill/SKILL.md)

