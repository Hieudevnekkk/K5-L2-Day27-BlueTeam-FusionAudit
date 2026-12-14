# Quyết định bàn giao · Day 27

Nguồn bằng chứng của P4 gồm cờ chạy theo ngưỡng của P1 và xác nhận của P3 tại commit `078e17a`. Có 8 cờ trên sequence 01–04. P3 xác nhận đúng 4 cờ ở sequence 03. Bốn cờ còn lại đang chờ kiểm. Trong `qc6.csv`, số cờ của từng camera chỉ tính các cờ có mã camera. Ba cờ 3D đã xác nhận được ghi theo track ở bảng dưới.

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
| sequence_04 | track 5, frame 0–19 | Hold | `size_plausible` báo cuboid dài 9,50 m, vượt cận trên 6,0 m cho lớp xe con. | Đối chiếu kích thước với đám điểm và lớp đối tượng trước khi gán nguyên nhân. |
| sequence_04 | track 90, frame 4–11 | Hold | `no_support` báo cuboid có dưới 10 điểm LiDAR. | Kiểm ảnh và LiDAR để phân biệt cuboid ma với đối tượng bị che hoặc có ít điểm. |
| sequence_04 | cam01, cam03 và cam05 | Hold | Hai cờ ở sequence này đều thuộc track 3D. Chưa có xác nhận theo camera. | Kiểm mẫu từng camera và đối chiếu riêng các cờ 3D trước khi bàn giao. |
| sequence_05 | cam01, cam03 và cam05 | Hold | Chưa có tag `lock-d27` và `flags_holdout.csv` trong repo. | P2 chạy holdout một lần sau khi push tag, rồi P4 cập nhật kết luận theo kết quả và bằng chứng của từng camera. |
