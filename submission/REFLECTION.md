# Phản tư kỹ thuật

| Nội dung | Ghi nhận |
|---|---|
| Một quyết định kỹ thuật đã đổi sau phép kiểm. Ghi tên phép kiểm và thay đổi. | Lượt test tổng đầu tiên có 86 test đạt nhưng `test_ollama_local_draft` và `test_ollama_local_scope` lỗi khi dùng đường dẫn tạm dài trên Windows. Đổi cấu hình pytest sang một thư mục tạm ngắn dưới `.work/` rồi chạy lại cùng bộ test: 88 đạt, 26 stretch bỏ qua và 2 ca ngoài phạm vi được deselect; giữ nguyên test và thư viện frozen. |
| Một giới hạn còn lại và tình huống ảnh hưởng đến kết quả. | Detector chỉ nhận email, số di động và CCCD theo mẫu; ghi chú chỉ chứa họ tên hoặc địa chỉ có thể không được che. Precision/recall 100% trên corpus công khai không thay thế rà soát dữ liệu thực tế; retention 30 ngày mới là đề xuất của tài liệu lab, chưa có tác vụ xóa tự động trong core. |
| Mức dùng AI theo RULES, công cụ và phần đã dùng nếu có, cùng cách tự kiểm. | Đã dùng OpenAI Codex để đọc tài liệu, sinh mã CP1–CP5, workflow CI, nhãn theo POLICY và văn bản REPORT/REFLECTION. Kiểm chứng bằng fixture/test công khai, `run.py all`, `evaluate.py`, đối chiếu ledger, audit, lineage và manifest frozen; điểm D công khai là 85/85. Nội dung này ghi nhận hỗ trợ AI trong phiên làm bài, không thay cho việc người nộp tự đọc, hiểu và chịu trách nhiệm giải thích bài. |
