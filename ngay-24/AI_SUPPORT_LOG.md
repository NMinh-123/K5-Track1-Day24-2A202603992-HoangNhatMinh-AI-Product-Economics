# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm, và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Phần A · ba báo cáo | Claude Code (Opus 5.5) lập báo cáo kết quả, bảng cân đối, lưu chuyển tiền và nháp câu 1–4 | Đọc lại từng giao dịch dòng 7–17, soát ghi nhận theo kỳ (240 trả trước chỉ ghi 20/tháng, 90 của Y ghi tháng 2) | Ô tự kiểm cột G dòng 23–72 báo Đạt; lợi nhuận 3 tháng −174, tiền cuối kỳ 921 khớp bảng cân đối; tự tính tay tiền tháng 2 (−88) |
| NV1–3 · nhập số Đề bài 1 | Nhập số của đề SổSạch vào sheet 1–3 và ghi nguồn từng dòng | Chọn Đề bài 1 vì nhóm chưa có số chi phí thật cho sản phẩm chung | Đối chiếu từng ô với docs/02 (gõ 26170, 8%, 1,5 phút); chi phí mỗi việc 704 đồng tính tay khớp B24 |
| Tính lại file khi không có Excel | Tính công thức bằng thư viện Python `formulas` rồi ghi giá trị đã tính vào file, giữ nguyên công thức | Yêu cầu dựng lại mô hình 24 tháng độc lập bằng Python để đối chiếu | Phát hiện thư viện tính sai hàm MATCH(TRUE(),INDEX(…)) (tháng hết tiền, hoàn vốn); đã sửa cách tính, NPV ba kịch bản, tháng hết tiền 7 và độ nhạy khớp mô hình độc lập |
| NV4–5 · quyết định và slide | Nháp 5 câu quyết định, luật xử lý và 3 slide từ số trong file | Chọn Thử nghiệm nhỏ vì cơ sở NPV +935 triệu nhưng xấu hết tiền tháng 7 | Chạy `tom_tat.py` và `kiem_nop_bai.py`; mọi số trên Slide 2 và câu 5 khớp sheet 4, 5; cần tự đọc lại và viết lại bằng lời của mình trước khi nộp |
