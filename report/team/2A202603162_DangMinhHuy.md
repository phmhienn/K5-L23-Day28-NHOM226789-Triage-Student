# Báo cáo cá nhân · Day 28

- MSSV: 2A202603162
- Họ và tên: Đặng Minh Huy
- Mã nhóm: NHOM226789 · Vai trò: P2 – Trưởng phân loại

## Việc đã thực hiện

- T4 (45–90′): chạy `python -m evalkit --sample NHOM226789` (gói tại `data/student_pack`, kiểm bằng `python check_setup.py`), xuất `ket-qua/sample40.json` — 40 episode trên tổng 1009 (id 16, miss 12, fp 4, size 4, yaw 3, cls 1).
- T4: đối chiếu danh sách 40 episode giữa `sample40.json` và bảng "Mẫu của NHOM226789" trong `error_triage.html` (khớp 40/40).
- T4: gán nguyên nhân gốc và bằng chứng có số cho 40 episode, hợp nhất `ket-qua/triage.json` — phân bố LBL 4 · MDL 13 · SNS 14 · PRC 9; dạng lỗi và phần trùng lặp số liệu đã kiểm tra lại sau nhập.

## Kiểm chứng và điều đã học

- Kết quả đã kiểm: nhập `triage.json` lại vào `error_triage.html` sau khi xuất, trang báo "Đã gán 40/40, có số trong bằng chứng 40/40".
- Cách kiểm: đối chiếu từng mã episode trong tệp xuất với `sample40.json` và với bảng trên giao diện.
- Điều đã học: mẫu 40 episode cố định theo mã nhóm ưu tiên các loại lỗi khác nhau (miss/fp/id/cls/yaw/size) nên không suy rộng thẳng phân bố nguyên nhân của mẫu sang tổng thể 1009 episode; cần đọc kèm cột điểm LiDAR, khoảng cách và khoảng đứt dữ liệu trước khi gán nguyên nhân.
