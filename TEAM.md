# BlueTeam · Day 27

Lớp L2 · Repo K5-L2-Day27-BlueTeam-FusionAudit · Nhánh A theo cấu hình 6 luật hiện tại.

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| --- | --- | --- | --- | --- | --- |
| 1 | Vi Thanh Đức | 2A202603051 | 26ai.ducvt2@vinuni.edu.vn | P1 | Chốt ngưỡng |
| 2 | Dương Quang Chung | 2A202603217 | 26ai.chungdq@vinuni.edu.vn | P2 | Chạy script, tổng hợp CSV và chạy holdout |
| 3 | Phạm Tiến Dũng | 2A202603061 | 26ai.dungpt3@vinuni.edu.vn | P3 | Quản lý nhật ký và tính precision |
| 4 | Nguyễn Minh Hiếu | 2A202603091 | 26ai.hieunm11@vinuni.edu.vn | P4 | Đối chiếu bằng chứng, QC và quyết định |
| 5 | Nguyễn Hoàn Thiện | 2A202603123 | 26ai.thiennh@vinuni.edu.vn | P5 | Khóa ngưỡng, tổng hợp báo cáo và nộp bài |

## T1 · Sequence 01, frame 0, cam03

- Xe đỗ track 2 có tốc độ trung vị 0,57 m/s, 368 điểm LiDAR trong box sau lọc mặt đường và độ lệch 1,1 px.
- Xe chạy track 7 có tốc độ trung vị 13,05 m/s, 380 điểm trong box và độ lệch 3,0 px.

Cả hai box đều có điểm LiDAR và lệch dưới 9 px so với detection 2D. Ảnh mô phỏng cam03 cho thấy các xe che một phần nhau ở nửa phải khung hình. Đối chiếu của Codex với số đo chưa cho thấy bất đồng rõ ở hai track này. Lượt làm quen T1 ngoài quỹ.

P3 là người duy nhất ghi audit_log.csv. Mỗi thành viên nộp báo cáo riêng trong report/team/ theo mẫu MSSV_HoTen.md.
