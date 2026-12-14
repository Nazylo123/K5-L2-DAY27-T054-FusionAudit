# Bảng đúng/sai của bộ kiểm tra · Day 27

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | `cam03` f8–19 lệch 1.10°; cả xe đỗ và xe chạy lệch cùng bản chất (`SNS`). |
| moving_only | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | `cam05` f0–9 hiệu moving−static 9.7 px; chỉ xe chạy lệch (`SNS`/`PRC`). |
| size_plausible | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | `track 5` f0–19 dài 9.50 m (`w=1.77, h=1.50`), vượt dải 3.0–6.0 m (`LBL`). |
| size_drift | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | `track 3` f10–19 dài 5.44 m (+25% so với f0–9, `size_cv=0.1111`, `LBL`). |
| yaw_flip | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | `track 2` f6–9 nhảy hướng 180° (`LBL`). |
| implied_speed | sequence_03 | 2 | 2 | 2 | 0 | 2/2 | `track 4` và `track 6` f11–12 tốc độ bước 84 m/s, xác nhận đổi ID (`LBL`). |
| no_support | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | `track 90` f4–11 có 0 điểm LiDAR trên mặt đường trống, box ma (`LBL`/`MDL`). |
| **Tổng cộng** | **seq 01–04** | **8** | **8** | **8** | **0** | **8/8** | Đã xem toàn bộ cờ báo bằng 10/30 lượt mở ảnh (gồm 1 lượt soát `seq02` và 2 lượt đối chiếu trước bước nhảy). |

Sequence sạch (`sequence_02`): 0 cờ trên cả 3 camera. Nhóm đã kiểm tra ngược tại frame biên nhất (`cam03` frame 1, hiệu moving−static lớn nhất 4.5 px; `t7` gần mép phải lệch 8.1 px còn xe đỗ giữa ảnh `t4`/`t6` lệch 0.6–1.1 px; trung vị toàn `cam03` 2.24 px). Trên CVAT chỉ thấy lệch nhẹ dưới ngưỡng lô 0.5° (~9 px), 3D có độ hở nhỏ ở rìa điểm nhưng không có lỗi calib/sync/nhãn → xác nhận `sequence_02` sạch, giữ nguyên ngưỡng (`moving_px: 6.0`, `calib_min_frames: 3`) là hợp lý, không quá lỏng.

Phân biệt đồng bộ và calibration:
- **Calibration (`SNS`) — `sequence_01 / cam03` frame 8–19:** xe đỗ lệch trung vị ~18.5 px (tại f8: `track 2` = 15.8 px) và xe chạy lệch trung vị ~20.4 px (tại f8: `track 7` = 23.6 px) — cả hai nhóm cùng nhảy bước từ frame 8 (trong khi f7 vẫn khớp 0.8–3.0 px).
- **Đồng bộ thời gian (`SNS`/`PRC`) — `sequence_03 / cam05` frame 0–9:** xe đỗ khớp trung vị ~2.1 px (tại f3: `track 1` = 3.1 px), còn xe chạy lệch trung vị ~12.6 px (tại f3: `track 7` = 14.7 px), hiệu moving−static = 9.7 px.

Nhánh C: không áp dụng (nhóm T054 thực hiện Nhánh A).
