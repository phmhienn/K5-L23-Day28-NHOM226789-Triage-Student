# Quyết định phát hành v2

**FivePerson (NHOM226789) đề xuất Hold.** Tiếp tục dùng v1 trong lúc đội mô hình kiểm tra các ca bỏ sót ở class 5 và các lần đổi ID. Hai lần chỉnh hướng nhãn giữ nguyên vùng phủ của hộp trong mặt phẳng BEV, nên riêng hai chỉnh sửa này không thể khôi phục 245 hộp mất khớp.

| Đối tượng | Quyết định | Căn cứ | Người phụ trách và việc cần làm |
| --- | --- | --- | --- |
| Bộ phát hiện v2 | Hold | Recall gộp giảm 3,59 điểm phần trăm. Class 5 chiếm 210/245 hộp mất khớp, dù chỉ có 522/6.816 hộp nhãn. | Đội mô hình đối chiếu 210 hộp với v1, tách theo khoảng cách và số điểm. Kiểm tra cả dự đoán trước khi lọc theo độ tin cậy nếu còn lưu. |
| Bộ theo dõi v2 | Hold | IDSW tăng từ 49 lên 94. Số lần đổi ID giữa hai frame liền kề tăng từ 27 lên 51, còn sau gián đoạn tăng từ 22 lên 43. | Đội theo dõi rà các lần gán ID mới trên cùng track. Đo lại theo cả hai cách đếm để biết phần nào còn lỗi. |
| Hướng nhãn ở sequence 02 | Rework cục bộ | Hướng nhảy trên 160° rồi quay lại. Sau khi xoay 180°, chênh lệch với hướng chuyển động của cụm điểm dưới 4° ở cả hai phía. | P3 đã ghi một lần sửa vào [bảng sửa nhãn](fixes.csv). Đối chiếu kết quả chấm chung khi coach trả điểm. |
| Hướng nhãn ở sequence 04 | Rework cục bộ | Sau khi xoay 180°, hướng nhãn lệch dưới 4° so với chuyển động của cụm điểm và dưới 15° so với chuyển động tâm hộp. | P3 đã ghi một lần sửa. Giữ nguyên phần còn lại của sequence và không nộp lại bảng sửa. |

## Khi nào xét phát hành lại?

Nhóm đề xuất dùng kết quả v1 làm mốc so sánh vì hai phiên bản đã chạy trên cùng 5 sequence.

| Chỉ số | v2 hiện tại | Mốc đề xuất để xét lại |
| --- | ---: | ---: |
| Số hộp khớp trên toàn bộ tập | 5.438/6.816 | Ít nhất 5.683/6.816 |
| Số hộp class 5 khớp | 231/522 | Ít nhất 441/522 |
| Số lần đổi ID (IDSW) | 94 | Tối đa 49 |

P1 đo lại trên cùng bộ nhãn, ghép theo BEV IoU ≥ 0,3 và cộng số đếm của 5 sequence trước khi chia. Nếu bộ nhãn thay đổi, chạy lại cả v1 và bản sửa trên bộ nhãn mới. Báo thêm precision và recall có trọng số để kiểm tra xem việc tìm lại các vật bị bỏ sót có làm tăng dự đoán dư hoặc gây giảm recall ở class khác hay không.

Nếu còn một chỉ số chưa đạt, tiếp tục Hold. Khi đạt cả ba mốc, nhóm xem lại các trường hợp còn bất đồng và kết quả kiểm tra chéo trước khi đề xuất Release.

## Giới hạn của kết luận

Trong [40 episode đã phân loại](triage.json), có 4 ca nghi lỗi nhãn. Cả 4 đều liên quan đến hướng hoặc kích thước. Mẫu ưu tiên một số loại lỗi và chỉ xét v2. Vì vậy, chưa có căn cứ để quy 10% số hộp mất khớp cho nhãn. Muốn trả lời câu hỏi này, cần rà riêng từng hộp chỉ khớp v1 và giữ một nhóm chưa rõ nguyên nhân nếu bằng chứng còn mâu thuẫn.

[Kết quả đo](metrics_repro.md) và [phân tích theo lát](slices.md) ghi số đếm dùng để đối chiếu.
