# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Em đề nghị **Thử nghiệm nhỏ 6 tháng với 12 văn phòng kế toán**, bán gói kết hợp 1.990.000 đồng/tháng gồm 1.000 hoá đơn, vượt 2.200 đồng/hoá đơn: kịch bản cơ sở có NPV 24 tháng +935 triệu, nhưng kịch bản xấu thì hết tiền ở tháng 7.

- Từng khách có lãi: biên gộp 68,8%, LTV ÷ CAC 10,1, hoàn vốn CAC 3,3 tháng.
- Cả công ty thì mỏng: tiền mặt thấp nhất ở kịch bản cơ sở chỉ còn 173 triệu, tới tháng 21 mới hoàn vốn.
- Chỉ mở rộng khi sau 6 tháng doanh thu bình quân ≥ 3,71 triệu/văn phòng và chưa mất văn phòng lớn nào.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 704 đồng/hoá đơn (AI 254 · người kiểm tra 250 · khác 200) | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,8% | Sheet 4, C7 |
| LTV ÷ CAC | 10,1 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,6 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 3,3 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 8,0 tháng | Sheet 4, D12 |
| NPV 24 tháng | 935 triệu đồng | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | −5.002 triệu đồng | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | tháng 7 | Sheet 5, D47 |

## Slide 3 · Rủi ro

**Biến nguy hiểm nhất: doanh thu bình quân mỗi văn phòng.** Chỉ giảm 20% là NPV từ +935 triệu xuống −1.965 triệu. Em lo biến này nhất vì 65% doanh thu đến từ văn phòng lớn, mà nhóm này đang trả 8,59 triệu/tháng, bằng 107% lương một nhân viên nhập liệu, nên có lý do để bỏ đi. Nếu họ bỏ đi và chỉ còn văn phòng nhỏ thì NPV còn −3.827 triệu.

**Luật xử lý:** NẾU doanh thu bình quân dưới 3,71 triệu đồng/văn phòng/tháng TRONG 2 tháng liên tiếp, tính trên ít nhất 10 văn phòng, THÌ dừng ký thêm khách và làm lại bậc giá cho văn phòng lớn (gói năm có cam kết khối lượng) KHÔNG THÌ giữ giá: không hạ phí vượt dưới giá sàn 2.113 đồng/hoá đơn và không bán gói không giới hạn.

**Mức cảnh báo, xem hằng tuần:** doanh thu bình quân 3,71 triệu · biên gộp 62,3% · CAC tối đa 11,1 triệu · khách mới tháng đầu tối thiểu 10 văn phòng · chi phí cố định tối đa 245 triệu/tháng. Vì kịch bản xấu hết tiền ở tháng 7, trong lúc thử em hoãn tuyển, giữ chi phí cố định 200 triệu/tháng, và cắt chi demo nếu sau tháng 3 khách mới dưới 10 văn phòng/tháng.

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
