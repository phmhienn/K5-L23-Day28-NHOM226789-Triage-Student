# Báo cáo cá nhân Day 28 — Phạm Trọng Hiện

**MSSV** 2A202603218 · **Nhóm** FivePerson (NHOM226789) · **Vai trò** P1 – Trưởng đánh giá

## Kết quả phần đánh giá

- **T2 — [Tái lập số liệu](../../ket-qua/metrics_repro.md).** Cả 8 chỉ số gộp khớp số công bố ở độ chính xác hiển thị. Trên 6.816 hộp nhãn, số hộp khớp giảm từ 5.683 xuống 5.438. IDSW tăng từ 49 lên 94 lần.
- **T3 — [Phân tích 17 lát dữ liệu](../../ket-qua/slices.md).** Class 5 có mức giảm recall lớn nhất, từ 84,48% (441/522) xuống 44,25% (231/522). Dải 10 đến dưới 20 m giảm 8,37 điểm phần trăm. Cần kiểm tra mức giao nhau giữa hai lát trước khi giải thích nguyên nhân.
- **T6 — [Recall có trọng số](group_report.md).** Khi mỗi class đóng góp ngang nhau, recall giảm từ 84,56% xuống 76,21%. Mức giảm 8,35 điểm phần trăm lớn hơn mức giảm gộp 3,59 điểm vì class 5 chỉ chiếm 522/6.816 hộp nhưng có tới 210/245 hộp mất khớp.

## Kiểm chứng và điều rút ra

Khi chỉ đếm hai frame liền kề, IDSW còn 27 lần ở v1 và 51 lần ở v2. Như vậy 21 trong 45 lần tăng thêm liên quan đến đổi ID sau gián đoạn. Cần ghi rõ quy tắc đếm khi so sánh tracker.

Kết quả đối chiếu trên cùng tập nhãn cho thấy 5.438 hộp khớp cả hai bản, 245 hộp chỉ khớp v1 và 1.133 hộp đều bị bỏ sót. Tổng ba nhóm bằng 6.816 hộp. Số liệu xác định được nhóm cần ưu tiên kiểm tra, còn nguyên nhân cần đối chiếu bằng chứng từng episode.

## Phạm vi và công cụ

AI hỗ trợ chạy evalkit cục bộ, tổng hợp và soạn báo cáo. Kiểm tra chéo bằng tổng TP/GT của 5 sequence, đối chiếu các lát class với kết quả gộp và chạy lại với `--consecutive-idsw`. Bộ kiểm thử đạt 9/9.

Ở T4, mình được phân công phân loại các mục 01–08 và phản biện các mục 09–13 theo [thứ tự mẫu](../../ket-qua/sample40.json). [Bảng phân loại chung](../../ket-qua/triage.json) đã có đủ 8 mục thuộc phần của mình, mỗi mục đều có bằng chứng bằng số.
