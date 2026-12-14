# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): T054
- Lớp / Level: L2A
- Nhánh thực hiện: A
- Repo nhóm: `K5-L2A-DAY27-T054-FusionAudit`

## Thành viên

Điền đầy đủ thành viên (4–5 người). Dùng cột `Bí danh` (`P1` … `P4`) khi ghi cột `reviewer` trong `ket-qua/audit_log.csv`.

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| --: | ------ | ---- | ----- | ------- | ------- |
|   1 | Nguyễn Hán Trường Giang | 2A202603112 | giangnht2903@gmail.com | P1 | Trưởng guideline (chốt ngưỡng `thresholds.yaml`, ghi lý do từ phân bố; CVAT `sequence_01`) |
|   2 | Cù Việt Đức | 2A202603042 | cuvietduc2203@gmail.com | P2 | Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, giữ tên tệp, tag `lock-d27`; CVAT `sequence_02` & `sequence_05`) |
|   3 | Bùi Lê Đình Văn | 2A202603124 | builedinhvan@gmail.com | P3 | Trưởng nhật ký kiêm Điều phối (`audit_log.csv`, giữ quỹ 30 lượt, `check_report.md`, giữ giờ, 5 slide; CVAT `sequence_03`) |
|   4 | Nguyễn Văn Hoà | 2A202603139 | hoanv0300@gmail.com | P4 | Trưởng QC (`qc6.csv`, `decision.md`, kiểm mỗi nhận định có một con số; CVAT `sequence_04`) |

*(Nếu nhóm 5 người, thêm dòng `5` với bí danh `P5`, vai trò `Điều phối (giữ giờ, 5 slide)`.)*

Chia sequence 01–04 cho các máy: một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Trưởng nhật ký là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)
- Xe đỗ track: 2 (tốc độ 0.57 m/s).
- Xe chạy track: 7 (tốc độ 13.05 m/s).
- Nhân chứng đang bất đồng (nếu có): Chưa phát hiện bất đồng
  rõ rệt giữa điểm LiDAR, cuboid 3D và ảnh camera tại frame 0.
  Trên cam01, độ lệch hình chiếu của track 2 là 0.87 px
  và track 7 là 0.78 px, đều nằm trong ngưỡng cho phép.

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
