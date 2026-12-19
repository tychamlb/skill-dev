---
name: universal_confirm_modal_skill
description: >-
  Quy chuẩn sử dụng một hộp thoại xác nhận dùng chung duy nhất toàn hệ thống qua hàm showConfirm thay cho confirm mặc định của trình duyệt.
---

# Kỹ Năng Hộp Thoại Xác Nhận Dùng Chung Duy Nhất (`showConfirm`)

## 1. Nguyên Tắc Cốt Lõi: "1 Hệ Thống - 1 Hộp Thoại Xác Nhận"
- **Bắt buộc**: Toàn bộ hệ thống chỉ sử dụng **1 cơ chế xác nhận duy nhất** qua hàm `showConfirm(options)` (đặt tại `public/static/js/admin/common.js` và `public/static/js/common.js`).
- **Nghiêm cấm**:
  - ❌ Tự viết thêm `<div class="modal" id="delete...Modal">` riêng cho từng chức năng.
  - ❌ Gọi trực tiếp `window.confirm()` gốc của trình duyệt trong code nghiệp vụ.

---

## 2. Kiến Trúc 3 Tầng Dự Phòng (3-Tier Fallback)
1. **Tầng 1 (Ưu tiên)**: **SweetAlert2 (`Swal.fire`)** — giao diện hiện đại, hỗ trợ HTML, icon động và nút hủy/xác nhận rõ ràng.
2. **Tầng 2 (Dự phòng DOM)**: **Bootstrap Universal Modal (`#confirmModal`)** — tự động mount idempotent vào `#admin-modals-root` qua `ensureUniversalConfirmModalMounted()`.
3. **Tầng 3 (Tối hậu)**: Native `window.confirm()` khi mất CDN.

---

## 3. Cú Pháp Sử Dụng Chuẩn

```javascript
showConfirm({
    title: t('confirmDeleteTitle', 'Xóa bản ghi?'),
    message: t('confirmDeleteMsg', 'Thao tác này không thể hoàn tác.'),
    icon: 'fas fa-trash-alt text-danger', // hoặc 'warning', 'info'
    confirmText: t('btnDelete', 'Xóa'),
    cancelText: t('btnCancel', 'Hủy'),
    confirmBtnClass: 'btn-danger', // 'btn-danger' | 'btn-warning' | 'btn-primary'
    onConfirm: async () => {
        await executeDeleteItem(itemId);
    }
});
```
*(Hỗ trợ tương thích ngược dạng ngắn: `showConfirm(message, callback)` hoặc trả về `Promise<boolean>` khi không truyền `onConfirm`).*
