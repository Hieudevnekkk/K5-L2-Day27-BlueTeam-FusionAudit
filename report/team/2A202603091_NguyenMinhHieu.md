# Báo cáo cá nhân — Nguyễn Minh Hiếu · Day 27

## 1. Thông tin thành viên

- Họ tên: Nguyễn Minh Hiếu
- MSSV: 2A202603091
- Email: 26ai.hieunm11@vinuni.edu.vn
- Bí danh và vai trò: P4 · Trưởng QC, nhóm BlueTeam

## 2. Phần việc phụ trách và đóng góp cụ thể

Tôi rà soát 8 cờ của sequence 01–04. Bốn cờ do P3 xác nhận ở sequence 03 dẫn tới 3 hạng mục Rework vì hai cờ tốc độ cùng xuất phát từ một lần tráo ID. Ở sequence 04, tôi xác nhận lỗi kích thước và box thừa, đồng thời phát hiện một lỗi trùng nhãn mà bộ kiểm tra tự động bỏ sót.

- **Ngưỡng kiểm lại sau sửa.** Tôi đề xuất giữ ngưỡng `moving_px` 6 px mà P1 đã chọn. Trên sequence 03, chênh lệch tuyệt đối giữa hai trung vị của xe chạy và xe đỗ chỉ là 0,5 px ở cam01 và 0,1 px ở cam03, nhưng đạt 7,5 px ở cam05. Sau khi sửa đồng bộ, tôi yêu cầu đo lại trên cùng nhóm xe và kiểm tra hình chiếu khi chênh lệch xuống dưới 6 px.
- **Cờ tôi kiểm tra trên CVAT.** Tại job 36, sequence 04, tôi xác nhận cờ `size_plausible` của track 5 là đúng. Cuboid sai kích thước. Dữ liệu nhãn cho thấy chiều dài giữ ở 9,50 m trong cả 20 frame, vượt cận trên 6,00 m của lớp xe con. Tôi chuyển track 5 từ Hold sang Rework (`LBL`) ở frame 0–19.
- **Box thừa từ frame 4.** Trong job 36, tôi thấy box thứ 11 xuất hiện thừa từ frame 4. Đối chiếu thuộc tính `track_id` cho thấy đây là track 90. Dữ liệu CVAT ghi nhận box trong 8 frame (4–11), trùng với khoảng mà luật `no_support` báo dưới 10 điểm LiDAR. Tôi xác nhận cờ đúng và chọn Rework (`LBL`).
- **Đối chiếu với nhật ký P3.** Ở sequence 03, track 4 và 6 dịch chuyển 8,4 m trong 0,1 s, khớp với hai cờ 84 m/s. P3 xác nhận tráo ID ở bước 11→12. Tôi ghi phạm vi sửa từ frame 12 đến 19.
- **Một lần thay đổi quyết định.** Ban đầu tôi để cam05 ở trạng thái Hold. Sau khi đối chiếu cờ `moving_only` với ghi nhận của P3 về track 8 tại frame 9, tôi chuyển đoạn 0–9 sang Rework. P3 còn ghi nhận dấu hiệu lệch sau frame 9 nên tôi giữ đoạn 10–19 ở Hold để xác định điểm kết thúc.
- **Dấu hiệu phân biệt calibration và đồng bộ.** Tôi so xe đỗ với xe chạy trên cùng camera. Trong 20 frame của sequence 03, xe đỗ trên cam05 lệch trung vị 2,1 px, gần với hai camera còn lại. Riêng xe chạy lệch tới 9,6 px. Dấu hiệu này phù hợp với lệch đồng bộ thời gian (`SNS`). Nếu cả hai nhóm cùng lệch từ một frame, tôi sẽ kiểm tra calibration.

## 3. Bằng chứng

