# Báo cáo pre-label

- Model: YOLOP yolop-640-640.onnx (hustvl/YOLOP), nhom tu chay
- Pre-label: N11_clip_011_model.xml (4 track)
- Đã sửa: N11_clip_011_review.xml (13 track)
- Đã review: 4/4 track pre-label

| Accept | Edit | Delete | Missed |
|---|---|---|---|
| 0 (0%) | 2 (50%) | 2 (50%) | 11 |

Tỉ lệ accept / edit / delete tính trên số track pre-label đã review.
Missed là số track chỉ có trong bản đã sửa. Số này phản ánh các track bỏ sót mà nhóm đã bổ sung.

## Model bỏ sót (dài nhất trước, chọn tối đa 3 điểm cho báo cáo)

| Track | Lớp | Frame | Số frame |
|---|---|---|---|
| #0 | lane | f0–f49 | 50 |
| #5 | road_curb | f8–f32 | 25 |
| #4 | road_curb | f2–f17 | 16 |
| #6 | road_curb | f27–f40 | 14 |
| #11 | traffic_sign | f0–f11 | 12 |
| #3 | road_curb | f0–f7 | 8 |
| #8 | traffic_sign | f0–f4 | 5 |
| #9 | traffic_sign | f0–f4 | 5 |
| #7 | traffic_sign | f0–f1 | 2 |
| #2 | road_curb | f0–f0 | 1 |
| #10 | traffic_sign | f0–f0 | 1 |

### 3 ví dụ (clip_011, ID theo file đã sửa)

1. **#0 lane L1, f0–f49.** Model chỉ có hai đoạn rời cho vạch này (track model #0 f0–f7 và #1 f29–f48), không có gì ở f8–f28. Nhóm xóa hai đoạn và vẽ một track liên tục, `style = dashed`. Script không ghép được track mới với hai đoạn cũ nên tính là 2 delete và 1 missed.
2. **#5 road_curb, f8–f32.** Mép vỉa hè bên phải (thấy rõ ở f10, f20) không có trong pre-label.
3. **#11 traffic_sign prohibitory, f0–f11.** Biển tròn trên cột đỏ trắng bên phải (thấy rõ ở f10) không có trong pre-label.

Lưu ý: script pre-label của nhóm chỉ xuất `lane` và `drivable`, nên toàn bộ `road_curb` và `traffic_sign` được tính là missed. Đây là giới hạn của cấu hình, không phản ánh khả năng phát hiện của model trên hai lớp này.

## Chi tiết theo track

| Trạng thái | Track model | Track đã sửa | Lớp | Lý do sửa |
|---|---|---|---|---|
| edit | 2 | 1 | lane | vòng đời (f0–f47 → f0–f49), hình, `style` solid → dashed |
| edit | 3 | 12 | drivable | hình: polygon model lan sang làn bên (f10, f20), thu về làn đang đi |
| delete | 0 | — | lane | đoạn rời f0–f7, vẽ lại thành track #0 |
| delete | 1 | — | lane | đoạn rời f29–f48, vẽ lại thành track #0 |