# Báo cáo cá nhân — Bùi Lê Đình Văn - 2A202603124

## 1. Thông tin thành viên

- Họ tên: Bùi Lê Đình Văn
- MSSV: 2A202603124
- Email: builedinhvan@gmail.com
- Bí danh & vai trò trong nhóm: P3 — Trưởng nhật ký kiêm Điều phối (`audit_log.csv`, giữ quỹ 30 lượt, `check_report.md`, giữ giờ, 5 slide; CVAT `sequence_03`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: P3 không sửa ngưỡng; P1 phụ trách chốt ngưỡng từ phân bố track_health. P3 dùng ngưỡng đã khóa để xác nhận cờ và ghi bằng chứng.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_03 / frame 12 / track 4 và 6 / cam01`, đúng; hai track đổi vị trí cho nhau tại điểm nhảy, phù hợp lỗi nhầm ID và cờ `LBL`.
- Một lần đổi ý khi thấy số liệu mới: Ban đầu có thể xem jump 84 m/s là lỗi đo; khi mở frame trước/sau cùng cam01 và thấy track 4/6 đổi vị trí, kết luận là nhầm ID chứ không phải xe thực chạy quá tốc độ.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: xe đỗ/xe chạy cùng lệch ở calibration; ở đồng bộ, xe đỗ khớp còn xe chạy lệch tăng theo chuyển động.

## 3. Bằng chứng

- Các dòng P3 đã ghi trong `ket-qua/audit_log.csv` gồm 4 lượt `sequence_03`; bảng precision và dấu hiệu calibration/dồng bộ nằm trong `ket-qua/check_report.md`.
- P3 không sửa `thresholds.yaml`, `flags_01..04.csv`, `qc6.csv` hoặc `decision.md`; chỉ quản lý nhật ký, báo cáo và slide thuộc vai trò Điều phối.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Đồng bộ thời gian là nhiều khả năng nhất; mã `SNS` hoặc `PRC`.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để sequence 05 là hold-out độc lập, không điều chỉnh ngưỡng theo kết quả nhìn thấy và tránh overfit.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Nhầm ID/đổi track (`LBL`) hoặc box ma/cuboid sai do mô hình tiền gán nhãn (`MDL`); mở hai frame liên tiếp cùng camera để xem hai xe có đổi vị trí hay box có điểm LiDAR hỗ trợ.
