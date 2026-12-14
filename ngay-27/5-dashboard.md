# Trạm 5 · Operating Dashboard

- Sản phẩm: Keeply
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Kích hoạt ngày đầu · hiện 34% · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Kích hoạt ngày đầu | 34% · 4.080 ÷ 12.000 | Xanh ≥40% · Vàng 35%-<40% · Đỏ <35% | TỰ ĐO | G1 · trễ 4–6 tuần | ĐỎ |
| BÁO SỚM | L2 | Dùng thử → trả tiền | 5,1% · số của Khối 2 | Xanh ≥6% · Vàng 4%-<6% · Đỏ <4% | TỰ ĐO | G1 · trễ 1 tháng | VÀNG |
| BÁO SỚM | L3 | Retention tuần 4 | 20% · đợt 3 đang ở 20% ở W4 | Xanh ≥35% · Vàng 30%-<35% · Đỏ <30% | TỰ TÍNH | G2 · trễ 2–3 tháng | ĐỎ |
| VẬN HÀNH | O1 | Thời gian đến giá trị đầu tiên | Chưa có số tháng đầu | Chưa có mốc | TỰ ĐO | L1 · trễ 1 tuần | XÁM |
| VẬN HÀNH | O2 | Chi phí AI cho người trả tiền | 28.000đ/tháng · mức trung bình | Xanh ≤28.000đ · Vàng >28.000-42.000đ · Đỏ >42.000đ | TỰ TÍNH | G2 · trễ 1 tháng | XANH |
| VẬN HÀNH | O3 | Số cuộc họp ghi mỗi người trả tiền | Chưa có số tháng đầu | Chưa có mốc | TỰ ĐO | L3 · trễ 2–4 tuần | XÁM |
| KẾT QUẢ | G1 | Doanh thu định kỳ | 60.390.000đ/tháng · 610 × 99.000đ | Xanh ≥60.000.000đ · Vàng 50.000.000-<60.000.000đ · Đỏ <50.000.000đ | TỰ TÍNH | — | XANH |
| KẾT QUẢ | G2 | LTV trên CAC | Chưa có số vòng đời | Xanh ≥3 · Vàng 2-<3 · Đỏ <2 | TỰ TÍNH | — | XÁM |

## 5 luật (⏹ = luật ngừng)

1. NẾU L1 kích hoạt ngày đầu <35% TRONG 2 đợt liên tiếp VÀ mỗi đợt ≥1.000 tài khoản THÌ Dừng mở rộng ngân sách quảng cáo và phỏng vấn 20 người mới KHÔNG THÌ Không đổ thêm quảng cáo chỉ để kéo đăng ký ⏹
2. NẾU L3 retention tuần 4 <30% TRONG 2 đợt liên tiếp VÀ mỗi đợt ≥1.000 tài khoản THÌ Ngừng thử nghiệm tính năng không làm tăng biên bản thứ hai KHÔNG THÌ Không gọi đăng ký tăng là thành công ⏹
3. NẾU O2 chi phí AI theo người trả tiền >42.000đ/tháng TRONG 2 tuần VÀ đo trên ≥100 người THÌ Giới hạn độ dài xử lý 60 phút và gói giới hạn cho người nặng KHÔNG THÌ Không giảm giá để bù lãi gộp
4. NẾU L2 dùng thử → trả tiền <4% TRONG 2 tháng VÀ ≥1.000 tài khoản THÌ Dừng chiến dịch onboarding không làm tăng kích hoạt KHÔNG THÌ Không mua thêm lưu lượng rộng
5. NẾU O1 thời gian đến giá trị đầu tiên >72 giờ TRONG 2 tuần VÀ ≥100 tài khoản THÌ Gắn nhắc nhở 24 giờ và gọi hỗ trợ 20 tài khoản chậm nhất KHÔNG THÌ Không bỏ qua kích hoạt chậm để chạy quy mô

- GUARDRAIL: Khi đẩy L1 kích hoạt ngày đầu, L3 retention tuần 4 không được giảm dưới 30%; hạ dưới 30% trong 2 đợt thì chiến dịch kích hoạt dừng.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1, vì L1 =34% đã vượt ngưỡng đỏ <35% từ Khối 2 và hướng đợt 3 đang có retention 20%; Luật 2 chưa đủ mẫu 2 đợt liên tiếp.

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 Kích hoạt ngày đầu | ≥40% | Báo cáo cohort activation .csv và log ghi biên bản | FIX: thay dòng onboarding và email nhắc 24 giờ |
| Ngày 60 | L3 Retention tuần 4 | ≥35% | Báo cáo cohort W4 và log biên bản theo tài khoản | PIVOT: đổi luồng kích hoạt sang template họp; nếu vẫn <30% thì KILL |
| Ngày 90 | G1 Doanh thu định kỳ | ≥60.000.000đ/tháng | Cổng thanh toán và hóa đơn tháng thứ 3 | PIVOT sang gói theo nhóm nếu <50.000.000đ trong 2 tháng; KILL nếu không đạt sau FIX/PIVOT |

- KILL CRITERIA: Dừng Keeply vào 14/03/2027 nếu L3 retention tuần 4 <30% và L2 chuyển đổi <4% trong 2 chu kỳ liên tiếp.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| O1 · Thời gian đến giá trị đầu tiên | Gắn timestamp đăng ký, tạo và xem biên bản đầu tiên | 28/12/2026 |
| O3 · Số cuộc họp ghi mỗi người trả tiền | Trạng thái biên bản hoàn chỉnh và khóa tài khoản người trả tiền | 31/12/2026 |
| G2 · LTV trên CAC | Ghép thanh toán 18 tháng, hoàn tiền, chi phí AI và CAC quảng cáo | 14/06/2028 |
