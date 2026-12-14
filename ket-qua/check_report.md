# Bảng đúng/sai của bộ kiểm tra · Day 27

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | 01 | 1 | 1 | 1 | 0 | 1/1 | cam03 frame 8–19 |
| moving_only | 03 | 1 | 1 | 1 | 0 | 1/1 | cam05 frame 0–9; xem frame 9: track 8 lệch, xe đỗ khớp (box chiếu bằng camera ước lượng, không phải CVAT) |
| size_plausible | 04 | 1 | 1 | 1 | 0 | 1/1 | track 5 |
| size_drift | 01 | 1 | 1 | 1 | 0 | 1/1 | track 3 frame 10–19 |
| yaw_flip | 03 | 1 | 1 | 1 | 0 | 1/1 | track 2 frame 6–9, xem trong khung 3D |
| implied_speed | 03 | 2 | 2 | 2 | 0 | 2/2 | track 4 và 6 tráo ID, xem trong khung 3D |
| no_support | 04 | 1 | 1 | 1 | 0 | 1/1 | track 90 frame 4–11 |

Sequence sạch (nếu có) và ngưỡng đã chỉnh vì nó: sequence_02 không có cờ với ngưỡng nhóm. Chưa kiểm bằng mắt nên chưa kết luận được ngưỡng có quá lỏng không, và chưa chỉnh ngưỡng nào vì sequence này.

Phân biệt đồng bộ và calibration (số đo, sequence_03, frame 0–19): trên cam05, xe đỗ track 1–6 lệch trung vị 2,1 px, xe chạy track 7–10 lệch trung vị 9,6 px. cam01 (2,2 / 1,7 px) và cam03 (2,1 / 2,2 px) không chênh. Chỉ xe chạy lệch nên nghi đồng bộ, không phải calibration.

## Đối chiếu và giới hạn

Trên cam03 của sequence 01, trung vị độ lệch xe đỗ / xe chạy tăng từ 1,37 / 2,89 px (frame 0–7) lên 18,71 / 20,53 px (8–19). Cả hai cùng tăng khi qua frame 8, phù hợp lỗi calibration. Ở sequence 03, cam05 chủ yếu lệch nhóm xe chạy, phù hợp lỗi đồng bộ.

Trên trục dài của box, lấy phân vị 99 trừ phân vị 1 của tọa độ điểm trong box sau lọc sàn. Sequence 01 track 3 giữ khoảng 4,35 m ở frame 7 và 10 dù box tăng 25%. Sequence 04 frame 9, track 5 có 375 điểm trải 4,77 m trong box 9,50 m. Track 90 không có điểm trong 8 frame liên tiếp.

P3 xác nhận 4/4 cờ sequence 03. Codex kiểm tra 4/4 cờ còn lại trên CVAT 2.85 và bằng số đo, ghi 13 lượt riêng trong nhật ký, gồm 12 ảnh và một lượt 3D. Tính cả 2 ảnh mới của P1 (xem đoạn bổ sung dưới), tổng là 18/30 lượt. Bảng trên gộp hai nguồn: `calib_step` đã được P1 xác nhận; `size_drift` (01), `size_plausible` và `no_support` (04) chưa có xác nhận độc lập của người. Không có cờ sai quan sát được. Mẫu nhỏ và thiếu nhãn chuẩn nên chưa suy ra recall.

Bổ sung P1: P1 tự xem calib_step (cam03 và cam05, frame 2 và 10, track 9), đây là xác nhận của người cho cờ này. Thêm 2 ảnh mới (frame 2), tổng 18/30. sequence_01 dùng 11 lượt, vượt giới hạn 10 lượt/sequence. Hai ảnh frame 10 đã có trong nhật ký nên không tính thêm.
