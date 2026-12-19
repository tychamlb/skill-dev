---
name: popover_modal_skill
description: >-
  Quy chuẩn thiết kế Modal sử dụng Native HTML5 Popover API trên Top Layer (popover=auto), nút đóng đối xứng xoay đỏ 90 độ, khử thanh cuộn thừa và phân cấp theo thư mục chức năng.
---

# Kỹ Năng Thiết Kế Modal Popover Native & Phân Cấp Modal Theo Domain

## 1. Nguyên Lý & Kỹ Thuật Cốt Lõi

### A. Native HTML5 Popover API & Top Layer
- **Không cần JS điều khiển cơ bản**: Nút mở gắn `popovertarget="modalId"`, khung modal gắn `popover="auto"`.
- **Top Layer**: Phần tử modal tự động nổi trên tầng cao nhất của trình duyệt, không bị đè bởi bất kỳ `z-index` nào.
- **Light Dismiss**: Tự động đóng khi nhấn `ESC` hoặc click ra ngoài vùng modal (`::backdrop`).
- **Backdrop Blur**: `.modal-card::backdrop { background: rgba(0, 0, 0, 0.78); backdrop-filter: blur(8px); }`.

### B. Khử Thanh Cuộn Thừa (Zero Vertical Scrollbar)
- Thiết lập chiều cao tự co giãn: `height: auto; max-height: 94vh; overflow-y: auto;`.
- **Compact Spacing**: `.modal-content-area { padding: 16px 22px 20px; }`, khoảng cách form `gap: 10px`, `label - input` `gap: 4px`, input/button padding `8px - 9px`.

### C. Nút Đóng `✕` Đối Xứng & Hover Đỏ Xoay 90°
- **Vị trí**: Nằm trong `.modal-header-tabs` (`display: flex; justify-content: space-between; align-items: center;`), căn phải tự động (`margin-left: auto`).
- **Trạng thái thường**: `width: 30px; height: 30px; border-radius: 50%; background: var(--bg-tertiary); border: 1px solid var(--border-color); color: var(--text-muted);`.
- **Hover & Active**:
  ```css
  .popover-close-btn:hover, .close-btn:hover, .modal-close-btn:hover {
    color: #ff0000;
    border-color: #ef4444;
    background-color: rgba(239, 68, 68, 0.12);
    transform: rotate(90deg);
    box-shadow: 0 2px 10px rgba(239, 68, 68, 0.25);
  }
  .popover-close-btn:active { transform: scale(0.9) rotate(90deg); }
  ```

### D. Quy Tắc Footer: TUYỆT ĐỐI KHÔNG Tạo Nút "Đóng" Ở Footer
- Đóng modal CHỈ bằng: nút `✕` (`popover-close-btn`) ở header, phím `ESC`, hoặc click ra ngoài backdrop.
- **Nghiêm cấm** thêm nút `Đóng` / `Close` vào `modal-footer`.
- `modal-footer` (nếu cần) CHỈ chứa các nút hành động nghiệp vụ chính (`Lưu`, `Xác nhận`, `Xóa`). Modal chỉ xem thông tin thì KHÔNG có footer.

---

## 2. Phân Cấp Modal Theo Domain Chức Năng (Feature-Scoped Modals)

> [!CAUTION]
> **CHỐNG THIÊN KIẾN DỒN CODE VÀO 1 FILE (ANTI-MONOLITH BIAS):**
> Nghiêm cấm gộp toàn bộ modal của các phân hệ khác nhau vào một file duy nhất.

1. **Thư mục nào sở hữu nghiệp vụ thì sở hữu Modal đó**:
   - `public/static/js/admin/proxies/`: `adminModal`, `wireguardModal`, `editSoldModal`.
   - `public/static/js/admin/users/`: `userProxiesModal`, `userSessionsModal`, `editRoleModal`, `deviceModal`.
   - `public/static/js/admin/nodes/`: `speedModal`, `nodeSecurityRulesModal`, `assignedFeModal`, `changeBeModal`.
   - `public/static/js/admin/discount/`: `discountModal`.
   - `public/static/js/admin/domains/`: `domainConfigModal`.
2. **Khung chứa gốc (`#admin-modals-root`)**:
   - Mỗi phân hệ tự chèn một wrapper độc lập bên trong `#admin-modals-root` (ví dụ: `#proxy-modals-wrapper`, `#user-modals-wrapper`), hoạt động song song, không bao giờ ghi đè (`overwrite`) lẫn nhau.

---

## 3. Quy Chuẩn Nạp Idempotent (`ensure<Feature>ModalsMounted`)

Mọi module chức năng **bắt buộc nạp tự động Idempotent** trước khi gọi `bootstrap.Modal.getOrCreateInstance(modalEl).show()`:

```javascript
function ensureFeatureModalsMounted() {
    if (document.getElementById('featureMainModal')) return;
    let container = document.getElementById('admin-modals-root');
    if (!container) {
        container = document.createElement('div');
        container.id = 'admin-modals-root';
        (document.body || document.documentElement).appendChild(container);
    }
    let wrapper = document.getElementById('feature-modals-wrapper');
    if (!wrapper) {
        wrapper = document.createElement('div');
        wrapper.id = 'feature-modals-wrapper';
        container.appendChild(wrapper);
    }
    wrapper.innerHTML = `
        <div class="modal fade" id="featureMainModal" tabindex="-1" aria-hidden="true">
            <div class="modal-dialog modal-dialog-centered">
                <div class="modal-content border-0 shadow rounded-4 overflow-hidden shadow-lg">
                    <div class="modal-header bg-primary text-white border-0 d-flex align-items-center justify-content-between">
                        <h5 class="mb-0 fw-bold"><span data-i18n="featureModalTitle">Tiêu đề</span></h5>
                        <button type="button" class="popover-close-btn" data-bs-dismiss="modal" aria-label="Close">✕</button>
                    </div>
                    <div class="modal-body p-4 bg-white"><!-- Form --></div>
                </div>
            </div>
        </div>`;
    if (typeof applyLang === 'function') applyLang();
}
```
