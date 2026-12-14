# Quyết định bàn giao · Day 27

Trong 8 cờ trên sequence 01–04, P3 đã xác nhận 4 cờ ở sequence 03 và P4 xác nhận 2 cờ ở sequence 04 trên CVAT (job 36). Hai cờ ở sequence 01 còn chờ kiểm. Phát hiện về track 8 và 10 nằm ngoài bộ cờ tự động. Phiếu QC đếm cờ theo camera, còn bảng dưới ghi riêng lỗi 3D theo track.

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| sequence_01 | cam03, frame 8–19 | Hold | `calib_step` báo 1,10°, vượt ngưỡng 0,5°. Chưa đối chiếu ảnh. | So độ lệch trung vị của xe đỗ và xe chạy trên cam03 trước và sau frame 8. Ghi kết quả vào nhật ký và chốt mã nguyên nhân nếu xác nhận. |
| sequence_01 | track 3, frame 10–19 | Hold | `size_drift` báo kích thước thay đổi 25% so với các frame đầu. | Đối chiếu kích thước cuboid với điểm LiDAR trước và sau frame 10. |
| sequence_01 | cam01 và cam05 | Hold | Hai cờ của sequence 01 nằm ở cam03 và track 3. Hai camera này chưa có lượt xác nhận. | Kiểm mẫu trên từng camera và ghi kết quả trước bàn giao. |
| sequence_02 | cam01, cam03 và cam05 | Hold | 0 cờ với ngưỡng nhóm, 0 lượt xác nhận. | Kiểm mẫu từng camera và ghi kết quả vào nhật ký trước khi quyết định Release. |
| sequence_03 | cam05, frame 0–9 | Rework · `SNS` | `moving_only` báo chênh lệch 9,7 px. Trên frame 0–19, trung vị xe đỗ là 2,1 px và xe chạy là 9,6 px. Ở frame 9, P3 dùng phép chiếu camera ước lượng và ghi tâm box của track 8 lệch khoảng 42 px, trong khi xe đỗ lệch ít. | Kiểm lại nguồn timestamp và sửa ghép camera–LiDAR. Đo lại trên cùng nhóm xe, yêu cầu chênh lệch dưới ngưỡng 6 px của nhóm và xác nhận hình chiếu trước khi mở lại. |
| sequence_03 | cam05, frame 10–19 | Hold | Báo cáo P3 ghi tín hiệu trễ khoảng 0,2 s sau frame 9 và yếu hơn về cuối sequence. | Kiểm theo từng đoạn để xác định frame kết thúc lệch trước khi mở rộng phạm vi Rework. |
| sequence_03 | cam01 và cam03 | Hold | Trung vị xe đỗ / xe chạy lần lượt là 2,2 / 1,7 px trên cam01 và 2,1 / 2,2 px trên cam03. | Kiểm mẫu ảnh của từng camera trước khi bàn giao. |
| sequence_03 | track 2, frame 6–9 | Rework · `LBL` | P3 xác nhận trục cuboid lật 180° giữa frame 5 và 6 khi xe gần như đứng yên. Frame 10 trở lại đúng hướng. | Sửa yaw ở frame 6–9 rồi kiểm liên tục qua frame 5–10. |
| sequence_03 | track 4 và 6, frame 12–19 | Rework · `LBL` | Hai cờ `implied_speed` báo 84 m/s ở bước frame 11→12. P3 xác nhận cuboid nhảy khoảng 8,4 m sang xe bên kia và ID bị tráo đến frame 19. | Khôi phục ID đúng trên hai xe. Kiểm tính liên tục qua frame 11→12 và đến hết frame 19. |
| sequence_04 | track 5, frame 0–19 | Rework · `LBL` | P4 xác nhận sai kích thước trên CVAT. Cả 20 frame đều ghi chiều dài 9,50 m, vượt cận trên của lớp xe con 3,50 m. | Chỉnh cuboid theo thân xe và điểm LiDAR, kiểm tra lại kích thước và độ ổn định trên cả track. |
| sequence_04 | track 8 và 10, frame 0–19 | Rework · `LBL` | P4 xác nhận trên CVAT cả hai cuboid cùng bao quanh một xe trong 20/20 frame. Hai tâm cách nhau 0,07 m ở frame 8 và 2,36 m ở frame 19. | Đối chiếu với LiDAR để chọn và chỉnh cuboid phù hợp. Kiểm lại cả 20 frame để bảo đảm xe có đúng một cuboid mỗi frame và một ID xuyên suốt. |
| sequence_04 | track 90, frame 4–11 | Rework · `LBL` | P4 quan sát box thứ 11 thừa từ frame 4. Đây là track 90, chỉ xuất hiện ở frame 4–11 và có dưới 10 điểm LiDAR theo cờ `no_support`. | Loại box thừa trong 8 frame, kiểm lại hai mốc 3→4 và 11→12 để bảo đảm các xe thật vẫn đủ nhãn. |
| sequence_04 | cam01, cam03 và cam05 | Hold | Hai cờ tự động thuộc track 3D. Chưa có bằng chứng riêng cho từng camera. | Kiểm mẫu từng camera và ghi nhận kết quả theo frame. |
| sequence_05 | cam01, cam03 và cam05 | Hold | Chưa có tag `lock-d27` và `flags_holdout.csv` trong repo. | P2 chạy holdout một lần sau khi push tag, rồi P4 cập nhật kết luận theo kết quả và bằng chứng của từng camera. |
