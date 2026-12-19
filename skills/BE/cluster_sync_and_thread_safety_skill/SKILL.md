---
name: cluster_sync_and_thread_safety_skill
description: Quy chuẩn kiến trúc đồng bộ cơ sở dữ liệu phân tán (Master - Secondary Node), phòng chống bão vòng lặp broadcast vô tận (Anti-Self-Broadcast), phân tách dữ liệu biến động cao (Ephemeral Telemetry vs Business State), đạo hàm khóa HMAC cụm từ DB URI dùng chung, cơ chế Peer Cooldown Backoff, bảo vệ an toàn luồng container (TasksMax Budgeting) và quy tắc truy xuất an toàn sqlite3.Row.
---

# KỸ NĂNG ĐỒNG BỘ CỤM PHÂN TÁN & AN TOÀN LUỒNG (CLUSTER SYNC & THREAD SAFETY ARCHITECTURE)

## 1. NGUYÊN TẮC THIẾT KẾ CỐT LÕI (CORE PRINCIPLES)

Trong kiến trúc cụm phân tán nhiều máy chủ (Master Coordinator kết hợp nhiều Secondary Backend Nodes), cơ chế đồng bộ dữ liệu nội bộ (Cluster Sync) và luồng xử lý chạy nền phải tuân thủ nghiêm ngặt các quy tắc kỹ thuật sau để đảm bảo hệ thống vận hành liên tục, không bao giờ bị nghẽn CPU, nghẽn mạng hay sập luồng (`RuntimeError: can't start new thread`).

---

## 2. NGUYÊN TẮC CHỐNG VÒNG LẶP BROADCAST CỤC BỘ (ANTI-SELF-BROADCAST)

### 2.1. Vấn đề
Khi một node ghi dữ liệu, luồng phát tán `_cluster_broadcast_worker` truy vấn bảng `backend_servers` để lấy danh sách IP các máy chủ đang online nhằm gửi HTTP `POST /api/internal/db/local-sync`.
Nếu mã nguồn **không loại trừ chính địa chỉ IP của máy chủ hiện tại**, máy chủ sẽ tự gửi HTTP request về chính nó:
1. Master cập nhật trạng thái/telemetry.
2. Worker lấy IP Master và gửi `POST` về chính Master.
3. Khi endpoint `/api/internal/db/local-sync` nhận request, nó lại ghi DB và có nguy cơ tái kích hoạt phát tán.
4. Sinh ra vòng lặp vô tận (Infinite Storm Loop), bắn hàng chục request/giây trên cổng 80, chiếm dụng toàn bộ connection pool và cạn kiệt tài nguyên.

### 2.2. Giải pháp kỹ thuật chuẩn
Hệ thống **BẮT BUỘC** triển khai hàm định danh đa tầng `_get_self_ips()` để nhận diện toàn bộ các địa chỉ IP của chính mình và lọc bỏ trước khi phát tán:

```python
def _get_self_ips(self):
    now = time.time()
    if self._cached_self_ips and (now - self._last_self_ips_ts < 180):
        return self._cached_self_ips

    ips = {'127.0.0.1', '::1', 'localhost', '0.0.0.0'}
    for env_k in ('SERVER_IP', 'NODE_IP', 'OWN_IP', 'HOST_IP', 'PUBLIC_IP'):
        val = (os.environ.get(env_k) or '').strip()
        if val:
            ips.add(val)
    # Hostname & Local interfaces
    try:
        hostname = socket.gethostname()
        ips.add(hostname)
        for item in socket.gethostbyname_ex(hostname)[2]:
            ips.add(item)
    except Exception:
        pass
    # Dummy socket probe lấy local egress IP
    try:
        with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as s:
            s.connect(('8.8.8.8', 80))
            ips.add(s.getsockname()[0])
    except Exception:
        pass
    # Cấu hình node phụ
    config_path = '/etc/be_node.conf'
    if os.path.isfile(config_path):
        try:
            with open(config_path, 'r', encoding='utf-8') as handle:
                for line in handle:
                    if line.startswith(('SERVER_IP=', 'NODE_IP=')):
                        ips.add(line.split('=', 1)[1].strip())
        except Exception:
            pass
    # Public egress IP (có cache)
    try:
        req = urllib.request.Request("https://api4.ipify.org", headers={'User-Agent': 'Mozilla/5.0'})
        with urllib.request.urlopen(req, timeout=3) as resp:
            pub_ip = resp.read().decode('utf-8').strip()
            if pub_ip:
                ips.add(pub_ip)
    except Exception:
        pass

    self._cached_self_ips = ips
    self._last_self_ips_ts = now
    return ips
```

