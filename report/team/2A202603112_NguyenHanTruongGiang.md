# Báo cáo cá nhân — Nguyễn Hán Trường Giang - 2A202603112

## 1. Thông tin thành viên

- **Họ tên** Nguyễn Hán Trường Giang · **MSSV** 2A202603112
- **Email** giangnht2903@gmail.com
- **Nhóm** T054 · **Lớp** L2A · **Nhánh** A
- **Vai trò** P1 — Trưởng guideline, phụ trách chọn ngưỡng và kiểm định `sequence_01`.

## 2. Phần việc phụ trách và đóng góp cụ thể

### Cơ sở chọn ngưỡng

Tôi đề xuất giữ các ngưỡng của nhóm sau khi đối chiếu 41 track trong bốn sequence thực hành. Với tiêu cự 1.000 px, giới hạn cố định `calib_deg = 0.5` tương đương khoảng 8,73 px ở tâm ảnh. Tôi dùng `moving_speed_ms = 1.5` để chia hai nhóm tốc độ. Có 25 track ở mức 0–0,75 m/s và 16 track ở mức 6,77–13,36 m/s.

| Ngưỡng | Căn cứ từ dữ liệu |
|---|---|
| `calib_min_frames = 3` | Yêu cầu ít nhất ba frame liên tiếp để lọc dao động ngắn. Trên `cam03` của sequence 01, độ lệch vượt giới hạn suốt 12 frame, từ 8 đến 19. |
| `moving_px = 6` | Ở sequence 02, chênh lệch trung vị giữa xe chạy và xe đỗ cao nhất là 4,48 px. Trên `cam05` của sequence 03, chênh lệch này có trung vị 9,7 px trong các frame 0–9. |
| `size_cv = 0.05` | 38/41 track có hệ số biến thiên bằng 0. Hai track đạt khoảng 0,021 và riêng track 3 của sequence 01 đạt 0,1111. |
| `yaw_jump_deg = 120` | 40/41 track có mức nhảy góc lớn nhất bằng 0°. Track 2 của sequence 03 nhảy 180°. |
| `v_max_car_ms = 40` | Track 4 và 6 của sequence 03 đạt khoảng 84 m/s giữa frame 11 và 12. Ngưỡng 40 m/s giúp phát hiện bước nhảy mà tốc độ trung vị cả track có thể che mất. |
| `no_support_frames = 3` | Với `min_points = 10`, track 90 của sequence 04 thiếu điểm LiDAR trong cả tám frame 4–11. Yêu cầu ba frame liên tiếp giúp tránh gắn cờ khi chỉ mất điểm trong một hoặc hai frame. |

### Phân biệt lỗi hiệu chuẩn với lỗi đồng bộ

Tôi chọn track 2 làm xe đỗ (0,57 m/s) và track 7 làm xe chạy (13,05 m/s). Bảng dưới ghi khoảng cách giữa tâm khung chiếu của cuboid và tâm phát hiện 2D mô phỏng gần nhất. Hai cột cuối là trung vị của từng nhóm xe trong cùng frame.

| Camera | Frame | Track 2 | Track 7 | Nhóm xe đỗ | Nhóm xe chạy |
|---|---:|---:|---:|---:|---:|
| cam01 | 0 | 0,87 px | 0,78 px | 1,27 px | 1,13 px |
| cam03 | 7 | 0,79 px | 3,03 px | 1,46 px | 3,49 px |
| cam03 | 8 | 15,79 px | 23,64 px | 19,09 px | 22,17 px |
| cam01 | 8 | 1,91 px | 1,40 px | 2,84 px | 2,67 px |

**Điểm làm thay đổi nhận định.** Nếu chỉ nhìn mức lệch 23,64 px của xe chạy, tôi có thể nghi ảnh và LiDAR lệch thời gian. Dữ liệu xe đỗ khiến tôi chuyển sang giả thuyết lỗi hiệu chuẩn. Ngay tại frame 8, độ lệch của track 2 cũng tăng gần 15 px. Trên cùng camera, chênh lệch giữa hai nhóm chỉ là 3,08 px, dưới ngưỡng 6 px. Hai xe vẫn lệch dưới 2 px trên `cam01` ở cùng thời điểm.

**Kết luận cho cờ `calib_step`.** Số liệu ủng hộ lỗi hiệu chuẩn `SNS` trên `cam03` từ frame 8 đến 19. Ma trận ngoại tham số trong `calib_log.json` đổi góc 0,90° giữa frame 7 và 8. Bộ kiểm tra ước lượng 1,10° từ độ lệch hình chiếu trung vị và tiêu cự. Hai phép đo đều vượt 0,5°. Dấu hiệu tôi tin nhất là xe đỗ và xe chạy cùng lệch đột ngột trên một camera.

