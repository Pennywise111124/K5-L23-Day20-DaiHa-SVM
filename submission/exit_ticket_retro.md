# Exit ticket và retro · Day 20 · N11

## Tự chấm

1. **Chỉ số đồng thuận thay đổi rõ nhất:** F1 `traffic_sign` trên clip_086, từ 0,53 (v0) lên 0,97 (v1). F1 gộp từ 0,62 lên 0,78. Lưu ý v1 được sửa từ v0, không phải gán lại độc lập.
2. **Ca khó nhất:** `drivable` qua xe che (R-DRV-01, CR-03), clip_086 f20 và f45. F1 `drivable` chỉ tăng từ 0,47 lên 0,56, là lớp còn bất đồng nhiều nhất.
3. **Quyết định:** Kiểm thêm, chưa release. Chưa có mẫu QC được kiểm đầy đủ trên 7 clip bắt buộc, 5 clip chưa xác minh được là gán tay, nên không có tỷ lệ lỗi hợp lệ để release.

## Retro nhóm

1. **Giữ lại:** đo IAA rồi mới sửa guideline. Số đo chỉ đúng chỗ mơ hồ và dẫn tới 4 CR có bằng chứng.
2. **Mất thời gian / bất đồng nhất:** thống nhất cách vẽ `drivable` khi xe che, và hoàn thành 6 clip riêng không kịp.
3. **Lần sau:** gán clip riêng ngay trong buổi, mỗi người tự tạo task trên máy mình, kiểm XML bằng `check_tracks` sau từng clip.
