# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: T054 (Lớp L2A)
- Nhánh thực hiện: A
- Phần báo cáo P3 trong tệp này chỉ tập trung vào `sequence_03`.

## 2. Kết quả sequence_03

Đã xác nhận `moving_only` trên `cam05` (frame 3: xe đỗ ~3.1 px, xe chạy ~14.7 px), `yaw_flip` của track 2 trên `cam03` (frame 7: lật 180°), và hai cờ `implied_speed` của track 4/6 trên `cam01` (frame 11-12: đổi ID, ~84 m/s). Chi tiết lượt xem ở `ket-qua/audit_log.csv`; bảng precision ở `ket-qua/check_report.md`.

## 3. Phạm vi

Các sequence khác, hold-out, QC và quyết định bàn giao không thuộc phần P3 được thực hiện ở đây.