### Kiểm tra kích thước track 3

Tại frame 15 của `sequence_01`, tâm khung chiếu track 3 trên `cam05` chỉ lệch 3,06 px. Nếu chỉ kiểm tra tâm, tôi sẽ bỏ sót việc cuboid dài thêm **1,088 m**. Chiều dài tăng từ 4,352 m ở frame 0–9 lên 5,440 m ở frame 10–19, trong khi chiều rộng và chiều cao giữ nguyên.

Để kiểm tra độc lập, tôi đo khoảng từ phân vị 1% đến 99% của tọa độ điểm LiDAR dọc theo trục dài của hộp, sau khi lọc điểm sát mặt đường. Khoảng này vẫn là 4,352 m ở cả frame 0 và 15. Như vậy, chiều dài nhãn tăng 25% trong khi cụm điểm giữ nguyên độ dài. Mức tăng vượt ngưỡng 10% mà luật `size_drift` tính bằng hai lần `size_cv` so với trung vị ba frame đầu. Số liệu ủng hộ lỗi nhãn `LBL` ở **track 3, frame 10–19**. Phạm vi cần rà soát là track này trên đoạn bị ảnh hưởng.

## 3. Bằng chứng

- [Ngưỡng nhóm](../../ket-qua/thresholds.yaml) và các bảng sức khỏe track [01](../../ket-qua/track_health_01.csv), [02](../../ket-qua/track_health_02.csv), [03](../../ket-qua/track_health_03.csv), [04](../../ket-qua/track_health_04.csv) là căn cứ cho sáu lựa chọn ở mục 2.
- [Hai cờ của sequence 01](../../ket-qua/flags_01.csv) nằm ở dòng 2 và 3. Chạy lại [bộ kiểm tra](../../scripts/fusion_checks_l2.py) với ngưỡng nhóm cho kết quả trùng cả hai dòng và toàn bộ 41 dòng sức khỏe track.
- **Trạng thái xác nhận CVAT.** [Nhật ký nhóm](../../ket-qua/audit_log.csv) chưa có kết quả cho frame 7 và 8 trên `cam03` (track 2, đối chiếu track 7) và frame 15 trên `cam05` (track 3). Hai cờ trên mới được kiểm chứng bằng số liệu. Chưa tính các lượt này vào số cờ đã xem hoặc precision.
- **Cách kiểm lại kết quả có AI hỗ trợ.** AI hỗ trợ phân tích mã nguồn và số liệu. Phép đối chiếu dùng ma trận ngoại tham số để kiểm tra mốc lệch camera và phân bố điểm LiDAR để kiểm tra kích thước nhãn. Nhóm cần so sánh hai kết luận này với quan sát trực tiếp trên CVAT trước khi chốt `checked` và `correct`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**

   Tôi nghi camera và LiDAR lệch thời điểm ghi nhận. Trong khoảng trễ đó, xe chạy đã đi thêm một đoạn còn xe đỗ gần như giữ nguyên vị trí. Tôi chọn `SNS` nếu đồng hồ cảm biến lệch, hoặc `PRC` nếu bước xử lý ghép nhầm thời điểm. Để kiểm tra, tôi so sánh độ lệch theo tốc độ trên cùng camera qua nhiều frame.

2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**

   Sequence 05 dùng để đánh giá các ngưỡng đã chọn từ sequence 01–04 trên dữ liệu mới. Điều chỉnh ngưỡng sau khi xem kết quả sẽ làm mất tính độc lập của phép đánh giá. Tag `lock-d27` lưu đúng phiên bản để đối chiếu khi nhóm chạy sequence 05 một lần.

3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**

   Với chu kỳ 0,1 giây, tốc độ này tương ứng bước nhảy 8 m. Hai khả năng là ID chuyển sang xe khác hoặc tâm cuboid bị đặt sai. Tôi dùng quỹ một lượt để mở frame ngay sau bước nhảy trên camera nhìn rõ cả hai vị trí. Tôi đối chiếu vị trí dự đoán từ các tâm trước đó với cụm điểm và xe ở vị trí mới. Nếu hộp ôm một xe khác trong khi xe cũ vẫn ở gần vị trí dự đoán, tôi nghi nhầm ID. Nếu hộp nằm ở vùng trống và xe vẫn ở vị trí dự đoán, tôi nghi đặt sai tâm. Khi tầm nhìn bị che khuất, tôi giữ trạng thái chưa kết luận.
