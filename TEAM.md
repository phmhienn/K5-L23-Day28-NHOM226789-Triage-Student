# Thành viên và phân công · Day 28

- Tên nhóm: FivePerson
- Mã nhóm dùng cho evalkit và giao diện: `NHOM226789`

| Họ và tên | MSSV | Vai trò | Phần việc |
| --- | --- | --- | --- |
| Phạm Trọng Hiện | 2A202603218 | P1 – Trưởng đánh giá | Tái lập chỉ số v1/v2 trước phút 30, hoàn thành các lát dữ liệu trước phút 45. Tính recall có trọng số và gửi bảng cho P4. |
| Đặng Minh Huy | 2A202603162 | P2 – Trưởng phân loại | Lấy mẫu chung, đối chiếu thứ tự với giao diện, hợp nhất kết quả và gửi `triage.json`, `sample40.json` trước phút 90. |
| Võ Nguyễn Thành Phát | 2A202603195 | P3 – Trưởng sửa nhãn | Tổng hợp các ca LBL, kiểm chứng bằng LiDAR, xuất `fixes.csv` cho P5 trước phút 107. Gửi căn cứ sửa cho P4. |
| Hà Thanh Tùng | 2A202603036 | P4 – Trưởng báo cáo | Kiểm tra bằng chứng, viết `group_report.md` và `decision.md`. Chốt nội dung 5 slide và xuất `present.pdf` trước phút 130. |
| Trương Tuấn Vũ | 2A202603078 | P5 – Điều phối | Chốt mã nhóm, kiểm quyền đọc của coach, dựng khung 5 slide, kiểm hồ sơ, tạo và đẩy tag phút 110 và 135, đẩy nhánh nộp. |

## Phân loại và phản biện chéo (phút 45–90)

Dùng số thứ tự từ 01 đến 40 trong danh sách `sample40.json` do P2 xuất. Mỗi người đối chiếu mã episode trước khi làm, kể cả khi đã sắp xếp lại bảng trên giao diện.

| Người | Phân loại 8 episode | Phản biện 5 episode |
| --- | --- | --- |
| P1 – Hiện | 01–08 | 09–13 của Huy |
| P2 – Huy | 09–16 | 17–21 của Phát |
| P3 – Phát | 17–24 | 25–29 của Tùng |
| P4 – Tùng | 25–32 | 33–37 của Vũ |
| P5 – Vũ | 33–40 | 01–05 của Hiện |

- Phút 45–70: Mỗi người ghi mã nguyên nhân và bằng chứng có số cho 8 episode, xuất bản nháp cho người phản biện qua kênh nội bộ.
- Phút 70–80: Phản biện chéo. Người phụ trách cập nhật bản của mình, gửi P2 bản cuối và báo P3 các ca nghi lỗi nhãn.
- Phút 80–90: P2 hợp nhất, kiểm đủ 40 mã duy nhất đúng mẫu và 40 bằng chứng có số. P1–P5 cùng xử lý các ca còn bất đồng.
- Trước phút 130: Mỗi người hoàn thành `report/team/<MSSV>_<HoTen>.md` để P5 kiểm tra trước khi nộp. Phút 175–180 mỗi người tự gửi exit ticket.

## Vai trò theo đề bài

| Mã | Vai trò | Dẫn chặng | Việc chính |
| --- | --- | --- | --- |
| P1 | Trưởng đánh giá | T2–T3 (10–45′) | Chạy `evalkit`, giữ `metrics_repro.md` và `slices.md`; mọi số đều có tử số và mẫu số |
| P2 | Trưởng phân loại | T4 (45–90′) | Giữ `triage.json`; mỗi nguyên nhân gốc có bằng chứng bằng số |
| P3 | Trưởng sửa nhãn | T5 (90–110′) | Giữ `fixes.csv`; mỗi thao tác sửa có bằng chứng LiDAR ghi kèm |
| P4 | Trưởng báo cáo | T6 (110–135′) | Giữ `report/team/group_report.md`, `decision.md`, `present.pdf` |
| P5 | Điều phối | cả buổi | Giữ giờ, kiểm mốc nộp và tag, giữ quy tắc bảo mật dữ liệu |

Trưởng đánh giá dẫn cả T2 và T3. Nhóm 5 người có Điều phối riêng. Nhóm 4 người giao Trưởng sửa nhãn kiêm Điều phối. Ở T4, chia 40 episode cho cả nhóm và phản biện chéo ít nhất 5 episode của người khác mỗi người.

Điền tệp này trước phút 10. Dùng mã nhóm 2–24 ký tự gồm chữ in hoa không dấu, số, dấu - hoặc _. Giữ nguyên mã đến lúc nộp. Từng thành viên ghi phần đóng góp và điều đã học vào [mẫu báo cáo cá nhân](templates/individual_report.md).
