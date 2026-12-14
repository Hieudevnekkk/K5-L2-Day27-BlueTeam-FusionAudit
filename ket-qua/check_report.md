# Bảng đúng/sai của bộ kiểm tra · Day 27

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | 01 | 1 | 0 | | | chưa xem | cam03 frame 8–19 |
| moving_only | 03 | 1 | 1 | 1 | 0 | 1/1 | cam05 frame 0–9; xem frame 9: track 8 lệch, xe đỗ khớp (box chiếu bằng camera ước lượng, không phải CVAT) |
| size_plausible | 04 | 1 | 0 | | | chưa xem | track 5 |
| size_drift | 01 | 1 | 0 | | | chưa xem | track 3 frame 10–19 |
| yaw_flip | 03 | 1 | 1 | 1 | 0 | 1/1 | track 2 frame 6–9, xem trong khung 3D |
| implied_speed | 03 | 2 | 2 | 2 | 0 | 2/2 | track 4 và 6 tráo ID, xem trong khung 3D |
| no_support | 04 | 1 | 0 | | | chưa xem | track 90 frame 4–11 |

Sequence sạch (nếu có) và ngưỡng đã chỉnh vì nó: sequence_02 không có cờ với ngưỡng nhóm. Chưa kiểm bằng mắt nên chưa kết luận được ngưỡng có quá lỏng không, và chưa chỉnh ngưỡng nào vì sequence này.

Phân biệt đồng bộ và calibration (số đo, sequence_03, frame 0–19): trên cam05, xe đỗ track 1–6 lệch trung vị 2,1 px, xe chạy track 7–10 lệch trung vị 9,6 px. cam01 (2,2 / 1,7 px) và cam03 (2,1 / 2,2 px) không chênh. Chỉ xe chạy lệch nên nghi đồng bộ, không phải calibration.
