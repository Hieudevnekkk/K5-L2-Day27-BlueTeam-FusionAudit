# Nguyễn Hoàn Thiện · 2A202603123

26ai.thiennh@vinuni.edu.vn · P5 · Điều phối BlueTeam

Bản dự thảo do Codex tổng hợp từ Git và nhật ký, cần P5 xác nhận. Chưa có ghi nhận xem ảnh trực tiếp của P5.

## Phạm vi điều phối và bằng chứng

Đối chiếu tag lock-d27 (a66ab34) với kết quả holdout (36422cb). Mốc khóa giữ nguyên giới hạn 0,5° theo tiêu chí lô, xấp xỉ 9 px với tiêu cự 1000 px. Cờ cam03 của 01 đạt 1,10° ở frame 8–19. Nhật ký Codex-AI cho thấy cả xe đỗ và xe chạy lệch sau frame 7. Đây là ví dụ cần kiểm lại trong job 49.

Điểm cần điều chỉnh khi trình bày là tránh xem 0 cờ ở sequence 02 như đủ điều kiện Release. Không có lượt mở ảnh ở đây nên QC vẫn giữ Hold. Slide 3 so sánh cam03 của 01 với cam05 của 03 để phân biệt lỗi ngoại tham số và thời gian.

## Exit ticket

1. Xe đỗ khớp nhưng xe chạy lệch 10 px gợi ý lỗi đồng bộ SNS. Kiểm tra thời điểm chụp và quy tắc ghép frame trước khi sửa calibration.
2. Khóa ngưỡng tạo một mốc Git có thể kiểm chứng và tránh dùng sequence 05 để hiệu chỉnh chính bộ luật đang được đánh giá.
3. Bước nhảy 80 m/s có thể do tráo ID hoặc đặt sai một box. Xem frame ngay sau bước nhảy, so với tâm và ID trước đó. Hai box đổi chỗ nhưng cùng khớp điểm gợi ý tráo ID. Một box rời cụm điểm gợi ý đặt sai.
