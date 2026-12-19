---
name: otp_animation_input_skill
description: >-
  Chuẩn giao diện và hiệu ứng hoạt cảnh OTP 6 số cao cấp (OTP Animation V16), hỗ trợ SVG Radial Progress Ring, Shackle Lock-to-Check unlock animation, Box Pop & Wave feedback, Shake on error, Confetti burst, và tương thích toàn diện Dark/Light mode.
---

# SKILL: OTP ANIMATION V16 INPUT & VERIFICATION COMPONENT
## 1. NGUYÊN LÝ & ĐẶC TẢ KỸ THUẬT CỐT LÕI

Kế thừa toàn diện từ mã nguồn **OTP Animation V16** với các chuẩn mực sau:

### 1.1 Vòng Tiến Trình Tròn & Shackle Biến Hình (SVG Ring & Shackle Lock)
- **SVG Circular Progress Ring**:
  - `circle.track`: Nền mờ `color-mix(in srgb, var(--p1) 14%, var(--line))`
  - `circle.prog`: Gradient stroke `url(#gI)` xanh tím hoặc xanh ngọc (`#12b981`), `stroke-dasharray: 220`, cập nhật mượt theo số lượng ký tự nhập `stroke-dashoffset: 220 - (filled / 6) * 220`.
- **Ổ Khóa Mở Khóa Tương Tác**:
  - Shackle xoay hé mở khi nhập đủ số và đang xác thực (`[data-state=verifying] .shackle { transform: translateY(-3px) rotate(14deg); }`).
  - Shackle lắc lư cảnh báo khi sai mã (`@keyframes wobble`).
  - Khi thành công (`[data-state=success]`): Ổ khóa mờ dần thu nhỏ, dấu tích xanh (`#check`) phóng to và vẽ từng nét SVG mượt mà (`@keyframes draw`).

### 1.2 Ô Nhập Từng Ký Tự (6 Separate Digit Boxes)
- 6 ô độc lập với kích thước chuẩn công thái học `width: 44px - 48px; height: 56px - 60px; border-radius: 14px;`.
- Hiệu ứng `focus-within`: Đổi màu viền gradient `var(--p1)`, đổ bóng aura phát sáng `box-shadow: 0 0 0 4px rgba(79, 70, 229, 0.2)`.
- Hiệu ứng `.pop`: Khi bấm phím, ô nảy nhẹ lên `scale(1)` từ `scale(0.88)` tạo cảm giác gõ phím chân thực.
- Hỗ trợ dán (Paste) cả chuỗi 6 số từ clipboard: Tự động điền tuần tự 6 ô kèm hiệu ứng `.pop` lệch pha `k * 50ms`.
- Hỗ trợ phím `Backspace` xóa lùi tự động lùi trỏ focus sang ô trước, phím `ArrowLeft`/`ArrowRight` điều hướng.

### 1.3 Các Trạng Thái Tương Tác (State Machine)
- `idle`: Trạng thái ban đầu, tiến trình theo số ký tự.
- `verifying`: Xoay vòng spin `animation: rot 1s linear infinite`, shackle mở hé, nút hiển thị spinner dots loading `animation: rot .7s`.
- `error`: Toàn bộ 6 ô rung lắc `animation: shake .5s`, vòng ring chuyển đỏ gradient `url(#gE)`, ô đổi màu cảnh báo viền đỏ, hiển thị câu thông báo lỗi.
- `success`: 6 ô nhấp nhô làn sóng `.ok .box { animation: wave .6s both; animation-delay: calc(var(--i) * 90ms); }`, bắn pháo hoa giấy hạt confetti đa sắc (`confetti()`), chuyển sang bước tiếp theo.

---

## 2. BẢNG MÀU & CHUẨN DARK / LIGHT THEME

Tích hợp hoàn hảo với hệ thống bảng màu của dự án:
- `--p1`: `#3b82f6` (hoặc `#4f46e5` dark: `#7c7cff`)
- `--p2`: `#06b6d4` (hoặc `#7c3aed` dark: `#b784ff`)
- `--ok`: `#10b981` (dark: `#2ad39a`)
- `--err`: `#ef4444` (dark: `#ff6b87`)
- `--card`: `var(--bg-modal)`
- `--line`: `var(--border-input)`
- `--text`: `var(--text-primary)`

---

## 3. CÁCH SỬ DỤNG (REUSABLE USAGE)

Khởi tạo component với cấu hình:
```javascript
const otpInstance = new OtpAnimationInput({
    containerId: 'regOtpStep',
    digitCount: 6,
    onComplete: async (code) => {
        // Trigger verification API
    }
});
```