Trong vòng lặp phát tán broadcast:
```python
self_ips = self._get_self_ips()
for peer in set(peers):
    if peer in self_ips:
        continue  # KHỬ TUYỆT ĐỐI VIỆC TỰ GỬI CHO CHÍNH MÌNH
```

---

## 3. PHÂN TÁCH DỮ LIỆU BIẾN ĐỘNG CAO & TELEMETRY (EPHEMERAL TELEMETRY VS BUSINESS STATE)

### 3.1. Bản chất vấn đề
- Các thông số như CPU %, RAM sử dụng, SSD %, Network RX/TX kbps, ping_count, last_check, lưu lượng traffic bytes, connection tracking là **dữ liệu biến động tức thời (Ephemeral Telemetry)**.
- Chúng mang tính chất giám sát thời gian thực của từng node cục bộ, **HOÀN TOÀN KHÔNG PHẢI** là trạng thái nghiệp vụ (Business State như user, gói proxy, thanh toán, domain) mà các node khác cần sao chép đồng bộ vào SQLite cục bộ.
- Nếu không cô lập, mỗi chu kỳ 5-30 giây khi máy chủ hoặc các node báo cáo telemetry (CPU, RAM...), câu lệnh `UPDATE backend_servers SET cpu_percent=...` sẽ:
  - Ghi SQLite.
  - Ghi local audit logs & xếp hàng D1 Cloudflare audit logs.
  - Ghi PostgreSQL.
  - Gọi MongoDB `replace_one` liên tục gây lãng phí write quota.
  - Kích hoạt `queue_cluster_broadcast` phát tán HTTP request sang toàn bộ các server khác.
  ➔ Đây là nguyên nhân hàng đầu gây nghẽn ngầm hệ thống dù trong log không in ra cảnh báo!

### 3.2. Quy chuẩn loại trừ bắt buộc
1. **Loại trừ bảng tần suất cao**:
   ```python
   SYNC_EXCLUDED_TABLES = {'proxy_traffic', 'proxy_connections'}
   ```
2. **Nhận diện và bỏ qua Telemetry-Only Mutations**:
   ```python
   TELEMETRY_COLUMNS = {
       'status', 'last_check', 'cpu_percent', 'ram_used_mb', 'ram_total_mb',
       'disk_ssd_percent', 'net_rx_kbps', 'net_tx_kbps', 'ping_count',
       'bytes_used', 'bytes_transferred', 'last_active'
   }
   ```
   Khi phân tích câu lệnh `UPDATE`, trích xuất các cột được gán trong mệnh đề `SET`. Nếu **toàn bộ** các cột đó đều nằm trong `TELEMETRY_COLUMNS`:
   - **BỎ QUA** ghi audit log (cả local SQLite lẫn Cloudflare D1).
   - **BỎ QUA** ghi đồng bộ MongoDB `_sync_mongo_ids`.
   - **BỎ QUA** phát tán cụm `queue_cluster_broadcast`.
   - Chỉ cập nhật trực tiếp tại chỗ vào SQLite và PostgreSQL authoritative.

---

## 4. ĐẠO HÀM KHÓA BÍ MẬT CỤM & CƠ CHẾ PEER COOLDOWN BACKOFF

### 4.1. Vấn đề lệch `FLASK_SECRET_KEY` sinh bão lỗi 403
Mỗi VPS thường được sinh ngẫu nhiên một chuỗi `FLASK_SECRET_KEY` khi tạo môi trường. Nếu không thiết lập `DB_SYNC_SECRET`, node A sẽ ký HMAC bằng `FLASK_SECRET_KEY_A`, trong khi node B kiểm tra bằng `FLASK_SECRET_KEY_B`. Kết quả là **100% các request đồng bộ giữa các node bị trả về HTTP 403 Forbidden**.
Khi bị 403 liên tục ở tần suất cao, kết nối TCP bị nghẽn và số lượng thread bị đẩy lên kịch trần.

