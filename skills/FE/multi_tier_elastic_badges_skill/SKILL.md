---
name: multi_tier_elastic_badges_skill
description: Kỹ thuật thiết kế huy hiệu co giãn đàn hồi đa tầng (Multi-Tier Elastic Badges) theo thứ tự ưu tiên, chống tràn vỡ dòng trên thẻ card giao diện và tự động thích ứng với không gian hẹp.
---

# KỸ NĂNG HUY HIỆU CO GIÃN ĐÀN HỒI ĐA TẦNG (MULTI-TIER ELASTIC BADGES SKILL)

## 1. NGUYÊN LÝ THIẾT KẾ CỐT LÕI (CORE PRINCIPLES)

1. **Nguyên lý Luôn Nằm Trên 1 Dòng Duy Nhất (Single-Line Integrity)**:
   - Thanh tiêu đề thẻ (Card Header Row) là vị trí hiển thị các thuộc tính cốt lõi (Quốc gia, Giao thức, Stack mạng, Risk, Trạng thái hoạt động, Cụm nút công cụ thao tác).
   - Tuyệt đối không để huy hiệu tự do bẻ dòng (line-wrap) gây vỡ bố cục hoặc làm rớt 1 huy hiệu lẻ loi xuống dòng mới.
   - Sử dụng container flex với `flex-wrap: nowrap !important; overflow: hidden;` kết hợp kiểm soát kích thước động qua JavaScript và CSS.

2. **Cơ Chế Phân Cấp Ưu Tiên Co Rút Gọn (Prioritized Elastic Degradation)**:
   - Khi không gian màn hình rộng rãi: Hiển thị đầy đủ 100% tên gọi, nhãn chữ, icon và tên nhà mạng.
   - Khi không gian bị thu hẹp hoặc gặp tên dài: Tự động co rút theo thứ tự ưu tiên định trước từ bậc 1 đến bậc cao hơn cho đến khi vừa vặn trọn vẹn trên 1 dòng:
     - **Mức ưu tiên 1 (Co trước tiên)**: Thu gọn tên giao thức/công nghệ dài thành tên viết tắt phổ biến (ví dụ: `WireGuard` -> `WG`).
     - **Mức ưu tiên 2 (Co tiếp theo)**: Thu gọn tên quốc gia thành dạng chuẩn quốc tế: `Lá cờ + Mã ISO` (ví dụ: `🇯🇵 Nhật Bản` -> `🇯🇵 JP`, `🇺🇸 Hoa Kỳ` -> `🇺🇸 US`).
     - **Mức ưu tiên 3 (Co phân loại)**: Thu gọn nhãn phân loại (ví dụ: `Dân cư` -> `Cư` / `Res`, `Datacenter` -> `DC`).
     - **Mức ưu tiên 4 (Cắt bớt nội dung biến thiên dài)**: Đặt giới hạn `max-width` kèm dấu chấm lửng `text-overflow: ellipsis` cho các trường chuỗi động không cố định như tên Nhà Mạng (ISP / Organization).

3. **Nguyên lý Phân Dòng Cấu Trúc Rành Mạch (Structural Multi-Row Separation)**:
   - Không nhồi nhét quá nhiều thông tin thuộc các nhóm nghiệp vụ khác nhau vào cùng 1 dòng header:
     - **Dòng 1 (Đặc tính cốt lõi & Điều khiển)**: `[Cờ + Quốc Gia]` + `[Giao thức]` + `[IPv4/IPv6]` + `[Risk Score]` đứng cạnh cụm hành động `[Status]` + `[Action Buttons]`.
     - **Dòng 2 (Thông tin hạ tầng phụ trợ)**: `[Nhà mạng (ISP)]` + `[Loại Dân cư / Datacenter]`.
   - Giúp giao diện thông thoáng, ngăn nắp, dễ quét mắt nhìn và không bị xô lệch trên mọi độ phân giải.

---

## 2. QUY CHUẨN HTML & DATA-ATTRIBUTES (STANDARDIZED TEMPLATE)

Mỗi badge có khả năng co giãn phải chứa sẵn cả 2 phiên bản hiển thị trong `dataset`:

