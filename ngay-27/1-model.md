# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Cá nhân tải Keeply và tự thanh toán gói 99.000đ/tháng; không có doanh nghiệp hoặc nền tảng trung gian ký séc.
- Ai dùng: Chính người đăng ký dùng app hằng tuần để ghi và xem lại biên bản họp.
- Chạm người dùng cuối: Không có trung gian vì người dùng cuối tự cài app, tạo tài khoản và thanh toán trực tiếp.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì cá nhân tự trả tiền gói 99.000đ/tháng, chính người trả tiền mở app hằng tuần và Keeply chạm trực tiếp người dùng cuối mà không qua bên trung gian.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Đăng ký mới | Đo được hôm nay | Khối 2: 12.000 người đăng ký trong tháng đầu |
| Kích hoạt tuần đầu | Đo được hôm nay | Khối 2: 4.080 người ghi xong ít nhất một biên bản trong ngày đầu |
| Tỷ lệ dùng thử → trả tiền | Đo được hôm nay | Khối 2: tỷ lệ chuyển đổi 5,1% |
| Retention theo tuần | Đo được hôm nay | Khối 2: bảng phần trăm đợt còn dùng trong W0–W7 |
| Người trả tiền cuối tháng | Đo được hôm nay | Khối 2: 610 người trả tiền |
| CAC cho người trả tiền | Đo được hôm nay | Khối 1: 420.000đ cho mỗi người trả tiền |
| Chi phí AI cho người trả tiền | Đo được hôm nay | Khối 1: trung bình 28.000đ/tháng; người dùng nặng 85.000đ/tháng |
| LTV thực tế | Chưa đo được, làm được trong 2 tuần | Cần ghép dữ liệu thanh toán theo đợt, doanh thu trừ hoàn tiền và chi phí AI; theo dõi ít nhất 2 chu kỳ thanh toán |
