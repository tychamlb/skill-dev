---
name: quota_safe_design
description: >-
  Quy chuẩn thiết kế cơ sở dữ liệu và đồng bộ an toàn hạn mức (D1, Supabase, MongoDB), cấm ghi heartbeat định kỳ vào bảng replicate và gom nhóm lỗi theo giờ.
---

# THIẾT KẾ AN TOÀN QUOTA — TRÁNH CẠN D1 / SUPABASE / MỌI DỊCH VỤ GIỚI HẠN (QUOTA SAFE DESIGN)

> Skill này được đúc kết từ sự cố cạn quota ngày 2026-11-16 (xem chi tiết
> tại `plans/31_quota_d1_supabase_remediation.md`): D1 vượt 100.000 dòng
> ghi/ngày, Supabase hết 5 GB băng thông/tháng — cả hai đều do ghi thừa
> do thiết kế, không phải do khách hàng. BẮT BUỘC áp dụng khi thiết kế
> chức năng mới và thiết kế DB mới (đã import vào `.agents/AGENTS.md`
> Quy tắc 1, Quy tắc 4 mục 18, Quy tắc 11).

## 1. NGUYÊN TẮC VÀNG: MỌI LẦN GHI ĐỀU CÓ GIÁ — ĐẾM TRƯỚC KHI GHI

- Một lần ghi local KHÔNG phải là một lần ghi: nó khuếch đại thành
  1 lần ghi SQLite + 1 lần ghi PostgreSQL (replicate) + N lần NOTIFY
  (mỗi máy LISTEN nhận 1 payload JSON nguyên dòng) + có thể 1 dòng audit.
  Công thức ước tính trước khi thiết kế:
  `chi phí/ngày = số lần ghi/ngày × kích thước dòng × (1 + số máy LISTEN)`.
- Trước khi thêm bất kỳ vòng lặp ghi nào (health-check, heartbeat, sync,
  refresh token), BẮT BUỘC tính trước số lần ghi/ngày và ghi con số đó
  vào plan. Vòng lặp 10 giây × 100 dòng = ~864.000 lần ghi/ngày — luôn
  vượt mọi free tier.
- Ngưỡng đỏ: bất kỳ bảng nào dự kiến > 10.000 lần ghi/ngày phải được
  thiết kế lại (gom lô, giảm tần suất, hoặc tách khỏi replicate) trước
  khi code.

## 2. CẤM GHI HEARTBEAT / LAST_SEEN VÀO BẢNG REPLICATE THEO CHU KỲ

- Trạng thái thoáng qua (`last_seen`, heartbeat, CPU/RAM tức thời, token
  còn hạn) KHÔNG ĐƯỢC nằm chung bảng replicate với dữ liệu bền vững.
  Lựa chọn theo thứ tự ưu tiên:
  1. Giữ trong bộ nhớ (in-memory) hoặc file local, không qua DB.
  2. Bảng local-only: KHÔNG có trong `REPLICATED_TABLES`, KHÔNG trigger
     NOTIFY, KHÔNG audit D1.
  3. Nếu bắt buộc phải ghi DB chung: cập nhật tối đa 1 lần/5 phút/row,
     và CHỈ khi giá trị thật sự đổi (so sánh trước khi UPDATE).
- CẤM pattern `UPDATE ... SET last_seen=datetime('now')` trong vòng lặp
  định kỳ mà không có điều kiện đổi giá trị. (Sự cố 2026-11-16:
  `server_ipv6_pool` bị UPDATE 6,47 triệu lần chỉ để đổi `last_seen`,
  chiếm ~70% tổng số ghi lên Supabase.)
- Heartbeat giữa các máy: gộp thành 1 bản tin/60 giây/máy thay vì ghi
  từng chỉ số; chỉ ghi khi chỉ số đổi quá ngưỡng (vd. CPU/RAM đổi > 2%).

## 3. CẤM AUDIT THEO TỪNG LỖI — LỖI LẶP PHẢI ĐƯỢC GOM NHÓM

- KHÔNG BAO GIỜ ghi 1 dòng audit cho mỗi lần lỗi xảy ra. Lỗi lặp lại
  phải được gom: 1 dòng tổng hợp mỗi giờ (tên lỗi + số lần + 1 mẫu
  error_message đầu tiên) + bộ đếm trong bộ nhớ.
- Đường ghi audit KHÔNG ĐƯỢC tự sinh ra lỗi ghi audit (cấm vòng lặp
  audit-of-audit): worker ghi audit phải nuốt lỗi của chính nó, không
  retry vô hạn, không ghi log lỗi vào đúng nơi đang lỗi.
- Mọi đường ghi ra dịch vụ có giới hạn (D1, API bên ngoài) BẮT BUỘC có
  circuit breaker: dừng ghi khi chạm ngưỡng an toàn (vd. D1: 90.000
  ghi/ngày, dưới trần thật 100.000) và chỉ mở lại vào ngày mới.
  (Sự cố 2026-11-16: 71.306 dòng `FAILED_UPDATE` trong 24h do mỗi lần
  đồng bộ thất bại ghi 1 dòng audit rồi retry lại.)
- Audit chi tiết từng thao tác chỉ giữ ở SQLite local, có TTL ngắn
  (3 ngày) và giới hạn số dòng (5.000); lên D1 chỉ gửi snapshot phân
  tầng (1h/6h/12h/24h tùy bảng) như code hiện tại đã làm.

