# Báo cáo đồng thuận (IAA)

- File: N11_clip_086_HoangThuanThien.xml, N11_clip_086_HoangSyKhiem.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

## HoangThuanThien ↔ HoangSyKhiem

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 59 | 91 | 41 | 0,39 | 0,59 | 0,47 | — | — |
| lane | polyline | 85 | 15 | 15 | 0,85 | 0,85 | 0,85 | 5,1 | 0,68 |
| road_curb | polyline | 50 | 50 | 0 | 0,50 | 1,00 | 0,67 | 10,3 | 0,26 |
| traffic_sign | rectangle | 50 | 49 | 41 | 0,51 | 0,55 | 0,53 | — | — |

F1 gộp (micro): **0,62**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 85 | 1,00 | tốt (≥ 0,8) |
| lane.color | 85 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 50 | 0,00 | cần sửa quy tắc (< 0,6) |

ID switch: **0** trên 244 track-frame đã khớp → **0,00 / 100 track-frame**

## Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 85 | 2 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| lane.color | 85 | 2 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| traffic_sign.group | 50 | 2 | 0,0% | -0,980 | [-0,980; -0,980] | không dùng (< 0,667) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

## Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| HoangThuanThien | 0 | 341 | — |
| HoangSyKhiem | 0 | 449 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.