```html
<div class="purchased-header-row d-flex align-items-center justify-content-between gap-1 mb-1">
    <!-- Cụm huy hiệu co giãn bên trái -->
    <div class="purchased-header-badges">
        <!-- Badge Quốc gia: Cờ + Tên đầy đủ vs Cờ + Mã ISO -->
        <span class="badge bg-primary-subtle text-primary badge-country" 
              title="Nhật Bản" 
              data-full="🇯🇵 Nhật Bản" 
              data-compact="🇯🇵 JP">
            🇯🇵 Nhật Bản
        </span>

        <!-- Badge WireGuard: "WireGuard" vs "WG" -->
        <span class="badge bg-warning text-dark badge-wg" 
              title="WireGuard" 
              data-full='<i class="fas fa-shield-alt me-1"></i>WireGuard' 
              data-compact='<i class="fas fa-shield-alt me-1"></i>WG'>
            <i class="fas fa-shield-alt me-1"></i>WireGuard
        </span>

        <!-- Badge Cố định (Không co) -->
        <span class="badge bg-info-subtle text-info-emphasis badge-fixed">
            <i class="fas fa-globe me-1"></i>IPv4
        </span>
    </div>

    <!-- Cụm nút thao tác bên phải -->
    <div class="purchased-header-actions">
        <span class="badge bg-success">Online</span>
        <button class="btn btn-sm btn-outline-info p-1"><i class="fas fa-sync-alt"></i></button>
        <button class="btn btn-sm btn-outline-danger p-1"><i class="fas fa-trash-alt"></i></button>
    </div>
</div>

<!-- Dòng 2: Thông tin nhà mạng & phân loại riêng biệt -->
<div class="d-flex align-items-center flex-wrap gap-1 mb-2">
    <span class="badge bg-secondary-subtle text-dark"><i class="fas fa-network-wired me-1"></i>Datacamp Limited</span>
    <span class="badge bg-success-subtle text-success border border-success-subtle"><i class="fas fa-home me-1"></i>Dân cư</span>
</div>
```

---

## 3. QUY CHUẨN CSS (CONTAINER & OVERFLOW RULES)

```css
/* Container thanh huy hiệu header co giãn đàn hồi */
.purchased-header-badges {
    display: flex;
    align-items: center;
    flex-wrap: nowrap !important;
    gap: 4px;
    min-width: 0;
    flex: 1 1 auto;
    overflow: hidden;
}

.purchased-header-badges .badge {
    white-space: nowrap !important;
    flex-shrink: 1;
    font-size: 0.75rem;
    padding: 3px 6px;
    line-height: 1.25;
}

/* Các badge không được phép co */
.purchased-header-badges .badge-fixed {
    flex-shrink: 0 !important;
}

/* Cắt ngắn thông minh cho tên nhà mạng */
.purchased-header-badges .badge-isp {
    max-width: 140px;
    text-overflow: ellipsis;
    overflow: hidden;
}

/* Cụm nút công cụ bên phải luôn giữ nguyên kích thước */
.purchased-header-actions {
    display: flex;
    align-items: center;
    gap: 4px;
    flex-shrink: 0 !important;
    margin-left: auto;
    flex-wrap: nowrap !important;
}
```

---

## 4. THUẬT TOÁN CO GIÃN ĐA TẦNG JAVASCRIPT (MULTI-TIER ADAPTIVE JS)

```javascript
function adjustPurchasedCardBadges() {
    const cards = document.querySelectorAll('#purchasedList .col-card');
    cards.forEach(card => {
        const header = card.querySelector('.purchased-header-row');
        const badgeBox = card.querySelector('.purchased-header-badges');
        const actionsBox = card.querySelector('.purchased-header-actions');
        if (!header || !badgeBox) return;

        const wgEl = badgeBox.querySelector('.badge-wg');
        const countryEl = badgeBox.querySelector('.badge-country');

        // 1. Phục hồi trạng thái ban đầu (đầy đủ)
        if (wgEl && wgEl.dataset.full) wgEl.innerHTML = wgEl.dataset.full;
        if (countryEl && countryEl.dataset.full) countryEl.innerHTML = countryEl.dataset.full;

        const isOverflowing = () => {
            const availWidth = header.clientWidth - (actionsBox ? actionsBox.offsetWidth + 8 : 0);
            return badgeBox.scrollWidth > availWidth || (badgeBox.offsetWidth > availWidth);
        };

        if (!isOverflowing()) return;

        // Mức 1: Thu gọn WireGuard -> "WG"
        if (wgEl && wgEl.dataset.compact) {
            wgEl.innerHTML = wgEl.dataset.compact;
            if (!isOverflowing()) return;
        }

        // Mức 2: Thu gọn Quốc gia -> "Lá cờ + Mã ISO"
        if (countryEl && countryEl.dataset.compact) {
            countryEl.innerHTML = countryEl.dataset.compact;
            if (!isOverflowing()) return;
        }
    });
}

// Tự động kích hoạt sau render và khi đổi kích thước màn hình
window.addEventListener('resize', () => {
    if (window.currentUserProxySubTab === 'purchased') {
        adjustPurchasedCardBadges();
    }
});
```

---

## 5. CHECKLIST KIỂM THỬ & CHỐNG REGRESSION
- [x] Trên màn hình lớn (`col-xl-4` hoặc `col-xxl-3`), tất cả tên gọi hiển thị đầy đủ nguyên bản.
- [x] Khi màn hình thu hẹp, `WireGuard` thu gọn thành `WG` trước tiên.
- [x] Nếu vẫn chật, tên quốc gia thu gọn thành `Lá cờ + Mã ISO` (ví dụ `🇯🇵 JP`).
- [x] Dòng 2 chứa `Nhà mạng (ISP)` và `Dân cư / Datacenter` luôn đứng riêng biệt, không chèn ép dòng 1.
- [x] Không bao giờ bị bẻ rớt 1 badge lẻ loi xuống dòng mới.
- [x] Toàn bộ tính năng tương thích song ngữ (VI / EN) và không làm mất các icon thao tác.

