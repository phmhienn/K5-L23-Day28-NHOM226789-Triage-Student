# Báo cáo cá nhân · Day 28

- MSSV 2A202603195
- Họ và tên Võ Nguyễn Thành Phát
- Nhóm NHOM226789, P3 – Trưởng sửa nhãn

## Việc đã thực hiện

Phần T5 bao gồm 4 ca LBL trong [kết quả T4](../../ket-qua/triage.json) và rà soát mở rộng 5 sequence với 300 frame, 1.763 track và 6.816 hộp. [Bảng sửa nhãn](../../ket-qua/fixes.csv) có 2 thao tác chỉnh hướng ngoài mẫu T4. [Báo cáo nhóm](group_report.md#căn-cứ-sửa-nhãn) ghi căn cứ cho từng dòng.

## Kiểm chứng và điều đã học

Bộ lọc chuyển động trên toàn track cho 12 trường hợp nghi lật hướng. Trong số này, 2 trường hợp có điểm LiDAR xác nhận ở cả hai phía của frame nghi lỗi. Sau khi bù chuyển động xe thu và xoay nhãn 180°, độ lệch giữa hướng nhãn và chuyển động của trung vị đám điểm giảm từ trên 176° xuống dưới 4° ở cả 4 cặp frame. Đây là phép kiểm tính nhất quán, chưa phải điểm khôi phục nhãn của coach.

AI hỗ trợ phân tích số tổng hợp. Phép kiểm cục bộ đối chiếu chuyển động tâm hộp với chuyển động đám điểm. Bản cuối loại đề xuất ở cuối track do thiếu dữ liệu BEV trực tiếp. Trong chính episode nghi sai hướng của T4, hướng nhãn phù hợp với chuyển động ở 5/5 frame.

Xoay hộp 180° vẫn giữ nguyên vùng phủ. Vì vậy, chỉ đếm điểm trong hộp chưa đủ để phân biệt đầu và đuôi xe. Cần kiểm thêm hướng chuyển động qua nhiều frame và cân nhắc khả năng xe chạy lùi.
