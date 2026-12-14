# BlueTeam · Kiểm định Camera–LiDAR

L2 · Nhánh A · [Thành viên và phân công](../../TEAM.md)

## Kết quả và giới hạn

Trong 41 track thực hành, bộ kiểm tra phát hiện 8 cờ. P3 xác nhận 4/4 cờ của sequence 03 qua 3 lượt. Codex kiểm tra 4/4 cờ của 01 và 04 trên CVAT và bằng số đo qua 13 lượt. Tổng cộng 16/30 lượt, phân bổ 9, 0, 3, 4 và 0 cho các sequence 01–05. Không có cờ sai quan sát được. Kết quả 8/8 chỉ mô tả mẫu đã xem, chưa có mẫu số cho recall.

Codex đã xem ảnh thực hành, bổ sung nhật ký dưới tên Codex-AI, tổng hợp báo cáo và tạo slide. Việc AI xem ảnh vượt phạm vi quy định trong RULES.md. Bốn cờ này cần người kiểm lại. Đối chiếu trên cùng frame đã ghi ở [nhật ký](../../ket-qua/audit_log.csv), so với bảng điểm và [precision từng luật](../../ket-qua/check_report.md).

## Ngưỡng và bằng chứng

[Ngưỡng khóa](../../ket-qua/thresholds.yaml) ở tag lock-d27, commit a66ab34. Ngưỡng 3 m/s nằm giữa 25 track có tốc độ tối đa 0,75 và 16 track từ 6,77 m/s. Có 40/41 track có size_cv không quá 0,021. Ngưỡng 0,05 dẫn đến cờ khi kích thước đổi trên 10% so với ba frame đầu. Khoảng nhảy yaw 180° vượt ngưỡng 120°. Bộ kiểm tra dùng giới hạn 25 m/s từng bước và yêu cầu dưới 10 điểm trong ít nhất 3 frame cho cờ thiếu hỗ trợ.

| Đoạn | Xe đỗ (px) | Xe chạy (px) | Diễn giải |
| --- | ---: | ---: | --- |
| 01 cam03, 0–7 | 1,37 | 2,89 | Mốc trước bước nhảy |
| 01 cam03, 8–19 | 18,71 | 20,53 | Hai nhóm cùng lệch, ưu tiên sửa calibration |
| 03 cam05, 0–19 | 2,08 | 9,59 | Chỉ xe chạy lệch rõ, kiểm đồng bộ |

Ngưỡng calibration cố định 0,5° tương ứng khoảng 9 px. Luật đồng bộ so chênh lệch hai nhóm theo từng frame với 6 px, cần 3 frame liên tiếp. Ở 03 cam05, chênh lệch trung vị của các hiệu theo frame đạt 9,7 px trong đoạn 0–9.

## Phép thử độc lập

Sau khi push tag, P2 chạy một lần và lưu [ba cờ](../../ket-qua/flags_holdout.csv) ở commit 36422cb. Giữ cam01 frame 12–19 để kiểm bước lệch 0,75°. Tại bước 14–15, track 3 và 8 đạt 95 và 91 m/s. Cần đối chiếu hai ID trước khi xác nhận tráo xe. Không dùng ba cờ này để chỉnh ngưỡng hoặc tính precision thực hành.

## Bàn giao

Ưu tiên sửa cam03 của 01 từ frame 8 và cam05 của 03 ở frame 0–9. Sửa riêng track 3 của 01, track 2, 4, 6 của 03 và kiểm lại track 5, 90 của 04. Sequence 02 không có cờ nhưng cần kiểm mẫu. [QC 15 camera × sequence](../../ket-qua/qc6.csv) và [điều kiện mở lại](../../ket-qua/decision.md) nêu phạm vi từng quyết định.

P1 chọn ngưỡng, P2 chạy script, P3 ghi nhận sequence 03, P4 lập QC ban đầu. Hồ sơ điều phối P5 do Codex soạn để thành viên duyệt.
