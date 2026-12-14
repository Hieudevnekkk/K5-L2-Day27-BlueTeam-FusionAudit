# Báo cáo cá nhân — PhamTienDung-2A202603061

## 1. Thông tin thành viên

- Họ tên: Phạm Tiến Dũng
- MSSV: 2A202603061
- Email: 26ai.dungpt3@vinuni.edu.vn
- Bí danh & vai trò trong nhóm: P3, Trưởng nhật ký (`audit_log.csv`, giữ quỹ 30 lượt), phụ trách seq03

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Không đề xuất riêng, P1 chốt; tôi đối chiếu `yaw_jump_deg: 120` với track 2 nhảy 180°.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): sequence_03 / frame 12 / track 4 và 6 / khung 3D. Cờ `implied_speed` (84 m/s, frame 11–12) đúng: box track 4 nhảy khoảng 8,4 m sang xe của track 6 và ngược lại, kích thước box cũng tráo theo. Đây là tráo ID (`LBL`), kéo dài frame 12–19.
- Một lần đổi ý khi thấy số liệu mới: Cờ `moving_only` chỉ báo cam05 lệch ở frame 0–9. Khi đo độ lệch thời gian bằng calibration, xe chạy vẫn lệch khoảng +2 frame (0,2 s) sau frame 9, nên không còn giới hạn lỗi ở frame 0–9. Tín hiệu ở frame 16–19 yếu hơn.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: So xe đỗ với xe chạy trên cùng camera. Ở cam05, xe đỗ lệch trung vị 2,1 px còn xe chạy lệch 9,6 px. Lệch calibration thì cả hai nhóm phải lệch như nhau.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/` (`thresholds.yaml`, `audit_log.csv`, `flags_0N.csv`, `qc6.csv`, `decision.md`, `present.pdf`): `audit_log.csv`, ba dòng sequence_03 (frame 6 track 2 `yaw_flip`; frame 12 track 4 `implied_speed`, có xem cả track 6; frame 9 track 8 ảnh cam05 `moving_only`).
- Cách dùng AI: Claude chạy script và phân tích số liệu (`labels.json`, `calib_log.json`, `detections_2d.json`) của seq03, và soạn nháp báo cáo này. Kiểm lại bằng cách tự xem khung 3D trên CVAT cho lỗi lật hướng và tráo ID.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lệch đồng bộ thời gian giữa camera và LiDAR, không phải calibration, vì calibration sai thì xe đỗ cũng lệch. Mã `SNS` hoặc `PRC`.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để sequence 05 là phép thử độc lập. Nếu chỉnh ngưỡng sau khi thấy kết quả thì ngưỡng được khớp theo chính dữ liệu kiểm tra, và kết quả không còn cho biết bộ kiểm tra hoạt động ra sao trên dữ liệu chưa thấy.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: (a) Tráo ID: track chuyển sang xe khác. (b) Một cuboid bị đặt sai vị trí ở một frame. Mở frame ngay sau bước nhảy: nếu box nằm khít trên một xe khác (xe đó trước đấy mang ID khác) thì là tráo ID; nếu box nằm ở chỗ không có xe hoặc lệch khỏi đám điểm của xe thì là đặt sai vị trí.
