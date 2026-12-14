# Báo cáo cá nhân — Nguyễn Minh Hiếu · Day 27

## 1. Thông tin thành viên

- Họ tên: Nguyễn Minh Hiếu
- MSSV: 2A202603091
- Email: 26ai.hieunm11@vinuni.edu.vn
- Bí danh và vai trò: P4 · Trưởng QC, nhóm BlueTeam

## 2. Phần việc phụ trách và đóng góp cụ thể

Tôi đối chiếu 8 cờ của sequence 01–04 với nhật ký của P3 để xác định phạm vi cần sửa. Trong 4 cờ đã xác nhận ở sequence 03, hai cờ tốc độ cùng xuất phát từ một lần tráo ID. Vì vậy, tôi ghi 3 hạng mục Rework trong quyết định bàn giao.

- **Ngưỡng kiểm lại sau sửa.** Tôi đề xuất giữ ngưỡng `moving_px` 6 px mà P1 đã chọn. Trên sequence 03, chênh lệch tuyệt đối giữa hai trung vị của xe chạy và xe đỗ chỉ là 0,5 px ở cam01 và 0,1 px ở cam03, nhưng đạt 7,5 px ở cam05. Sau khi sửa đồng bộ, tôi yêu cầu đo lại trên cùng nhóm xe và kiểm tra hình chiếu khi chênh lệch xuống dưới 6 px.
- **Cờ đã đối chiếu qua nhật ký CVAT của P3.** Ở sequence 03, khung 3D, frame 12, track 4 và 6, tôi đánh giá cả hai cờ `implied_speed` đều đúng. P3 quan sát thấy hai cuboid đổi xe. Quãng nhảy 8,4 m trong 0,1 s khớp với tốc độ 84 m/s mà bộ kiểm tra báo. Tôi ghi mã `LBL` và yêu cầu sửa ID từ frame 12 đến 19, dùng frame 11 làm mốc đối chiếu.
- **Một lần thay đổi quyết định.** Ban đầu tôi để cam05 ở trạng thái Hold. Sau khi đối chiếu cờ `moving_only` với ghi nhận của P3 về track 8 tại frame 9, tôi chuyển đoạn 0–9 sang Rework. P3 còn ghi nhận dấu hiệu lệch sau frame 9 nên tôi giữ đoạn 10–19 ở Hold để xác định điểm kết thúc.
- **Dấu hiệu phân biệt calibration và đồng bộ.** Tôi so xe đỗ với xe chạy trên cùng camera. Trong 20 frame của sequence 03, xe đỗ trên cam05 lệch trung vị 2,1 px, gần với hai camera còn lại. Riêng xe chạy lệch tới 9,6 px. Dấu hiệu này phù hợp với lệch đồng bộ thời gian (`SNS`). Nếu cả hai nhóm cùng lệch từ một frame, tôi sẽ kiểm tra calibration.

## 3. Bằng chứng

- Trong [qc6.csv](../../ket-qua/qc6.csv), tôi lập 15 dòng cho 5 sequence × 3 camera. Dòng cam05 của sequence 03 ghi 1 cờ đồng bộ đúng. Tôi ghi riêng các lỗi nhãn 3D theo track để tránh đếm lặp trên cả 3 camera.
- Trong [decision.md](../../ket-qua/decision.md), tôi ghi phạm vi sửa cho cam05, track 2 lật hướng 180° ở frame 6–9 và cặp track 4/6 tráo ID. Với sequence 04 do tôi phụ trách, track 5 dài 9,50 m so với cận trên 6,0 m và track 90 có dưới 10 điểm LiDAR ở frame 4–11. Tôi giữ cả hai ở Hold vì chưa có lượt xác nhận trong nhật ký.
- **Cách dùng AI và kiểm lại.** Tôi dùng Codex để tổng hợp số liệu và soạn báo cáo. Kết quả được kiểm bằng cách đối chiếu từng cờ trong [flags_03.csv](../../ket-qua/flags_03.csv) với [nhật ký của P3](../../ket-qua/audit_log.csv), tính lại tốc độ từ quãng đường và so sánh các trung vị trong [báo cáo kiểm tra](../../ket-qua/check_report.md). Các quan sát trực tiếp trên CVAT ở sequence 03 do P3 thực hiện.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Tôi nghi camera và LiDAR lệch thời điểm ghi nhận. Trong khoảng lệch đó, xe chạy đã dịch chuyển còn xe đỗ vẫn ở vị trí cũ. Tôi chọn `SNS` nếu lỗi ở đồng hồ cảm biến hoặc `PRC` nếu quy trình ghép nhầm frame.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Khóa ngưỡng giúp đánh giá bộ kiểm tra trên dữ liệu mới. Nếu dùng kết quả sequence 05 để chỉnh ngưỡng, nhóm sẽ đánh giá trên chính dữ liệu đã dùng để điều chỉnh. Tag `lock-d27` cho phép đối chiếu bộ ngưỡng đã chốt.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Hai khả năng là tráo ID hoặc đặt sai tâm cuboid trong một frame. Tôi lấy vị trí trước bước nhảy từ bảng track, rồi mở một ảnh ngay sau bước nhảy ở camera thấy rõ cả hai xe. Nếu box ôm xe khác và hai ID đổi vị trí cho nhau, tôi nghi tráo ID. Nếu box lệch khỏi thân xe và đám điểm LiDAR trong khi xe còn lại vẫn giữ đúng ID, tôi nghi đặt sai tâm.
