# Bảng đúng/sai của bộ kiểm tra · Day 27

Phạm vi báo cáo này: chỉ `sequence_03` theo phần việc P3.

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| moving_only | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | `cam05`, frame 3: xe đỗ ~3.1 px; xe chạy ~14.7 px; dấu hiệu đồng bộ thời gian (`SNS`/`PRC`). |
| yaw_flip | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | `cam03`, track 2, frame 7: cuboid lật 180° (`LBL`). |
| implied_speed | sequence_03 | 2 | 2 | 2 | 0 | 2/2 | `cam01`, track 4/6, frame 11-12: đổi ID, ~84 m/s (`LBL`). |

Đã xem 4 lượt thuộc sequence_03; quỹ sử dụng cho các sequence khác không nằm trong phạm vi phần việc P3 này.
