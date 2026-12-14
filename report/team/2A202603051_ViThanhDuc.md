# Báo cáo cá nhân — ViThanhDuc-2A202603051

## 1. Thông tin thành viên

- Họ tên: Vi Thanh Đức
- MSSV: 2A202603051
- Email: 26ai.ducvt2@vinuni.edu.vn
- Bí danh & vai trò trong nhóm: P1, Trưởng guideline (chốt ngưỡng `thresholds.yaml`, ghi lý do từ phân bố)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: đọc `track_health_01..04.csv` (41 track) và chốt 6 ngưỡng.
  - `moving_speed_ms: 3.0`: 25 track đỗ ≤ 0,75 m/s, 16 track chạy ≥ 6,77 m/s; 3,0 nằm giữa khoảng trống.
  - `size_cv: 0.05`: 40/41 track ≤ 0,021, chỉ seq01 track 3 có 0,111.
  - `yaw_jump_deg: 120`: 40/41 track có max yaw jump bằng 0°, chỉ seq03 track 2 có 180°.
  - `v_max_car_ms: 25`: tốc độ thật lớn nhất 13,36 m/s.
  - `moving_px: 6.0`, `calib_min_frames: 3`, `no_support_frames: 3`; `calib_deg: 0.5` giữ nguyên.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): seq01 / cam03 / frame 2 và frame 10 (cờ `calib_step` cam03 frame 8–19, script đo 1,10°). Đúng. Mình đo vị trí khung dây cuboid chiếu so với khối trong ảnh (tọa độ ảnh gốc 1920×1020) trên xe track 9 (cam03 và cam05): ở cam03 khung dây dời khoảng 18 px sang trái giữa frame 2 và frame 10 (mép trái −17 px, mép phải −19 px), còn cam05 cùng khoảng frame dời 0–5 px, nên lệch riêng ở cam03 (calibration, mã `SNS`). Hạn chế: chưa phân biệt được vật đo là xe đỗ hay xe chạy, và mỗi camera chỉ có một vật cô lập nên số px chỉ gần đúng.
- Một lần đổi ý khi thấy số liệu mới: ban đầu định giữ mặc định `moving_speed_ms: 1.0` và `v_max_car_ms: 50`. Sau khi thấy tốc độ tách thành hai cụm (≤ 0,75 và ≥ 6,77 m/s) và tốc độ lớn nhất chỉ 13,36 m/s, đổi thành 3,0 và 25.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: so xe đỗ với xe chạy trên cùng camera. Seq01 cam03 lệch khoảng 1,06° (mức tương đương ~18 px) đều từ frame 8, không phụ thuộc vận tốc, nên là calibration. Seq03 cam05 xe chạy lệch hơn xe đỗ trung vị 6,1 px (lớn nhất 13,8 px), nên là đồng bộ. Với calib_step cam03 seq01, số đo script đã được đối chiếu bằng ảnh trong CVAT (xem dòng cờ đã xem ở trên); với đồng bộ seq03 cam05, nhóm mới có số đo script và ảnh ước lượng, chưa có ảnh CVAT.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`: `thresholds.yaml` (6 ngưỡng, mỗi ngưỡng một `# lý do:`, commit `4485e82`), `track_health_01..04.csv` (41 track). Cờ đã xem trên CVAT: calib_step seq01 cam03, track 9, frame 2 và 10 (số lượt do P3 ghi trong `audit_log.csv`).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi ở đồng bộ thời gian giữa ảnh và LiDAR, không phải calibration. Calibration sai sẽ làm xe đỗ lệch như xe chạy. Xe đỗ không di chuyển nên vẫn khớp, còn xe chạy đi thêm một đoạn trong khoảng lệch thời gian nên bị trượt. Mã nguyên nhân gốc: `SNS` (hoặc `PRC` nếu do quy trình xử lý timestamp).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Sequence 05 là tập kiểm tra độc lập. Nếu chỉnh ngưỡng sau khi đã thấy kết quả trên sequence 05 thì ngưỡng bị vừa khít với dữ liệu đó, precision và recall bị thổi phồng và không còn đo được khả năng tổng quát. Tag `lock-d27` là bằng chứng ngưỡng đã cố định trước khi chạy.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân: (a) nhầm ID, track nhảy từ xe này sang xe khác nên khoảng cách giữa hai frame quá lớn; (b) box ma hoặc cuboid bị đặt sai vị trí ở một frame nên tâm hộp nhảy xa. Một lượt mở ảnh: mở frame ngay trước và ngay sau frame bị cờ trên một camera nhìn thấy xe đó, rồi xem cuboid của track có đổi sang một xe khác (nhầm ID) hay vẫn ở xe cũ nhưng lệch khỏi thân xe (box sai vị trí); ghi một dòng vào `audit_log.csv` với `reason` và `finding`.
