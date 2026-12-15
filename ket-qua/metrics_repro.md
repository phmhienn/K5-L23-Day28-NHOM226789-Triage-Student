# Tái lập số liệu — FivePerson · NHOM226789

Cả 8 kết quả khớp với công bố ở độ chính xác hiển thị. Trên cùng 6.816 hộp nhãn, v2 khớp ít hơn 245 hộp và tăng 45 lần đổi ID.

## Gộp 5 sequence

| Chỉ số | Bản | Công bố | Nhóm đo | Lệch so với công bố | Căn cứ |
| --- | --- | ---: | ---: | ---: | --- |
| Recall | v1 | 83,4% | 83,4% | 0,0 điểm % | 5683/6816 |
| Recall | v2 | 79,8% | 79,8% | 0,0 điểm % | 5438/6816 |
| Precision | v1 | 96,8% | 96,8% | 0,0 điểm % | 5683/5869 |
| Precision | v2 | 95,9% | 95,9% | 0,0 điểm % | 5438/5673 |
| IDSW | v1 | 49 | 49 | 0 | 49 lần đổi ID |
| IDSW | v2 | 94 | 94 | 0 | 94 lần đổi ID |
| Frag | v1 | 207 | 207 | 0 | 207 lần khôi phục sau gián đoạn |
| Frag | v2 | 225 | 225 | 0 | 225 lần khôi phục sau gián đoạn |

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% | 98,7% | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% | 100,0% | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% | 86,4% | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% | 98,7% | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% | 98,8% | 9 | 41 |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% | 98,0% | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% | 98,9% | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% | 85,1% | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% | 97,5% | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% | 98,1% | 16 | 43 |

## Giao thức và phép kiểm tra

Ghép từng frame theo BEV IoU ≥ 0,3, ưu tiên cặp có IoU cao nhất còn khả dụng, mỗi hộp ghép tối đa một lần, bỏ qua class. Recall lấy tổng TP chia tổng nhãn, precision lấy tổng TP chia tổng dự đoán. Cộng số đếm trên cả 5 sequence trước khi chia.

IDSW so ID dự đoán với lần khớp gần nhất trên cùng track nhãn. Frag cộng số đoạn khớp trừ một cho từng track có khớp. Khi chỉ đếm đổi ID giữa hai frame liền kề, IDSW giảm xuống 27 ở v1 và 51 ở v2. Như vậy 22 và 43 lần đổi ID tương ứng xảy ra sau khoảng gián đoạn khớp. Recall và precision giữ nguyên.

## Lệnh đã chạy

```powershell
.\.venv\Scripts\python.exe -X utf8 -m evalkit --metrics all --v1
.\.venv\Scripts\python.exe -X utf8 -m evalkit --metrics all
.\.venv\Scripts\python.exe -X utf8 -m evalkit --metrics all --consecutive-idsw
.\.venv\Scripts\python.exe -X utf8 -m evalkit --metrics all --v1 --consecutive-idsw
```
