# Quyết định bàn giao · BlueTeam

Bảng QC đếm cờ camera riêng với lỗi track. P3 xác nhận sequence 03. Codex đối chiếu sequence 01 và 04 trên CVAT với số đo LiDAR. Khuyến nghị từ AI cần người thẩm định trước khi bàn giao. Với 05, frame 12 là mốc script báo, chưa phải kết luận nguyên nhân.

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| sequence_01 | cam03, frame 8–19 | Rework · SNS | 1,10° vượt 0,5°. Xe đỗ / chạy tăng từ 1,37 / 2,89 lên 18,71 / 20,53 px. | Sửa ngoại tham số, đo lại cả hai nhóm dưới giới hạn 0,5°. |
| sequence_01 | track 3, frame 10–19 | Rework · LBL | Box tăng 4,35 lên 5,44 m trong khi điểm vẫn trải 4,35 m. | Chỉnh chiều dài và so khớp hai phía frame 10. |
| sequence_01 | cam01 và cam05 | Hold | Track 2 trên cam01 và track 7 trên cam05 lệch 1,9 và 1,5 px tại frame 8. | Kiểm lại hình chiếu sau sửa track 3. |
| sequence_02 | cam01, cam03 và cam05 | Hold | 0 cờ với ngưỡng nhóm, 0 lượt xác nhận. | Kiểm mẫu từng camera và ghi kết quả vào nhật ký trước khi quyết định Release. |
| sequence_03 | cam05, frame 0–9 | Rework · `SNS` | `moving_only` báo chênh lệch 9,7 px. Trên frame 0–19, trung vị xe đỗ là 2,1 px và xe chạy là 9,6 px. Ở frame 9, P3 dùng phép chiếu camera ước lượng và ghi tâm box của track 8 lệch khoảng 42 px, trong khi xe đỗ lệch ít. | Kiểm lại nguồn timestamp và sửa ghép camera–LiDAR. Đo lại trên cùng nhóm xe, yêu cầu chênh lệch dưới ngưỡng 6 px của nhóm và xác nhận hình chiếu trước khi mở lại. |
| sequence_03 | cam05, frame 10–19 | Hold | Báo cáo P3 ghi tín hiệu trễ khoảng 0,2 s sau frame 9 và yếu hơn về cuối sequence. | Kiểm theo từng đoạn để xác định frame kết thúc lệch trước khi mở rộng phạm vi Rework. |
| sequence_03 | cam01 và cam03 | Hold | Trung vị xe đỗ / xe chạy lần lượt là 2,2 / 1,7 px trên cam01 và 2,1 / 2,2 px trên cam03. | Kiểm mẫu ảnh của từng camera trước khi bàn giao. |
| sequence_03 | track 2, frame 6–9 | Rework · `LBL` | P3 xác nhận trục cuboid lật 180° giữa frame 5 và 6 khi xe gần như đứng yên. Frame 10 trở lại đúng hướng. | Sửa yaw ở frame 6–9 rồi kiểm liên tục qua frame 5–10. |
| sequence_03 | track 4 và 6, frame 12–19 | Rework · `LBL` | Hai cờ `implied_speed` báo 84 m/s ở bước frame 11→12. P3 xác nhận cuboid nhảy khoảng 8,4 m sang xe bên kia và ID bị tráo đến frame 19. | Khôi phục ID đúng trên hai xe. Kiểm tính liên tục qua frame 11→12 và đến hết frame 19. |
| sequence_04 | track 5, frame 0–19 | Rework · LBL | Box 9,50 m so với vùng điểm 4,77 m ở frame 9. | Đo lại chiều dài theo điểm và kiểm lớp xe. |
| sequence_04 | track 90, frame 4–11 | Rework · MDL dự kiến | Box trống ở frame 9, 0 điểm trong 8 frame. | Xác minh che khuất và vùng quét trước khi bỏ box nghi ma. |
| sequence_04 | cả ba camera | Hold | 2 cờ 3D, chỉ kiểm ảnh frame 9. | Kiểm hình chiếu sau sửa ở đầu và cuối đoạn lỗi. |
| sequence_05 | cam01, frame 12–19 | Hold · nghi SNS | 0,75° so với giới hạn 0,5°. | Đối chiếu xe đỗ và chạy qua frame 12, kiểm tra ngoại tham số. |
| sequence_05 | track 3 và 8, bước 14–15 | Hold · nghi LBL | 95 và 91 m/s vượt 25 m/s. | So vị trí hai xe ở frame 14–16 để phân biệt tráo ID với một box đặt sai. |
| sequence_05 | cam03 và cam05 | Hold | 0 cờ camera, chưa có lượt xem. | Kiểm mẫu hai camera và tính liên tục của ID trước khi Release. |
