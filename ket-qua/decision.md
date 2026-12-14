# Quyết định bàn giao · Day 27

Nguyên tắc quyết định: chỉ `Hold` / `Rework` ở **đơn vị nhỏ nhất đúng với bằng chứng** (theo từng camera/đoạn frame hoặc từng track cụ thể), không giữ cả sequence khi các phần còn lại sạch.

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Mã gốc | Con số làm bằng chứng | Điều kiện mở lại / bàn giao |
| --- | --- | --- | --- | --- | --- |
| `sequence_01` | `cam03`, frame `8–19` | **Rework** | `SNS` | `calib_step = 1.10 deg` (> ngưỡng lô `0.5 deg`); xe đỗ lệch `~18.5 px` và xe chạy lệch `~20.4 px` cùng bản chất | Hiệu chỉnh lại ngoại tham số `cam03` đoạn frame `8–19` đến khi độ lệch trung vị `<= 0.5 deg` (`~9 px`) và chạy lại bộ kiểm tra không còn cờ `calib_step`. |
| `sequence_01` | `track 3`, frame `10–19` (nhãn 3D) | **Rework** | `LBL` | `size_drift = +25%` so với 3 frame đầu; `size_cv = 0.1111` (> ngưỡng `0.05`) | Chỉnh lại kích thước cuboid `track 3` đoạn frame `10–19` ổn định theo LiDAR (`size_cv <= 0.05`) và chạy lại bộ kiểm tra. |
| `sequence_01` | `cam01`, `cam05` (và `cam03` frame `0–7`, trừ `track 3` frame `10–19`) | **Release** | — | Tại frame 0 `cam01`, xe đỗ `track 2` lệch `0.87 px`, xe chạy `track 7` lệch `0.78 px`; không phát sinh cờ calib/sync | Bàn giao ngay các track sạch sau khi hoàn tất sửa `track 3` frame `10–19`. |
| `sequence_02` | Toàn bộ (`cam01`, `cam03`, `cam05`, frame `0–19`) | **Release** | — | `0` cờ trên toàn sequence; kiểm tra trường hợp biên `cam03` frame `1` `track 7` lệch `4.5 px` (< `moving_px = 6.0 px`); `size_cv = 0.0`, `max_yaw_jump_deg = 0.0 deg` cho cả 10 track | Đạt chuẩn bàn giao ngay, không cần điều kiện bổ sung. |
| `sequence_03` | `cam05`, frame `0–9` | **Rework** | `SNS` / `PRC` | `moving_only`: hiệu `moving - static = 9.7 px` (> ngưỡng `6.0 px`); xe đỗ khớp `~2.1 px` (tại frame 3: `3.1 px`) còn xe chạy lệch `~12.6 px` (tại frame 3: `14.7 px`) | Đồng bộ lại timestamp `cam05` với LiDAR đoạn frame `0–9` đến khi hiệu `moving - static <= 6.0 px` và chạy lại bộ kiểm tra. |
| `sequence_03` | `track 2`, frame `6–9` (nhãn 3D) | **Rework** | `LBL` | `yaw_flip`: `max_yaw_jump_deg = 180.0 deg` (> ngưỡng `120 deg`); mũi tên cuboid lật ngược 180° tại frame 7 | Xoay lại hướng heading cuboid `track 2` đoạn frame `6–9` khớp chiều xe thực tế (`max_yaw_jump_deg <= 120 deg`) và chạy lại kiểm tra. |
| `sequence_03` | `track 4` & `track 6`, frame `11–12` (nhãn 3D) | **Rework** | `LBL` | `implied_speed = 84 m/s` (chính xác `84.4–84.5 m/s` > ngưỡng `40 m/s`); mở ảnh `cam01` frame `11–12` xác nhận 2 track đổi vị trí/ID | Tách và gán đúng `track_id` cho `track 4` và `track 6` từ frame `11–12` trở đi đến khi tốc độ bước `<= 40 m/s` và chạy lại kiểm tra. |
| `sequence_03` | `cam01`, `cam03` (và `cam05` frame `10–19`, trừ `track 2/4/6`) | **Release** | — | Không có cờ `calib_step` hay `moving_only` trên `cam01`, `cam03` | Bàn giao các phần sạch sau khi xử lý xong 3 lỗi `LBL` ở `track 2`, `track 4`, `track 6`. |
| `sequence_04` | `track 5`, frame `0–19` (nhãn 3D) | **Rework** | `LBL` | `size_plausible`: `l = 9.50 m, w = 1.77 m, h = 1.50 m` (vượt ngoài khoảng xe con `3.0–6.0 m`), `median_residual_px = 8.5 px` | Chỉnh lại chiều dài cuboid `track 5` đoạn frame `0–19` khớp thân xe thực tế trong khoảng `3.0–6.0 m` và chạy lại bộ kiểm tra. |
| `sequence_04` | `track 90`, frame `4–11` (nhãn 3D) | **Rework** | `LBL` / `MDL` | `no_support`: `0` điểm LiDAR (`< 10 pts`) liên tiếp suốt `8` frame (`> no_support_frames = 3`), không có vật thể tương ứng trên ảnh | Xóa box ma `track 90` đoạn frame `4–11` (và rà soát bộ lọc tiền gán nhãn nếu sinh từ mô hình) rồi chạy lại bộ kiểm tra. |
| `sequence_04` | `cam01`, `cam03`, `cam05` (trừ `track 5` và `track 90`) | **Release** | — | `0` cờ calibration/sync trên cả 3 camera; `9/11` track còn lại có `size_cv = 0.0`, `max_yaw_jump_deg = 0.0 deg`, `median_residual_px = 1.5–4.4 px` | Bàn giao phần sạch sau khi sửa `track 5` và xóa `track 90`. |
| `sequence_05` | Toàn bộ (`cam01`, `cam03`, `cam05`) | **Hold** | `chua_kiem` | Chưa có gói hold-out `sequence_05` và chưa có `ket-qua/flags_holdout.csv`; quỹ lượt mở ảnh còn `20 / 30` lượt | Cần nhận gói `sequence_05`, chạy bộ kiểm tra đúng 1 lần trên ngưỡng đã khóa tại tag `lock-d27`, xác nhận cờ phát sinh trong quỹ lượt còn lại rồi mới ra quyết định `Release` / `Rework` theo đơn vị nhỏ nhất. |

---

### Ghi chú mã nguyên nhân & kiểm soát chất lượng
- Mã nguyên nhân: `LBL` (người gán nhãn; box ma chấp nhận cả `MDL`), `MDL` (mô hình tiền gán nhãn / box ma), `SNS` (cảm biến/calibration; đồng bộ chấp nhận cả `PRC`), `PRC` (quy trình/xử lý dữ liệu; đồng bộ chấp nhận cả `SNS`).
- Toàn bộ kết luận trên đã được đối chiếu nhất quán với `ket-qua/qc6.csv`, `ket-qua/flags_01..04.csv`, `ket-qua/audit_log.csv` (`10/30` lượt, precision `7/7` trên các cờ báo) và `ket-qua/check_report.md`.
