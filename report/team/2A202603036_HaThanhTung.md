# Báo cáo cá nhân Day 28

**Hà Thanh Tùng** (2A202603036)

Nhóm FivePerson (NHOM226789), P4 phụ trách báo cáo

## Phần việc của mình

Ở T4, mình rà các mục 25–32 theo thứ tự trong [mẫu của nhóm](../../ket-qua/sample40.json). Trong 8 episode có 7 ca bỏ sót và 1 ca dự đoán dư. Mình giữ 6 mã SNS và 2 mã PRC, bổ sung vào [bảng phân loại](../../ket-qua/triage.json) lý do chọn mã và cách kiểm tra khi còn hai khả năng.

Khi phản biện 5 mục 33–37 của Vũ, mình chú ý đến một trường hợp được xếp PRC dù ở xa khoảng đứt và có trung vị dưới 8 điểm LiDAR. Các episode kéo dài có thể chồng lên nhau dù từng vật mất dấu ở những thời điểm khác nhau. Mình đề nghị so frame bắt đầu lỗi của các track lân cận trước khi kết luận có sự cố đồng bộ. Phần rà soát này dựa trên số liệu đã xuất, mình chưa xem lại điểm LiDAR gốc.

Ở T6, mình đối chiếu số liệu của Hiện với kết quả phân loại của Huy và căn cứ sửa nhãn của Phát để hoàn thiện [báo cáo nhóm](group_report.md), [quyết định phát hành](../../ket-qua/decision.md) và [5 slide trình bày](../../ket-qua/present.pdf).

## Kết quả mình kiểm lại

Mình cộng số hộp khớp của từng class trong [bảng phân tích](../../ket-qua/slices.md). Tổng hai bản lần lượt là 5.683 và 5.438, khớp với [bảng đo gộp](../../ket-qua/metrics_repro.md). Riêng class 5 mất 441 − 231 = 210 hộp. Bốn class còn lại cộng lại chỉ mất 35 hộp. Như vậy, 210/245 hộp mất khớp tập trung ở một class.

Điều khiến mình cân nhắc nhất là con số 4/40 ca nghi lỗi nhãn. Cả 4 ca đều liên quan đến kích thước hoặc hướng. Trong khi đó, câu hỏi cần trả lời là vì sao v2 bỏ sót thêm 245 hộp. Muốn biết nhãn góp bao nhiêu vào mức giảm này, mình phải quay lại đúng những hộp mà v1 đã phát hiện được. Vì vậy, mình đề xuất tạm hoãn phát hành và kiểm tra class 5 trước.
