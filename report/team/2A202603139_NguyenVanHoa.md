# Báo cáo cá nhân — Nguyễn Văn Hoà - 2A202603139

## 1. Thông tin thành viên

- Họ tên: Nguyễn Văn Hoà
- MSSV: 2A202603139
- Email: hoanv0300@gmail.com
- Bí danh & vai trò trong nhóm: P4 — Trưởng QC (`qc6.csv`, `decision.md`, kiểm mỗi nhận định có một con số; CVAT `sequence_04`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Phối hợp rà soát 6 ngưỡng từ `track_health_01..04.csv`, đặc biệt là `no_support_frames = 3` (40/41 track thật có 336–735 điểm LiDAR/frame, còn track ma `sequence_04 / track 90` có 0 điểm suốt 8 frame liên tiếp; chọn 3 frame để tránh che khuất tạm thời) và kiểm tra dải kích thước `car_size_range: l [3.0, 6.0]` để bắt `sequence_04 / track 5` (`l = 9.50 m`).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_04 / frame 4 / track 90 / cam01` — cờ `no_support` **ĐÚNG** (`LBL`/`MDL`), vì suốt 8 frame (`f4–11`) cuboid `track 90` có dưới 10 điểm LiDAR (0 điểm) và không có xe thật tương ứng; tương tự `sequence_04 / frame 0 / track 5 / cam01` — cờ `size_plausible` **ĐÚNG** (`LBL`), vì chiều dài `l = 9.50 m` vượt ngoài dải `3.0–6.0 m` của xe con.
- Một lần đổi ý khi thấy số liệu mới: Ban đầu khi thấy `sequence_01` có nhiều cờ ở cả `cam03` và `track 3`, mình dự định `Hold` cả `sequence_01` để rà lại. Sau khi đối chiếu `track_health_01.csv` và `audit_log.csv` (frame 0 `cam01` xe đỗ `track 2` lệch `0.87 px`, xe chạy `track 7` lệch `0.78 px`; chỉ `cam03` từ frame `8–19` lệch `1.10 deg` và `track 3` frame `10–19` drift `+25%`), mình đổi sang tách quyết định theo đơn vị nhỏ nhất: `Rework` riêng `cam03` frame `8–19` (`SNS`) và `track 3` frame `10–19` (`LBL`), còn `cam01`, `cam05` sạch calib/sync.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: So sánh độ lệch hình chiếu giữa **xe đỗ** và **xe chạy** trên cùng một camera và cùng khoảng frame. Nếu cả xe đỗ và xe chạy cùng lệch một lượng tương đương (như `seq01 / cam03` frame `8–19`: xe đỗ `~18.5 px`, xe chạy `~20.4 px`) thì là lỗi **calibration** (`SNS`). Nếu xe đỗ vẫn khớp còn xe chạy lệch mạnh (như `seq03 / cam05` frame `0–9`: xe đỗ `~2.1 px`, xe chạy `~12.6 px`, hiệu `moving-static = 9.7 px`) thì là lỗi **đồng bộ thời gian** (`SNS`/`PRC`).

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/` (`thresholds.yaml`, `audit_log.csv`, `flags_0N.csv`, `qc6.csv`, `decision.md`, `present.pdf`):
  - `ket-qua/audit_log.csv`: 2 lượt kiểm tra `sequence_04` gắn bí danh `P4` (`frame 0 track 5 cam01` — `size_plausible` và `frame 4 track 90 cam01` — `no_support`).
  - `ket-qua/qc6.csv`: lập đủ 15 dòng (`sequence_01..05 × cam01, cam03, cam05`), chuẩn hóa `sync_signature`, `verdict`, `main_root_cause` và điều kiện mở lại cho mọi dòng `Hold`/`Rework`.
  - `ket-qua/decision.md`: lập bảng quyết định bàn giao theo đơn vị nhỏ nhất gắn kèm số liệu đo cho toàn bộ 5 sequence (ghi trung thực `Hold / chua_kiem` cho `sequence_05`).
  - Đối chiếu số liệu Slide 1–5 trong `ket-qua/present.pdf` với `ket-qua/qc6.csv` và `ket-qua/check_report.md` để chuẩn bị trình bày Slide 5.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nằm ở **đồng bộ thời gian (time synchronization / timestamp offset)** giữa camera và LiDAR, vì vật đứng yên không đổi vị trí trong khoảng trễ $\Delta t$ nên hình chiếu vẫn khớp, còn xe đang di chuyển đi thêm quãng đường $v \cdot \Delta t$ tạo ra độ lệch tỉ lệ với tốc độ (~10 px). Mã nguyên nhân gốc là **`SNS`** hoặc **`PRC`**.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Phải khóa ngưỡng (gắn tag `lock-d27`) trước khi chạy `sequence_05` để tránh rò rỉ dữ liệu và chỉnh ngưỡng ăn gian theo tập kiểm tra (overfitting / data leakage). Nhờ đó kết quả trên `sequence_05` phản ánh đúng khả năng tổng quát hóa của bộ ngưỡng đã chọn trên dữ liệu mới chưa từng thấy.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể là: (1) **Đổi ID (ID swap)** giữa hai xe khác nhau ở hai frame liên tiếp (như `track 4` và `track 6` trong `sequence_03` nhảy `84 m/s`), hoặc (2) **Nhảy tâm cuboid / gán nhầm vị trí đột ngột** trên cùng một xe (hoặc lỗi nhảy bước thời gian `dt`). Cách phân biệt bằng **1 lượt mở ảnh**: mở ảnh camera tại **frame xảy ra bước nhảy** (hoặc ngay sau bước nhảy) hiển thị kèm `track_id` của các xe lân cận — nếu thấy hai xe đang đứng cạnh nhau đổi nhãn ID cho nhau thì là **ID swap**, còn nếu chỉ có một xe nhưng hộp nhảy vọt sang vị trí sai lệch so với thân xe/LiDAR thì là **nhảy tâm cuboid**.
