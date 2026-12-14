# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: T054 (Lớp L2A)
- Nhánh thực hiện: A
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md)

## 2. Tóm tắt ngưỡng và kết quả kiểm định

- Bảng ngưỡng đã xác định từ phân bố track_health: xem `ket-qua/thresholds.yaml`.
- Bảng đúng/sai bộ kiểm tra và tách calibration vs đồng bộ: xem `ket-qua/check_report.md`.
- Quỹ lượt mở ảnh đã ghi trước hold-out: `10 / 30` lượt; còn `20` lượt. Chi tiết nằm trong `ket-qua/audit_log.csv`.
- Các ngưỡng cố định/quan trọng: `calib_deg = 0.5` không đổi; `calib_min_frames = 3`; `moving_px = 6.0 px`; `moving_speed_ms = 1.5 m/s`; `size_cv = 0.05`; `yaw_jump_deg = 120°`; `v_max_car_ms = 40 m/s`; `no_support_frames = 3`.

## 3. Kết quả sequence kiểm tra (sequence 05)

Tóm tắt cờ phát hiện trong `ket-qua/flags_holdout.csv` sau tag `lock-d27`:

Chưa có gói hold-out `sequence_05` trong môi trường làm bài nên chưa chạy sequence 05 và không bịa kết quả. Khi P2 phát và giải nén gói, P2 chạy đúng một lần với ngưỡng đã khóa; P3 ghi thêm lượt xem trong quỹ còn lại vào `audit_log.csv`.

## 4. Quyết định bàn giao và điều kiện

Tổng hợp quyết định theo đơn vị nhỏ nhất sẽ lấy từ `ket-qua/qc6.csv` và `ket-qua/decision.md` do P4 phụ trách.

- Sequence 02 cam03 frame 1 track 7: Release; độ lệch 4.5 px nằm trong ngưỡng không báo cờ.
- Sequence 01 cam03 frame 8-19: Rework theo đơn vị camera/đoạn; calibration đồng nhất xe đỗ và xe chạy, mã `SNS`.
- Sequence 03 cam05 frame 0-9: Rework theo đơn vị camera/đoạn; xe đỗ khớp ~2.1 px còn xe chạy lệch ~12.6 px, bằng chứng lệch đồng bộ `SNS`/`PRC`.
- Các mở lại sau Hold/Rework phải nêu frame, camera và track cụ thể; không Hold cả sequence nếu bằng chứng đã xác định nhỏ hơn.

## 5. Tổng hợp đóng góp và phần nâng cao (nếu có)

- Chi tiết đóng góp cá nhân và Exit ticket nằm trong từng tệp `report/team/<MSSV>_<HoTen>.md`.
- Nếu có làm phần cộng điểm Xưởng tính năng CVAT: xem `ket-qua/cvat_features.md` và mã trong `ket-qua/tinh-nang/`.
