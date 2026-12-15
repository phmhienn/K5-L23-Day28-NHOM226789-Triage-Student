# Đánh giá mô hình 3D v2

**FivePerson (NHOM226789) đề xuất tạm hoãn phát hành v2 (Hold).** Trong 245 hộp mà v1 phát hiện được nhưng v2 bỏ sót, 210 hộp thuộc class 5 (85,7%). Chưa đủ bằng chứng để quy mức giảm này cho nhãn.

## So sánh trên cùng 6.816 hộp nhãn

Nhóm [đo lại trên 5 sequence](../../ket-qua/metrics_repro.md) với BEV IoU ≥ 0,3, ưu tiên cặp có IoU cao nhất và bỏ qua class khi ghép. Precision giảm từ 96,8% xuống 95,9%. Số lần gián đoạn rồi khớp lại (Frag) tăng từ 207 lên 225.

| Cách tính recall | v1 | v2 | Mức giảm |
| --- | ---: | ---: | ---: |
| Gộp theo hộp | 5.683/6.816 = 83,38% | 5.438/6.816 = 79,78% | 3,59 điểm % |
| Mỗi class góp 1/5 | 4,228192/5 = 84,56% | 3,810719/5 = 76,21% | 8,35 điểm % |

Class 5 chỉ chiếm 522/6.816 hộp. Để thấy rõ mức giảm ở class ít mẫu, nhóm cho mỗi class trọng số ngang nhau. Cả hai bản dùng trọng số mỗi hộp lần lượt là 1/4597, 1/222, 1/155, 1/1320 và 1/522 cho class 1 đến 5. Nhóm tính chênh lệch trước khi làm tròn.

## Ba việc cần kiểm tra theo thứ tự ưu tiên

| Ưu tiên và giả thuyết | Bằng chứng | Việc đề nghị |
| --- | --- | --- |
| 1. Mô hình bỏ sót class 5 | Số hộp khớp giảm từ 441/522 xuống 231/522. Bốn class còn lại chỉ mất 35/6.294 hộp. | So từng ca với v1. Kiểm tra bao nhiêu trong 210 hộp nằm ở dải 10 đến dưới 20 m, nơi recall giảm 8,37 điểm %. |
| 2. Bộ theo dõi gán lại ID | IDSW tăng từ 49 lên 94. Trong 45 lần tăng thêm, 24 lần xảy ra giữa hai frame liền kề và 21 lần sau gián đoạn khớp. | Kiểm tra riêng cách nối track khi vật vẫn hiện diện và khi vật xuất hiện trở lại. |
| 3. Tín hiệu LiDAR thưa hoặc dữ liệu bị đứt | Với dưới 8 điểm, hai bản chỉ khớp 73/888 và 71/888 hộp. Recall giảm gần như nhau ở gần và xa chỗ đứt (3,69 và 3,57 điểm %). | Đối chiếu thời điểm mất điểm của các vật lân cận với lúc v2 mất dấu. |

## Phân loại 40 episode của v2

| Nguyên nhân dự kiến | Cảm biến (SNS) | Mô hình (MDL) | Quy trình (PRC) | Nhãn (LBL) |
| --- | ---: | ---: | ---: | ---: |
| Số episode | 14/40 | 13/40 | 9/40 | 4/40 |
| Tỷ lệ | 35% | 32,5% | 22,5% | 10% |

Nhóm đối chiếu đủ [40 mã trong mẫu](../../ket-qua/sample40.json) với [40 mục có số đo](../../ket-qua/triage.json). Một số kết luận còn tạm thời. Chẳng hạn, chỉ 5/9 ca xếp PRC nằm sát khoảng đứt dữ liệu.

Mẫu ưu tiên lỗi đổi ID, class, hướng và kích thước. Chỉ 12/40 episode là bỏ sót. Để xác định từng nguyên nhân góp bao nhiêu vào mức giảm recall, cần kiểm tra [245 hộp chỉ khớp v1](../../ket-qua/slices.md) theo cùng sequence, frame và ID nhãn.

## Căn cứ sửa nhãn

Nhóm rà 300 frame và dùng 2/30 thao tác, đều ngoài mẫu. Sau khi bù chuyển động xe thu, nhóm kiểm lại từng đề xuất bằng quỹ đạo và điểm LiDAR. Cả 6/6 hộp có ít nhất 3 điểm BEV trong vùng kiểm tra. Nhóm xoay hướng nhãn 180°, giữ nguyên tâm và kích thước.

- **Dòng 1, sequence 02.** Hướng nhảy trên 160° rồi quay lại. Sau sửa, góc lệch so với chuyển động của cụm điểm dưới 4° ở cả hai phía.
- **Dòng 2, sequence 04.** Hướng cũng nhảy trên 160° hai lần. Sau sửa, độ lệch dưới 4° so với cụm điểm và dưới 15° so với chuyển động tâm hộp.

Nhóm giữ nguyên 4 ca nghi lỗi nhãn trong mẫu. Hướng phù hợp với chuyển động ở 5/5 frame của ca nghi lật. Thử đổi kích thước ở 3 ca còn lại làm mất 14 điểm BEV và không thu thêm điểm nào.

**Điều kiện xem xét lại.** Nhóm [đề xuất lấy v1 làm mốc](../../ket-qua/decision.md). Bản sửa cần khớp ít nhất 5.683/6.816 hộp, trong đó có ít nhất 441/522 hộp class 5, và đổi ID tối đa 49 lần.