## 4. SYNC QUEUE: RETRY CÓ GIỚI HẠN, BACKOFF, DEAD-LETTER

- Retry BẮT BUỘC có: số lần tối đa (`max_retries`), backoff hàm mũ
  giữa các lần thử (vd. 1s → 2s → 4s → ...), và dead-letter khi vượt
  quá giới hạn (chuyển item sang bảng/log riêng, KHÔNG retry nữa).
- CẤM reset `retry_count` về 0 khi re-enqueue cùng một item đang thất
  bại — đó là retry vô hạn trá hình. Chỉ reset khi item đã thành công
  hoặc khi payload thay đổi thật sự.
- Lỗi vĩnh viễn (bảng không tồn tại, cột không tồn tại, lỗi validation)
  phải bị loại ngay lần đầu, không được đưa vào retry.
  (Sự cố 2026-11-16: item bảng `unknown` retry mãi, sinh 36.600 dòng audit.)

## 5. BẢNG REPLICATE = BẢNG CÓ TRIGGER NOTIFY — THÊM BẢNG PHẢI DUYỆT KỸ

- Mọi bảng trong `REPLICATED_TABLES` đều tự động có trigger
  `pg_notify` gửi toàn bộ dòng JSON tới mọi máy LISTEN. Thêm 1 bảng
  vào danh sách này là nhân chi phí ghi lên theo số máy trong cụm.
- Trước khi thêm bảng mới vào `REPLICATED_TABLES`, BẮT BUỘC trả lời
  trong plan: bảng này ghi bao nhiêu lần/ngày? Có cần đồng bộ tức thời
  giữa các máy không, hay đồng bộ chậm (phút/giờ) là đủ? Dòng to bao
  nhiêu byte?
- Bảng chỉ máy local cần (cache, trạng thái nội bộ, log) KHÔNG ĐƯỢC
  đưa vào `REPLICATED_TABLES`.

## 6. ĐỒNG NHẤT BUNDLE TOÀN CỤM — MÁY CŨ LÀ MỐI NGUY CHO TÀI NGUYÊN CHUNG

- Mọi máy trong cụm dùng chung D1/Supabase: một máy chạy bản cũ có thể
  ghi lũ lên tài nguyên chung mà máy mới không chặn được từ xa.
  (Sự cố 2026-11-16: máy id=3 chạy bản trước 06/11 viết 71.306 dòng
  audit/ngày trong khi Master bản mới ghi 0 dòng.)
- Quy tắc: máy nào chạy bản cũ quá 7 ngày phải được update hoặc ngắt
  khỏi cụm. Panel admin phải cảnh báo đỏ máy lệch bản.
- Khi sửa một đường ghi nguy hiểm (audit, sync, NOTIFY), phải xác nhận
  TẤT CẢ máy đã chạy bản sửa — sửa trên Master thôi là chưa đủ.

## 7. GIÁM SÁT QUOTA LÀ MỘT PHẦN CỦA TÍNH NĂNG, KHÔNG PHẢI VIỆC PHỤ

- Mọi tích hợp dịch vụ có giới hạn (D1 100k ghi/ngày, Supabase 5 GB
  egress/tháng, Resend 90 tin/ngày...) BẮT BUỘC có đồng hồ đo sử dụng
  và cảnh báo ở 50% và 80% ngay từ lúc thiết kế — không đợi cạn mới đo.
- Số liệu phải lấy từ nguồn thật của nhà cung cấp khi có thể
  (Cloudflare GraphQL Analytics cho D1, `pg_stat_user_tables` cho PG),
  không chỉ dựa vào đồng hồ tự đếm của app (app chỉ đếm được máy mình).
- Cảnh báo phải hiển thị ở nơi admin nhìn thấy hàng ngày (dashboard),
  không chôn trong log.

## 8. CHECKLIST THIẾT KẾ DB MỚI (TRẢ LỜI TRƯỚC KHI TẠO BẢNG)

1. Bảng này ghi bao nhiêu lần/ngày (ước tính)? Đọc bao nhiêu lần/ngày?
2. Có cần replicate sang máy khác không? Có cần NOTIFY tức thời không?
3. Dữ liệu thoáng qua hay bền vững? Có TTL/cleanup không (bao nhiêu ngày)?
4. Có cột nào UPDATE theo chu kỳ (last_seen, counter) không? Nếu có,
   tách riêng hay gom lô như thế nào?
5. Lỗi ghi vào bảng này được xử lý ra sao — retry mấy lần, dead-letter ở đâu?
6. Bảng này có ghi audit không — audit theo từng dòng hay snapshot?
7. Nếu bảng này bị ghi lũ (bug vòng lặp), cơ chế nào chặn đứng nó?

## 9. KIỂM CHỨNG BẰNG SỐ LIỆU THẬT TRƯỚC KHI KẾT LUẬN "ĐÃ SỬA"

- Sau mỗi lần sửa liên quan tới ghi/sync/quota, BẮT BUỘC đo lại bằng:
  `pg_stat_user_tables` (số UPDATE theo bảng), `database/db_bandwidth.json`
  (số lượt ghi/ngày theo DB), Cloudflare GraphQL (D1 rowsWritten thật).
- Không kết luận "đã sửa" từ việc đọc code. Chỉ kết luận khi số liệu
  sau sửa giảm đúng như mục tiêu trong plan và giữ ổn định ít nhất 24h.
