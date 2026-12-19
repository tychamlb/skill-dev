---
name: time_filter_segmented_skill
description: >-
  Quy chuẩn bộ lọc thời gian phân đoạn Tất cả - Năm - Tháng - Ngày kết hợp bộ chọn khoảng thời gian động.
---

# Kỹ Năng Thiết Kế Bộ Lọc Thời Gian Phân Đoạn (Segmented Time Filter)

## 1. Nguyên Lý Hoạt Động (UI/UX)
Bộ lọc thời gian dạng **Segmented Control / Tab Switcher** kết hợp **Dynamic Picker Inputs**:
- **4 Mức độ chi tiết (Granularity)**:
  1. **Tất cả (`all`)**: Hiển thị toàn bộ dữ liệu (`{ period: 'all', value: null }`).
  2. **Năm (`year`)**: Hiển thị `<select>` chọn Năm (`{ period: 'year', value: '2026' }`).
  3. **Tháng (`month`)**: Hiển thị `<input type="month">` định dạng `YYYY-MM` (`{ period: 'month', value: '2026-10' }`).
  4. **Ngày (`day`)**: Hiển thị `<input type="date">` định dạng `YYYY-MM-DD` (`{ period: 'day', value: '2026-10-17' }`).
- **Quy tắc hiển thị**: Chỉ hiện đúng picker tương ứng với tab đang chọn, ẩn các picker còn lại (`.hidden { display: none !important; }`). Khi chọn `all`, ẩn toàn bộ picker.
- **Đa ngôn ngữ**: Toàn bộ nhãn tab (`filter_time_all`, `filter_time_year`, `filter_time_month`, `filter_time_day`) bắt buộc dùng `t('key')` độc lập, không trộn 2 ngôn ngữ trong cùng một phần tử.

---

## 2. Cấu Trúc HTML & CSS Cốt Lõi

```html
<div class="time-filter-wrapper">
  <div class="filter-tabs" role="tablist">
    <button type="button" class="tab-btn active" data-period="all" data-i18n="filter_time_all">Tất cả</button>
    <button type="button" class="tab-btn" data-period="year" data-i18n="filter_time_year">Năm</button>
    <button type="button" class="tab-btn" data-period="month" data-i18n="filter_time_month">Tháng</button>
    <button type="button" class="tab-btn" data-period="day" data-i18n="filter_time_day">Ngày</button>
  </div>
  <div class="filter-inputs">
    <div class="picker-group hidden" id="picker-year"><select id="select-year" class="form-input"></select></div>
    <div class="picker-group hidden" id="picker-month"><input type="month" id="select-month" class="form-input"></div>
    <div class="picker-group hidden" id="picker-day"><input type="date" id="select-date" class="form-input"></div>
  </div>
</div>
```

```css
.time-filter-wrapper { display: inline-flex; align-items: center; gap: 12px; flex-wrap: wrap; }
.filter-tabs {
  display: inline-flex; background: var(--bg-tab-container, #f1f5f9);
  padding: 4px; border-radius: 8px; border: 1px solid var(--border-color, #cbd5e1);
}
.tab-btn {
  padding: 6px 14px; font-size: 13px; font-weight: 500; border: none;
  background: transparent; color: var(--text-muted); border-radius: 6px; cursor: pointer;
}
.tab-btn.active {
  background: var(--bg-card, #fff); color: var(--primary-color, #3b82f6);
  font-weight: 600; box-shadow: 0 1px 3px rgba(0,0,0,0.1);
}
.picker-group.hidden { display: none !important; }
```

---

## 3. Logic Xử Lý Truy Vấn Khoảng Thời Gian (Backend)
- `period === 'year'`: `[YYYY-01-01T00:00:00Z, (YYYY+1)-01-01T00:00:00Z)`
- `period === 'month'`: `[YYYY-MM-01T00:00:00Z, nextMonth-01T00:00:00Z)`
- `period === 'day'`: `[YYYY-MM-DDT00:00:00Z, YYYY-MM-DDT23:59:59.999Z]`
