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

Tóm tắt cờ phát hiện trong `ket-qua/flags_holdout.csv` khi chạy đúng 1 lần bằng ngưỡng khóa tại tag `lock-d27` (tổng **3 cờ**, không chỉnh ngưỡng):

- `calib_step` trên **`cam01` frame `12–19`**: lệch **`0.75 deg`** (> ngưỡng lô `0.5 deg`), cả xe đỗ (`~13.5 px`) lẫn xe chạy (`~12.2 px`) cùng lệch đều → dấu hiệu calibration **`SNS`**.
- `implied_speed` trên **`track 3` (`95 m/s`)** và **`track 8` (`91 m/s`)** tại **frame `14–15`**: tốc độ bước vượt `40 m/s` kèm hoán đổi chiều dài (`4.31 ↔ 4.40 m`) → lỗi đổi ID **`LBL`**.
- `cam03` (`2.29–2.62 px`) và `cam05` (`2.09–2.18 px`) sạch calibration/đồng bộ; 8/10 track còn lại sạch (`332–408` điểm LiDAR, `size_cv = 0.0`, `max_yaw_jump = 0.0 deg`). Quỹ mở ảnh còn dư `20 / 30` lượt nếu cần xác nhận thêm trên CVAT.

## 4. Quyết định bàn giao và điều kiện

Tổng hợp quyết định theo đơn vị nhỏ nhất (chi tiết đầy đủ trong `ket-qua/qc6.csv` và `ket-qua/decision.md`):

- **`sequence_01`:** Rework `cam03` f8–19 (`SNS`, `1.10 deg`) và `track 3` f10–19 (`LBL`, `size_drift +25%`); Release `cam01`, `cam05` & phần còn lại.
- **`sequence_02`:** **Release** toàn bộ (`0` cờ, frame biên `cam03` f1 `moving−static = 4.5 px`, trung vị `2.24 px < 9 px`).
- **`sequence_03`:** Rework `cam05` f0–9 (`SNS`/`PRC`, `moving−static = 9.7 px`), `track 2` f6–9 (`LBL`, `yaw_flip 180°`) và `track 4/6` f11–12 (`LBL`, ID swap `84 m/s`); Release `cam01`, `cam03` & phần còn lại.
- **`sequence_04`:** Rework `track 5` f0–19 (`LBL`, `l = 9.50 m`) và xóa `track 90` f4–11 (`LBL`/`MDL`, box ma `0` điểm LiDAR); Release cả 3 camera sau khi sửa 2 track trên.
- **`sequence_05` (Hold-out):** Rework `cam01` f12–19 (`SNS`, `0.75 deg`) và `track 3/8` f14–15 (`LBL`, `91–95 m/s`); Release `cam03`, `cam05` & phần còn lại sau khi xử lý 2 lỗi trên.

## 5. Tổng hợp đóng góp và phần nâng cao (nếu có)

- Chi tiết đóng góp cá nhân và Exit ticket nằm trong từng tệp `report/team/<MSSV>_<HoTen>.md`.
- Nếu có làm phần cộng điểm Xưởng tính năng CVAT: xem `ket-qua/cvat_features.md` và mã trong `ket-qua/tinh-nang/`.