### 4.2. Khóa Bí Mật Đạo Hàm Đồng Nhất (Deterministic Cluster HMAC Derivation)
Tự động đạo hàm khóa HMAC từ thông tin kết nối Database đám mây dùng chung (Shared DB URIs) mà tất cả các node trong cụm đều nạp giống hệt nhau:
```python
def _cluster_sync_secret(self):
    # 1. Ưu tiên biến môi trường tường minh DB_SYNC_SECRET
    secret = (os.environ.get('DB_SYNC_SECRET') or '').strip()
    if len(secret) >= 16:
        return secret.encode('utf-8')
    # 2. Đạo hàm từ chuỗi kết nối DB dùng chung (chung 100% giữa tất cả các VPS)
    shared_material = '|'.join(
        os.environ.get(name, '') for name in ('SUPABASE_URI', 'MONGODB_URI')
    )
    if len(shared_material.replace('|', '')) >= 32:
        return hashlib.sha256(shared_material.encode('utf-8')).digest()
    # 3. Fallback sang FLASK_SECRET_KEY
    flask_sec = (os.environ.get('FLASK_SECRET_KEY') or '').strip()
    if len(flask_sec) >= 16:
        return flask_sec.encode('utf-8')
    return b''
```
Phía `verify_cluster_sync_request` duyệt kiểm tra tập hợp candidate secrets (Primary, Shared Material, FLASK_SECRET_KEY) để đảm bảo không một request hợp lệ nào bị từ chối 403.

### 4.3. Cơ chế Cooldown / Exponential Backoff khi Peer gặp sự cố
Khi một peer trả về lỗi 401/403, lỗi kết nối hoặc timeout:
- **KHÔNG ĐƯỢC PHÉP** tiếp tục bắn request ở các chu kỳ sau.
- Bắt buộc đưa peer vào trạng thái tạm dừng trong 60 giây (`_peer_backoff[peer] = time.time() + 60`).
- Khi peer hồi phục và trả về HTTP 200 OK, xóa ngay trạng thái cooldown (`_peer_backoff.pop(peer, None)`).
- Tại endpoint nhận `/api/internal/db/local-sync`, nếu một IP thất bại xác thực quá 10 lần trong 30 giây, lập tức ngắt sớm bằng **HTTP 429 Too Many Requests**, ngăn chặn cạn kiệt luồng Worker của Flask.

---

## 5. BẢO VỆ AN TOÀN LUỒNG & TASKSMAX SYSTEMD CONTAINER

### 5.1. Vấn đề `RuntimeError: can't start new thread`
Trên các máy chủ VPS (đặc biệt cấu hình 1 CPU / 1-2GB RAM), systemd cgroup áp đặt hạn mức số lượng tác vụ mặc định (`DefaultTasksMax`, thường là 486 tasks).
Khi có bão request hoặc nhiều luồng nền cùng hoạt động, tổng số thread vượt qua 486 khiến nhân Linux từ chối cấp phát luồng mới, gây crash hàng loạt:
`RuntimeError: can't start new thread`.

### 5.2. Chuẩn hóa cấu hình Systemd Service
Trong template tạo dịch vụ `proxy-flask.service` (cả Container Podman lẫn Native Binary), **BẮT BUỘC** khai báo tường minh:
```ini
[Service]
Type=simple
User=root
WorkingDirectory=/home/ubuntu/proxy-system
LimitNOFILE=65536
TasksMax=8192
Restart=always
RestartSec=5
```
Không để systemd tự gán hạn mức mặc định hạn hẹp.

---

## 6. QUY TẮC TRUY XUẤT AN TOÀN `sqlite3.Row` (SAFE ROW ACCESS RULE)

### 6.1. Vấn đề
Khi kết nối SQLite thiết lập `conn.row_factory = sqlite3.Row`, kết quả trả về từ `.fetchone()` hoặc `.fetchall()` là các đối tượng `sqlite3.Row`.
Đối tượng này cho phép truy xuất dạng mảng `row[0]` hoặc chỉ mục cột `row['column_name']`, nhưng **HOÀN TOÀN KHÔNG CÓ METHOD `.get()`**!

Gọi `row.get('key')` sẽ lập tức gây sập luồng với ngoại lệ:
`AttributeError: 'sqlite3.Row' object has no attribute 'get'`

### 6.2. Quy chuẩn bắt buộc
Bất cứ khi nào nhận kết quả từ `db.execute(...).fetchone()` hoặc duyệt qua danh sách `.fetchall()`, nếu cần kiểm tra trường tùy biến hoặc sử dụng `.get()` an toàn:
**BẮT BUỘC ÉP KIỂU SANG DICT NGAY TỪ ĐẦU**:

```python
# Trường hợp fetchone()
sess_row = db.execute("SELECT ... FROM user_login_sessions WHERE ...").fetchone()
if sess_row:
    sess_row = dict(sess_row) # Ép kiểu an toàn 100%

# Trường hợp fetchall()
proxies = db.execute("SELECT ... FROM user_proxies").fetchall()
for p in proxies:
    p = dict(p) # Ép kiểu an toàn 100%
    if p.get('port'):
        ...
```
Tuyệt đối không gọi `.get()` trực tiếp trên đối tượng `sqlite3.Row`.

