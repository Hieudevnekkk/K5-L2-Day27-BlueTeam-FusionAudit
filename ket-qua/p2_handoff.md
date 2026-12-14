# Bàn giao P2

Đã giải nén `day27_practice.zip` vào `data/` và chạy trên sequence 01–04.
Dữ liệu nằm trong thư mục được Git bỏ qua.

## Trạng thái

- Đã tạo `track_health_01.csv` đến `track_health_04.csv`: tổng cộng 41 track.
- Đã pull commit P1 `4485e82` và chạy lại `flags_01.csv` đến `flags_04.csv` bằng `ket-qua/thresholds.yaml` của P1. Kết quả vẫn là 2 / 0 / 4 / 2 cờ.
- `checked` và `correct` để trống: chưa có xác nhận bằng mắt của nhóm.
- Chưa chạy sequence 05; gói practice không chứa sequence này. Chưa có tag `lock-d27`.
- Không ghi nhật ký thay P3 và không kết luận nguyên nhân gốc thay P4.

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

## Lệnh tái lập trên sequence 01–04

Đã nhận `ket-qua/thresholds.yaml` của P1. Các lệnh từ gốc repo bằng PowerShell:

```powershell
foreach ($s in "01","02","03","04") {
  python -X utf8 -m labkit --health "sequence_$s" --thresholds ket-qua/thresholds.yaml
  python -X utf8 scripts/fusion_checks_l2.py --seq "data/sequence_$s" --thresholds ket-qua/thresholds.yaml --out "ket-qua/flags_$s.csv"
}
```

Các lệnh này ghi lại CSV; thực hiện trước khi cập nhật xác nhận của nhóm.
P2 chỉ điền `checked=yes`, `correct=yes|no` khi nhóm đã xác nhận cờ tương ứng.
P3 giữ `audit_log.csv` và bảng precision. Khi ngưỡng đã khóa và có
sequence 05, P2 mới chạy holdout đúng một lần.

## Kiểm tra đã thực hiện

`python -X utf8 check_setup.py` chạy thành công; cả tám lệnh sinh CSV
đều trả mã 0. Kiểm tra CSV có đúng cột, đủ sequence và cờ chưa xác nhận.
Chưa kiểm checkpoint nhóm vì TEAM và hồ sơ các vai khác còn chưa hoàn thiện.
