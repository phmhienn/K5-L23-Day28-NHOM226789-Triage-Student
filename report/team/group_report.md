# Báo cáo gửi đội mô hình — FivePerson · NHOM226789

## Kết luận ngắn (2 câu)

V2 bỏ sót thêm 245 hộp, trong đó 210 hộp thuộc class 5 (85,7%). Ưu tiên kiểm tra class 5 và các lần đổi ID sau gián đoạn trước khi quyết định phát hành.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp giảm 3,59 điểm phần trăm, từ 83,38% (5683/6816) xuống 79,78% (5438/6816). Precision giảm từ 96,8% xuống 95,9% và Frag tăng từ 207 lên 225.

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | | |
| LBL | | |
| SNS | | |
| PRC | | |

Chờ kết quả phân loại 40 episode. Mẫu v2 ưu tiên một số loại lỗi nên chưa đủ chứng cứ để quy phần giảm recall cho từng nguyên nhân.

## Căn cứ sửa nhãn

Ghi số thứ tự thao tác trong `fixes.csv`, lý do và phép đo LiDAR đã kiểm. Ghi phần chất lượng nhãn khôi phục khi coach trả kết quả.

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

## Recall có trọng số theo class

Dùng cùng trọng số nghịch đảo số hộp nhãn cho v1 và v2. Class 1–5 lần lượt có trọng số 1/4597, 1/222, 1/155, 1/1320 và 1/522. Mỗi class đóng góp 1/5 tổng trọng số, giúp thấy rõ mức suy giảm ở class ít mẫu.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | --- | --- | --- |
| v1 | 4,228192 | 5 | 84,56% |
| v2 | 3,810719 | 5 | 76,21% |

Recall có trọng số giảm 8,35 điểm phần trăm, so với 3,59 điểm khi tính theo số hộp. Class 5 giảm từ 441/522 xuống 231/522. IDSW tăng từ 49 lên 94 lần, trong đó số lần đổi ID sau gián đoạn tăng từ 22 lên 43.

## Quyết định: Release / Hold / Rework — điều kiện: …

Chi tiết trong `ket-qua/decision.md`.
