---
name: fingerprint_etag_sync_skill
description: Kỹ thuật đồng bộ dữ liệu có điều kiện siêu nhẹ (Lightweight Fingerprint & ETag Delta Sync) giữa Front-End và Back-End, bỏ qua hoàn toàn truy vấn cơ sở dữ liệu và tuần tự hóa JSON khi dữ liệu không thay đổi (HTTP 304 / changed:false), giữ nguyên DOM phía Client, tiết kiệm tối đa CPU, RAM và băng thông mạng.
---

# KỸ NĂNG ĐỒNG BỘ DẤU VÂN TAY DỮ LIỆU & ETAG SIÊU NHẸ (LIGHTWEIGHT FINGERPRINT & ETAG DELTA SYNC)

## 1. NGUYÊN LÝ THIẾT KẾ CỐT LÕI (CORE PRINCIPLES)

1. **Vấn Đề Truy Vấn Lặp Lãng Phí (Repeated Polling / Tab-Switch Waste)**:
   - Trong ứng dụng SPA, khi người dùng chuyển đổi qua lại giữa các tab (hoặc chu kỳ polling chạy nền 15s), Front-End thường xuyên gửi request tải lại dữ liệu.
   - Nếu mỗi lần như vậy Back-End đều thực thi các câu lệnh SQL phức tạp (`JOIN`, `GROUP_CONCAT`, `subqueries`), lặp qua danh sách để tính giá, rồi tuần tự hóa thành chuỗi JSON lớn trả về dù dữ liệu không hề có 1 byte thay đổi ➔ **Gây lãng phí CPU, RAM, nghẽn I/O Database và tốn băng thông mạng**.
   - Front-End khi nhận lại dữ liệu giống hệt cũ nếu lại xóa đi vẽ lại DOM (Re-render) sẽ gây giật nháy màn hình, tốn pin và giảm tuổi thọ thiết bị.

2. **Cơ Chế Kiểm Tra Siêu Nhanh Bằng Dấu Vân Tay (Fast Micro-Fingerprint Check)**:
   - Back-End **KHÔNG** đọc toàn bộ bảng dữ liệu. Thay vào đó, BE thực hiện 1 truy vấn siêu nhẹ (Micro-query indexed) chỉ lấy thông số dấu vân tay (VD: `COUNT(*)`, `MAX(updated_at)` hoặc số phiên bản bộ nhớ cache).
   - Mã hóa thông số này thành 1 chuỗi băm (MD5 / SHA-256 fingerprint). Thời gian xử lý: **dưới 0.2ms** (nhanh hơn gấp 50-100 lần so với truy vấn đầy đủ).

3. **Giao Thức Đồng Bộ Có Điều Kiện (Conditional HTTP 304 / Changed Contract)**:
   - Front-End lưu giữ `etag` của lần tải thành công gần nhất và gửi kèm trong header `If-None-Match: "<etag>"` hoặc tham số `?etag=...`.
   - Back-End đối chiếu `client_etag == current_etag`:
     - **Nếu trùng khớp (Không thay đổi)**: Back-End lập tức phản hồi HTTP `304 Not Modified` (hoặc JSON nhẹ `{"status": "not_modified", "changed": false}`) với payload rỗng, thời gian phản hồi <1ms.
     - **Nếu khác biệt (Có thay đổi)**: Back-End mới truy vấn dữ liệu chi tiết, đính kèm header `ETag: "<new_etag>"` và trả về dữ liệu mới.

4. **Giữ Nguyên Vẹn DOM Phía Client (Client Silent DOM Preservation)**:
   - Khi nhận được phản hồi `304` hoặc `changed: false`, Front-End **LẬP TỨC DỪNG LẠI**, không can thiệp vào DOM, không chạy lại twemoji hay khởi tạo lại tooltip.
   - Giao diện người dùng hoàn toàn tĩnh lặng, mượt mà 60 FPS, không chớp nháy.

---

## 2. KIẾN TRÚC MẪU CHUẨN BACK-END (FLASK PATTERN)

```python
import hashlib
from flask import request, jsonify, Response

@bp.route('/api/user/purchased-proxies', methods=['GET'])
def get_purchased_proxies():
    user_id = session.get('user_id')
    db = get_db()

    # 1. Micro-query tính nhanh fingerprint (0.1ms)
    rev = db.execute("""
        SELECT COUNT(*), COALESCE(MAX(id), 0), COALESCE(MAX(expiry_date), ''), COALESCE(MAX(devices), 0)
        FROM user_proxies
        WHERE user_id = ? AND status != 'deleted'
    """, (user_id,)).fetchone()
    
    etag = hashlib.md5(f"{user_id}:{rev[0]}:{rev[1]}:{rev[2]}:{rev[3]}".encode()).hexdigest()
    client_etag = request.headers.get('If-None-Match', '').strip('"') or request.args.get('etag', '')

    # 2. Đối chiếu: Nếu không đổi -> 304 ngay lập tức, 0 lần quét DB chi tiết
    if client_etag and client_etag == etag:
        res = Response(status=304)
        res.headers['ETag'] = f'"{etag}"'
        return res

    # 3. Có thay đổi -> Truy vấn dữ liệu đầy đủ
    full_data = fetch_full_user_proxies(user_id)
    response = jsonify(full_data)
    response.headers['ETag'] = f'"{etag}"'
    return response
```

---

## 3. KIẾN TRÚC MẪU CHUẨN FRONT-END (JAVASCRIPT PATTERN)

```javascript
// Biến lưu trữ ETag cục bộ
window.lastPurchasedEtag = null;

async function loadPurchased(isSilent = false) {
    try {
        const headers = { 'credentials': 'include' };
        if (window.lastPurchasedEtag) {
            headers['If-None-Match'] = `"${window.lastPurchasedEtag}"`;
        }

        const url = window.lastPurchasedEtag 
            ? `/api/user/purchased-proxies?etag=${encodeURIComponent(window.lastPurchasedEtag)}`
            : '/api/user/purchased-proxies';

        const r = await fetch(url, { headers, credentials: 'include' });

        // 1. Dữ liệu KHÔNG thay đổi -> Im lặng dừng lại, giữ nguyên DOM
        if (r.status === 304) {
            return;
        }

        const newEtag = r.headers.get('ETag')?.replace(/"/g, '');
        if (newEtag) window.lastPurchasedEtag = newEtag;

        const proxies = await r.json();
        if (proxies && proxies.changed === false) {
            return;
        }

        // 2. Dữ liệu CÓ thay đổi -> Render lại giao diện
        renderPurchasedList(proxies);
    } catch (e) {
        if (!isSilent) showToast('Lỗi: ' + e.message, 'danger');
    }
}
```

---

## 4. TÍCH HỢP TỰ ĐỘNG LÀM MỚI KHI MỞ TAB (TAB-SWITCH AUTO-SYNC)

Mỗi khi người dùng chuyển tab hoặc mở subtab:
- Gọi trực tiếp hàm tải dữ liệu tương ứng với cờ `isSilent = true`.
- Nhờ cơ chế Fingerprint, việc gọi này gần như tiêu tốn 0 tài nguyên máy chủ nếu không có biến động, nhưng đảm bảo dữ liệu luôn tươi mới (Freshness) ngay khi có thay đổi từ nền hoặc thiết bị khác.

