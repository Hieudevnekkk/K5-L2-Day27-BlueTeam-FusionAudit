# Bàn giao P2

Đã giải nén `day27_practice.zip` vào `data/` và chạy trên sequence 01–04.
Dữ liệu nằm trong thư mục được Git bỏ qua.

## Trạng thái

- Đã tạo `track_health_01.csv` đến `track_health_04.csv`: tổng cộng 41 track.
- Đã pull commit P1 `4485e82` và chạy lại `flags_01.csv` đến `flags_04.csv` bằng `ket-qua/thresholds.yaml` của P1. Kết quả vẫn là 2 / 0 / 4 / 2 cờ.
- P3 ghi nhận 4/4 cờ sequence 03 là đúng trong 3 lượt kiểm tra. Một lượt kiểm tra cả track 4 và 6. Với cam05, P3 dùng phép chiếu ước lượng.
- Hai cờ sequence 01 và hai cờ sequence 04 còn trống ở `checked` và `correct`. Chỉ cập nhật sau khi nhóm xem và ghi nhận kết quả.

## Cờ theo ngưỡng P1 để nhóm kiểm tra

| Sequence | Số cờ | Vị trí và số đo |
| --- | ---: | --- |
| 01 | 2 | cam03 frame 8–19: calib_step 1.10°; track 3 frame 10–19: size_drift 25% |
| 02 | 0 | Chưa phát hiện cờ bằng ngưỡng P1; không đủ để kết luận Release |
| 03 | 4 | cam05 frame 0–9: moving_only 9.7 px; track 2 frame 6–9: yaw_flip; track 4 và 6 frame 11–12: implied_speed 84 m/s |
| 04 | 2 | track 5 frame 0–19: dài 9.50 m; track 90 frame 4–11: no_support <10 điểm |

P1 có thể đọc phân bố từ 41 dòng track: size_cv lớn nhất 0.1111
(sequence 01, track 3), hai giá trị 0.0208 và 0.0210 (sequence 03,
track 4 và 6), các giá trị còn lại bằng 0 theo độ chính xác CSV;
yaw jump lớn nhất 180° (sequence 03, track 2).
Tốc độ trong bảng sức khỏe là trung vị, nên vẫn cần luật implied_speed
để bắt bước nhảy ngắn của track 4 và 6.

## Đối chiếu số liệu cho bốn cờ còn mở

Các phép đo dưới đây dùng mã của lab và ngưỡng P1. Chưa tính các dòng này vào precision hay ngân sách xem ảnh.

| Cờ | Số đo | Cần đối chiếu trên CVAT |
| --- | --- | --- |
| 01 · calib_step | Trên cam03, trung vị độ lệch xe đỗ và xe chạy lần lượt là 1,37 và 2,89 px ở frame 0–7, tăng lên 18,71 và 20,53 px ở frame 8–19. | So frame 7 và 8 trên cam03. Track 2 đứng yên tăng từ 0,8 lên 15,8 px, track 7 đang chạy tăng từ 3,0 lên 23,6 px. Kiểm tra cả hai có lệch cùng hướng không. |
| 01 · size_drift | Track 3 dài 4,35 m ở frame 9 và 5,44 m ở frame 10, tăng 25%. | So hai frame trong khung 3D và cam01, kiểm tra phần box kéo dài có vượt thân xe không. |
| 04 · size_plausible | Track 5 dài 9,50 m suốt 20 frame, vượt giới hạn 6 m của lớp xe con. | Xem cam01 frame 9 cùng đám điểm để phân biệt xe dài thực tế với box bao thừa. |
| 04 · no_support | Track 90 có 0 điểm trong box sau lọc mặt đường ở từng frame 4–11. | Xem khung 3D frame 4 và 11, kiểm tra vùng quét và che khuất trước khi kết luận box ma. |

## Tái lập trên sequence 01–04 vào thư mục nháp

Đã nhận `ket-qua/thresholds.yaml` của P1. Các lệnh từ gốc repo bằng PowerShell:

```powershell
foreach ($s in "01","02","03","04") {
  python -X utf8 scripts/fusion_checks_l2.py --seq "data/sequence_$s" --thresholds ket-qua/thresholds.yaml --health "local/track_health_$s.csv" --out "local/flags_$s.csv"
}
```

Các lệnh này giữ nguyên xác nhận của nhóm trong `ket-qua/`.
P2 chỉ điền `checked=yes`, `correct=yes|no` khi nhóm đã xác nhận cờ tương ứng.
P3 giữ `audit_log.csv` và bảng precision. Khi ngưỡng đã khóa và có
sequence 05, P2 mới chạy holdout đúng một lần.

## Kiểm tra đã thực hiện

Đã đối chiếu 8 cờ với bảng precision của P3 ở commit `078e17a`. Bốn dòng sequence 03 có `yes,yes`. Sequence 02 chỉ có tiêu đề CSV.
