# Báo cáo cá nhân Day 28 — Trương Tuấn Vũ

**MSSV** 2A202603078 · **Nhóm** FivePerson (NHOM226789) · **Vai trò** P5 – Điều phối

## Phần việc và kết quả kiểm tra

Theo [phân công](../../TEAM.md), phần T4 của P5 gồm các mục 33–40 và phản biện các mục 01–05. Trong [bảng phân loại chung](../../ket-qua/triage.json), cả 8 mục 33–40 đều có bằng chứng bằng số.

| Dạng lỗi ở mục 33–40 | Cảm biến (SNS) | Quy trình (PRC) | Mô hình (MDL) | Tổng |
| --- | ---: | ---: | ---: | ---: |
| Bỏ sót | 3 | 2 | 0 | 5 |
| Dự đoán dư | 1 | 1 | 1 | 3 |
| Tổng | 4 | 3 | 1 | 8 |

Trong 3 ca xếp PRC, chỉ 2 ca ở gần khoảng đứt dữ liệu. Với ca còn lại, cần so thời điểm bắt đầu mất dấu giữa các track lân cận. Nhiều track cùng mất dấu ở một thời điểm sẽ củng cố giả thuyết lỗi đồng bộ. Nếu chỉ một vật mất dấu, cần kiểm thêm che khuất và mật độ điểm LiDAR.

## Phản biện các mục 01–05

Cả 5 mục đều có số đo LiDAR và IoU. Hai ca lệch kích thước được xếp LBL. Chênh lệch kích thước giữa nhãn và dự đoán chưa xác định được bên nào sai. Cần so độ phủ cụm điểm trước và sau khi thay đổi kích thước, rồi kiểm tra tính ổn định qua các frame kề nhau. Vì vậy, chưa nên sửa hai nhãn chỉ dựa trên dự đoán của v2.

Trong 3 ca đổi ID, nhóm xếp 2 ca vào MDL và 1 ca vào SNS. Phép kiểm phân biệt là đối chiếu số điểm LiDAR ngay trước và sau khi ID đổi. Nếu cụm điểm vẫn liên tục mà ID thay đổi, cần ưu tiên kiểm tra bộ theo dõi. Nếu số điểm giảm mạnh, cần xem thêm khả năng che khuất trước khi kết luận do cảm biến.

## Kiểm tra hồ sơ nộp

Đối chiếu với [mẫu của nhóm](../../ket-qua/sample40.json) cho thấy cả 40 mã đều duy nhất và khớp từng vị trí trong bảng phân loại. Kiểm tra thứ tự giúp tránh phản biện nhầm phần của người khác khi bảng trên giao diện đã được sắp xếp lại.

Ở mốc sửa nhãn, [bảng sửa](../../ket-qua/fixes.csv) có 2 thao tác trong giới hạn 30. Bản trong hồ sơ cuối trùng từng byte với bản tại tag `fixes-d28`. Ở mốc tổng hợp, [báo cáo nhóm](group_report.md), [quyết định](../../ket-qua/decision.md) và [5 slide](../../ket-qua/present.pdf) cùng đề xuất tạm hoãn phát hành v2.

## Điều rút ra khi đối chiếu số liệu

Trong [bảng phân tích theo lát](../../ket-qua/slices.md), class 5 giảm từ 441 xuống 231 hộp khớp trên 522 hộp nhãn. Mức giảm 210 hộp chiếm 85,7% trong tổng số 245 hộp mất khớp. Còn 4/40 là tỷ lệ episode nghi lỗi nhãn trong một mẫu ưu tiên một số loại lỗi. Hai tỷ lệ trả lời hai câu hỏi khác nhau. Muốn kết luận lỗi nhãn giải thích bao nhiêu phần suy giảm recall, cần rà đúng tập 245 hộp chỉ khớp ở v1.

## Công cụ và cách đối chiếu

AI hỗ trợ soạn báo cáo và kiểm tra số tổng hợp. Phép kiểm tại máy cộng lại số hộp khớp theo 5 class, đối chiếu với tổng của 5 sequence trong [bảng tái lập](../../ket-qua/metrics_repro.md). Hai cách đều cho 5.683 hộp ở v1 và 5.438 hộp ở v2. Phần phản biện dựa trên bằng chứng đã xuất. Các phép kiểm LiDAR nêu trên là đề xuất để phân biệt giả thuyết, chưa được chạy lại trên máy P5.
