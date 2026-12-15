# Recall theo lát dữ liệu — FivePerson · NHOM226789

**Class 5 giảm 40,23 điểm phần trăm**, từ 441 xuống 231 hộp khớp trên cùng 522 hộp nhãn. Riêng class này chiếm 210/245 (85,7%) số hộp mất khớp khi chuyển sang v2.

## So sánh trên cùng tập nhãn

Ghép toàn bộ hộp theo giao thức mặc định của evalkit trước khi lọc. Mỗi hộp nhãn có `lab_match >= 0` được tính là một lần khớp. Cộng số hộp của 5 sequence rồi chia. Chênh lệch tính từ tỷ lệ chưa làm tròn.

| Lát | Recall v1 (TP/GT) | Recall v2 (TP/GT) | v2 − v1 (điểm %) |
| --- | ---: | ---: | ---: |
| Class 1 | 82,84% (3808/4597) | 82,38% (3787/4597) | -0,46 |
| Class 2 | 90,99% (202/222) | 90,99% (202/222) | 0,00 |
| Class 3 | 80,65% (125/155) | 80,65% (125/155) | 0,00 |
| Class 4 | 83,86% (1107/1320) | 82,80% (1093/1320) | -1,06 |
| Class 5 | 84,48% (441/522) | 44,25% (231/522) | -40,23 |
| Dưới 10 m | 92,31% (492/533) | 91,18% (486/533) | -1,13 |
| 10 đến dưới 20 m | 89,15% (1044/1171) | 80,79% (946/1171) | -8,37 |
| 20 đến dưới 40 m | 83,98% (2234/2660) | 78,98% (2101/2660) | -5,00 |
| Từ 40 m | 78,02% (1913/2452) | 77,69% (1905/2452) | -0,33 |
| Dưới 8 điểm | 8,22% (73/888) | 8,00% (71/888) | -0,23 |
| 8–30 điểm | 92,78% (1696/1828) | 89,28% (1632/1828) | -3,50 |
| Trên 30 điểm | 95,46% (3914/4100) | 91,10% (3735/4100) | -4,37 |
| Đầu (0–19) | 88,00% (2427/2758) | 83,76% (2310/2758) | -4,24 |
| Giữa (20–39) | 83,16% (1808/2174) | 79,21% (1722/2174) | -3,96 |
| Cuối (40–59) | 76,86% (1448/1884) | 74,63% (1406/1884) | -2,23 |
| Gần khoảng đứt | 88,46% (1127/1274) | 84,77% (1080/1274) | -3,69 |
| Xa khoảng đứt | 82,21% (4556/5542) | 78,64% (4358/5542) | -3,57 |

Khoảng cách BEV tính bằng √(x² + y²) từ tâm hộp nhãn. Số điểm lấy từ `support.csv` với `src=label` theo frame và ID nhãn trong từng sequence. Một frame được coi là gần khoảng đứt nếu cách một mốc trong `seq["gaps"]` tối đa 2 frame. Mỗi lát đều có ít nhất 30 hộp. Các cách chia có thể chứa cùng một hộp nên chỉ cộng các hàng thuộc cùng một cách chia.

## Diễn giải

- Đối chiếu cùng sequence, frame và ID nhãn cho thấy 5.438 hộp khớp cả hai bản, 245 hộp chỉ khớp v1, 0 hộp chỉ khớp v2 và 1.133 hộp đều bị bỏ sót. Ngoài class 5, mức giảm chỉ còn 35/6.294, tương đương 0,56 điểm phần trăm.
- Trong các dải khoảng cách, nhóm 10 đến dưới 20 m giảm mạnh nhất (98/1.171). Nhóm từ 40 m chỉ mất 8/2.452. Nên kiểm tra tiếp giao giữa class 5 và dải 10–20 m.
- Dưới 8 điểm LiDAR, cả hai bản chỉ khớp khoảng 8% số hộp. Cần kiểm tra che khuất và độ chính xác của nhãn trước khi quy lỗi cho cảm biến.
- Cuối sequence có recall thấp nhất ở cả hai bản, nhưng đầu sequence giảm mạnh nhất. Gần khoảng đứt giảm 3,69 điểm phần trăm, xa khoảng đứt giảm 3,57 điểm. Chênh lệch nhỏ này chưa đủ để quy mức giảm chung cho quy trình.
