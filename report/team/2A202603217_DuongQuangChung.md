# Báo cáo cá nhân — Dương Quang Chung · 2A202603217

26ai.chungdq@vinuni.edu.vn · BlueTeam · P2

## Phần việc và bằng chứng

Tôi tổng hợp 41 track từ bốn bảng track_health và chạy sáu luật với ngưỡng P1 ở commit 4485e82. Bốn tệp flags_01 đến flags_04 có lần lượt 2, 0, 4 và 2 cờ. Tôi đề xuất giữ ngưỡng phân loại xe chạy 3 m/s vì 25 track có tốc độ trung vị tối đa 0,75 m/s và 16 track còn lại đạt ít nhất 6,77 m/s.

Nếu chỉ nhìn tốc độ trung vị 0,55 và 0,45 m/s của track 4 và 6 ở sequence 03, tôi sẽ xếp cả hai vào nhóm xe đỗ. Khi xét riêng bước 11–12, tốc độ suy ra đạt 84 m/s. Nhật ký P3 ghi nhận hai box tráo ID trong khung 3D. Vì vậy cần kiểm tra từng bước thời gian ngay cả với xe đỗ.

Tôi đối chiếu cờ calib_step ở sequence 01 bằng số liệu và xem trực tiếp trên CVAT (job 49) tại frame 7, 8 và 10. Từ frame 7 sang 8 trên cam03, độ lệch track 2 tăng từ 0,8 lên 15,8 px và track 7 từ 3,0 lên 23,6 px. Cả xe đỗ lẫn xe chạy đều lệch, gợi ý lỗi calibration. Kết quả kiểm tra sequence 01 và 04 được ghi nhận với bí danh P2 trong audit_log.csv.

Tôi chạy script kiểm tra, tính số tổng hợp và đối chiếu kết quả với các tệp CSV, nhật ký audit_log.csv và bảng precision. Các cờ chưa xem trên CVAT không được tính vào số cờ đã xác nhận.

## Exit ticket

1. Xe đỗ khớp nhưng xe chạy lệch 10 px gợi ý lệch đồng bộ thời gian (SNS). Có thể dùng PRC nếu truy được lỗi ghép timestamp trong quy trình.
2. Khóa ngưỡng trước sequence 05 giúp đánh giá bộ luật trên dữ liệu chưa dùng để chọn ngưỡng. Chỉnh theo kết quả holdout sẽ làm mất tính độc lập của phép thử.
3. Tốc độ suy ra 80 m/s có thể do tráo ID hoặc đặt sai box một frame. Mở frame ngay sau bước nhảy và đối chiếu với vị trí trước đó trong bảng track. Nếu hai box đổi xe nhưng vẫn ôm đúng cụm điểm, nghi tráo ID. Nếu một box rời cụm điểm và track kia vẫn đúng, nghi đặt sai box.
