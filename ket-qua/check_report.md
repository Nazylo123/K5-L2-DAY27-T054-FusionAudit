# Bảng đúng/sai của bộ kiểm tra · Day 27

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | Xe do va xe chay lech cung ban chat tren cam03; ma SNS. |
| moving_only | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | Gap moving-static xac nhan tai cam05. |
| size_plausible | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | Track 5 dai 9.50 m, ngoai 3.0-6.0 m. |
| size_drift | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | Track 3 doi 25% so voi 3 frame dau. |
| implied_speed | sequence_03 | 2 | 2 | 2 | 0 | 2/2 | Track 4 va 6 doi ID, 84 m/s. |
| no_support | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | Track 90 co duoi 10 diem LiDAR. |

Sequence sach (`sequence_02`): 0 co; da kiem frame 1 `cam03`, track 7 khop ~4.5 px. Nguong hien tai khong qua long.

Phan biet dong bo va calibration: `seq01 cam03` frame 8-19, xe do lech ~18.5 px va xe chay lech ~20.4 px; dau hieu calibration (`SNS`). `seq03 cam05` frame 0-9, xe do lech ~2.1 px (khop) va xe chay lech ~12.6 px; dau hieu dong bo thoi gian (`SNS`/`PRC`).

Co bo sung da xem: `sequence_03` track 2 co yaw_flip; cuboid lat 180°, dung (`LBL`).

Nhanh C: khong ap dung; nhanh lam bai la A.