- Trong [qc6.csv](../../ket-qua/qc6.csv), tôi lập 15 dòng cho 5 sequence × 3 camera. Dòng cam05 của sequence 03 ghi 1 cờ đồng bộ đúng. Tôi ghi riêng các lỗi nhãn 3D theo track để tránh đếm lặp trên cả 3 camera.
- Trong [decision.md](../../ket-qua/decision.md), tôi ghi thêm quan sát trên sequence 04 về một xe có hai cuboid mang ID 8 và 10. Khoảng cách giữa hai tâm 3D giảm từ 1,74 m ở frame 0 xuống 0,07 m ở frame 8 rồi tăng lên 2,36 m ở frame 19. Sau khi kiểm tra trên CVAT, tôi xác nhận cả hai cuboid cùng bao quanh một xe suốt 20/20 frame. Tôi chuyển cặp này từ Hold sang Rework (`LBL`). Sau khi sửa, xe phải có đúng một cuboid mỗi frame và giữ cùng một ID từ frame 0 đến 19.
- **Cách kiểm chứng số liệu.** Kết quả được kiểm bằng cách đối chiếu từng cờ trong [flags_03.csv](../../ket-qua/flags_03.csv) với [nhật ký của P3](../../ket-qua/audit_log.csv), tính lại tốc độ từ quãng đường và so sánh các trung vị trong [báo cáo kiểm tra](../../ket-qua/check_report.md). Các quan sát trực tiếp trên CVAT ở sequence 03 do P3 thực hiện.

### Rà soát sequence 05 · Job 37

Tôi đã đối chiếu tọa độ cuboid trong job 37 với dữ liệu LiDAR của sequence 05. Kết quả khớp với [ghi nhận của P3](../../ket-qua/audit_log.csv) về việc track 3 và 8 đổi ID ở bước 14→15. Tôi xác nhận hai [cờ `implied_speed`](../../ket-qua/flags_holdout.csv) cùng xuất phát từ một lỗi tráo ID.

Trong 0,1 giây, nếu bám theo ID gốc, tâm hai cuboid nhảy lần lượt 9,46 m và 9,09 m. Khi ghép theo vị trí và kích thước của từng xe qua bước 14→15, xe gần đứng yên chỉ dịch chuyển 0,04 m, xe đang chạy dịch chuyển 0,65 m. Mỗi cuboid ở frame 14–19 chứa 353–395 điểm LiDAR sau lọc mặt đường. Tọa độ tại frame 17 và 18 cũng cho thấy hai ID vẫn bị tráo.

Tôi chuyển track 3 và 8 từ Hold sang **Rework (`LBL`) ở frame 15–19**. Sau khi sửa, mỗi xe phải giữ đúng ID từ frame 14 đến 19. Riêng cam01 vẫn ở trạng thái Hold vì cần kiểm tra độ lệch hình chiếu qua frame 12.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Tôi nghi camera và LiDAR lệch thời điểm ghi nhận. Trong khoảng lệch đó, xe chạy đã dịch chuyển còn xe đỗ vẫn ở vị trí cũ. Tôi chọn `SNS` nếu lỗi ở đồng hồ cảm biến hoặc `PRC` nếu quy trình ghép nhầm frame.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Khóa ngưỡng giúp đánh giá bộ kiểm tra trên dữ liệu mới. Nếu dùng kết quả sequence 05 để chỉnh ngưỡng, nhóm sẽ đánh giá trên chính dữ liệu đã dùng để điều chỉnh. Tag `lock-d27` cho phép đối chiếu bộ ngưỡng đã chốt.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Hai khả năng là tráo ID hoặc đặt sai tâm cuboid trong một frame. Tôi lấy vị trí trước bước nhảy từ bảng track, rồi mở một ảnh ngay sau bước nhảy ở camera thấy rõ cả hai xe. Nếu box ôm xe khác và hai ID đổi vị trí cho nhau, tôi nghi tráo ID. Nếu box lệch khỏi thân xe và đám điểm LiDAR trong khi xe còn lại vẫn giữ đúng ID, tôi nghi đặt sai tâm.
