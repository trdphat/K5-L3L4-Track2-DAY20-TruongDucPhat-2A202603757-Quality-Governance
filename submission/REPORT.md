# Báo cáo công bố orders

Kết quả trên dữ liệu tổng hợp seed 20, chế độ mock, ngày 04/12/2026.

## R1 · Chất lượng và đối soát

Nguồn số liệu: `results/quality.json` (khóa `integration`), `results/integration.json`, `results/gate.json` (`hold.order_diffs`).

Q01 có 32/4054 đơn vị lỗi và HOLD; Q02 8/2000 HOLD; Q03 9/4252 QUARANTINE; Q04 27/4252 QUARANTINE; Q05 162/4090 WARN; Q06 60/4252 lỗi nhưng PASS vì tỷ lệ đúng hạn vẫn vượt 95%.
Q05 dùng WARN cho khóa trùng, còn Q06 có severity WARN và `late_receipt_notice = WARN`; đổi action lỗi Q05 thành HOLD sẽ khiến khóa trùng chặn công bố, nhưng đổi riêng action khi FAIL của Q06 không chặn lần chạy này vì Q06 đang PASS.
Gold đối soát theo `(cutoff_utc, order_date_utc, region, currency)` để sai lệch giữa các nhóm không triệt tiêu ở tổng lô.
Trong ca hold, O-1042 có 240.000 VND ở Silver và 480.000 VND ở ứng viên, khiến ứng viên 700.000 VND bị giữ tại `gold-prev`.
Sau phục hồi dữ liệu tích hợp, Gold công bố 1.630 hàng, 358.429.000 VND trong 42 nhóm, với đúng một lần chuyển con trỏ.

## R2 · Nguồn đối chứng

Nguồn số liệu: `results/quarantine.jsonl` (dòng `rule_id` = `Q01`), `data/integration/order_events.jsonl` (đọc dòng theo `raw_ref`), `data/integration/payments_ledger.csv`.

Quarantine Q01 ghi nhận đơn `O-00141`, `source_seq = 2`, lần nhận `orders:0:816`, tham chiếu `order_events.jsonl#L817`.
Dòng CDC này có `amount_vnd = 261500` là số nguyên không âm và `status = paid`, nên không nằm trong tập lỗi Q04 của `results/quality.json`.
Ledger cùng khóa `(O-00141, 2)` ghi 261.000 VND, chứng minh khoản lệch 500 VND mà kiểm kiểu và miền giá trị không phát hiện được.
Hệ thật cần sổ thanh toán độc lập, khóa phiên bản nguồn và mốc đối soát nhất quán để kiểm accuracy, đồng thời phải coi thiếu đối chứng là lỗi.

## R3 · Hợp đồng và RACI

Nguồn số liệu: `results/ci/results.xml`, `results/ci/summary.json`, `contracts/ownership.yaml`.

JUnit có ba ca: `minor_rename` BLOCK với `BREAKING_REQUIRES_MAJOR`, `major_unapproved` BLOCK với `MISSING_CONSUMER_APPROVAL`, và `major_approved` PASS với `MIGRATION_VERIFIED`.
Đổi tên được ghi thành REMOVE và ADD bắt buộc nên cần phiên bản 2.0.0, kèm phê duyệt khớp cả phiên bản và SHA-256 của candidate, migration đúng và fixture đạt.
Đề xuất giữ song song hai cột qua ít nhất một chu kỳ phát hành và chỉ bỏ `status` sau khi cả ba consumer xác nhận chuyển đổi; thời lượng lịch cụ thể cần owner và consumer chốt, chưa được coi là đã phê duyệt.
Theo ownership, các consumer bắt buộc duyệt là `revenue_dashboard`, `cancel_training_set` và `orders_agent`.
RACI cho thay đổi: `orders_owner = A`; `orders_steward, platform_custodian = R`; `privacy_officer` và ba consumer trên `= C`, với đúng một A.

## R4 · Lineage và độ phủ

Nguồn số liệu: `results/lineage/deck/events.jsonl`, `results/lineage/deck/impact.json`, `results/lineage/full/impact.json`.

Run `normalize_orders` của deck có ID `7924f02e-8cad-5692-bb04-7b3993fccb16`, cũng được gắn vào `_ol_run_id` của Silver.
Đường cột là `source.orders/status → bronze.order_events/after.status → silver.orders/status → serving.orders_agent/order_status`.
Deck quan sát 2/3 cạnh nên tác động từ nguồn tới view là POSSIBLE_IMPACT, trong khi đường từ Bronze tới view đã là CONFIRMED_IMPACT.
Full bổ sung cặp START/COMPLETE của `ingest_orders` cho cạnh nguồn tới Bronze, đạt 3/3 và xác nhận toàn đường; chỉ các run đúng vòng đời, cùng job và thuộc batch mới đóng góp cạnh.
Ca giữ Gold phát FAIL với output rỗng, tránh coi đầu ra chưa công bố là bằng chứng thành công.

## R5 · Quyền đọc và lưu giữ

Nguồn số liệu: `results/audit.jsonl`, `results/access.json`, `results/pii.json` (`errors`), `docs/LEGAL_NOTES.md`.

`req-01` của agent NORTH được ALLOW_REGION và đọc một hàng 240.000 VND, còn `req-03` tự yêu cầu SOUTH bị REGION_DENIED, trả rỗng và thực hiện 0 SQL.
Corpus công khai ghi 78 TP, 0 FP, 0 FN, precision/recall bằng 1 và `errors = []`; chưa quan sát lỗi trên corpus này, không suy rộng thành bảo đảm cho mọi văn bản.
Nhãn restricted của họ tên, email, điện thoại, CCCD và projection giới hạn giúp loại cột định danh ngay cả khi detector bỏ sót; `customer_id` vẫn là mã liên kết nội bộ.
View che email, ghi chú được xử lý span và PEP ràng buộc vùng từ principal, nhưng email đã che và mã đơn vẫn có thể liên kết nên chưa chứng minh khử nhận dạng hoàn toàn.
Theo `docs/LEGAL_NOTES.md`, phạm vi bảo vệ dựa trên Luật 91 Điều 2 khoản 1, 11; Điều 3 khoản 2–4; Điều 14 khoản 1, 3 và Nghị định 356 Điều 3 khoản 1, 7, 11.
Dẫn đề xuất vận hành của lab là giữ quarantine tối đa 30 ngày cho đối soát/phát lại, xóa sớm khi xong mục đích và ghi lý do, người có thẩm quyền cho ngoại lệ; đây không phải thời hạn 30 ngày do luật ấn định hay cơ chế retention đã triển khai, và áp dụng thực tế cần owner/Legal xác nhận.
