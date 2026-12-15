# Báo cáo cá nhân · Day 28

- MSSV 2A202603078
- Họ và tên Trương Tuấn Vũ
- Mã nhóm NHOM226789 · P5 – Điều phối

## Việc đã thực hiện

- T1 · Đối chiếu mã nhóm và phân công của 5 thành viên trong [TEAM.md](../../TEAM.md).
- T4 · Kiểm tra 8 mục 33–40 trong [bảng phân loại](../../ket-qua/triage.json) theo [thứ tự mẫu](../../ket-qua/sample40.json). Cả 8 mục đều có bằng chứng bằng số, gồm 5 ca bỏ sót và 3 ca dự đoán dư.
- T4 · Phản biện các mục 01–05. Với 2 ca lệch kích thước, cần đối chiếu độ phủ điểm LiDAR trước khi kết luận nhãn sai. Với 3 ca đổi ID, cần so mật độ điểm trước và sau khi đổi ID để phân biệt lỗi theo dõi với mất tín hiệu.
- T5 · Đối chiếu [bảng sửa nhãn](../../ket-qua/fixes.csv) với tag `fixes-d28`. Tệp giữ nguyên 2 thao tác sửa hướng.
- T6 · Kiểm tra đủ 5 báo cáo cá nhân. [Báo cáo nhóm](group_report.md), [quyết định](../../ket-qua/decision.md) và [5 slide](../../ket-qua/present.pdf) thống nhất đề xuất tạm hoãn phát hành v2.

## Kiểm chứng và điều đã học

AI hỗ trợ tổng hợp và soạn báo cáo. Để kiểm lại số liệu, nhóm cộng số hộp khớp theo [5 class](../../ket-qua/slices.md) và đối chiếu với tổng của [5 sequence](../../ket-qua/metrics_repro.md). Cả hai cách đều cho 5.683 hộp ở v1 và 5.438 hộp ở v2.

Trong 245 hộp mất khớp, 210 hộp thuộc class 5. Còn 4/40 là tỷ lệ episode nghi lỗi nhãn trong mẫu v2. Hai tỷ lệ dùng đơn vị đếm khác nhau. Muốn biết lỗi nhãn góp bao nhiêu vào mức giảm recall, cần kiểm tra trực tiếp 245 hộp chỉ khớp ở v1.
