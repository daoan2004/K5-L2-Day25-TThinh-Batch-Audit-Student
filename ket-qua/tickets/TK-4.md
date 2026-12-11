# TK-4 · Toàn bộ lô lo6 bị bay cao hơn mặt đường ~+0.44 m (L-Z)

- **Mã:** TK-4
- **Batch:** lo6
- **Mức:** nang (nặng)
- **Trạng thái:** mở
- **Kiểu:** L-Z
- **Hiện tượng:** Toàn bộ 192 box (mọi class `Car`, `Cyclist`, `Pedestrian`) trong `lo6` bị dịch lên cao $\approx +0,44\text{ m}$ so với mặt đường cục bộ (`Car`: `median(base - ground_z) = +0,518 m`, `median_base = -1,230 m`, tỉ lệ cờ `E2` là $71,1\%$; `Cyclist`: `+0,555 m`, `E2 = 67,8%`).
- **Bằng chứng:** `ket-qua/batch_report.json` (`batch_rule_base`: `median_base_minus_ground_car = 0.518`, `median_base_minus_ground_cyclist = 0.555`, `median_base_minus_ground_pedestrian = 0.873`); `ket-qua/audit_log.csv` dòng 27–29 (xác nhận góc nhìn bên 3/3 box lơ lửng rõ trên mặt đường) và dòng 30–31 (xác minh sau sửa).
- **Ví dụ:** `s01f43:p10` (`Car`, `base - ground = +0,53 m`), `s01f56:p3` (`Car`, `+0,45 m`), `s02f34:p4` (`Cyclist`, `+0,48 m`).
- **Tác động:** Ảnh hưởng toàn bộ 192 box trong `lo6` (128 `Car`, 59 `Cyclist`, 5 `Pedestrian`); nếu Release sẽ tạo hàng loạt lỗi `E2` lệch độ cao đáy $> 0,3\text{ m}$.
- **Đề nghị:** Đội model/dữ liệu kiểm tra lại chiều cao gắn cảm biến LiDAR (`z_sensor`) hoặc tham số trừ mặt đất của sequence thuộc `lo6`.
- **Đã làm:** Nhóm đã hạ độ cao toàn bộ 192 box bằng `--dz -0.44` vào `ket-qua/lo6_fixed.json` (`fix_log.csv` dòng 5); sau sửa `Car` `base - ground` giảm từ `+0,518 m` xuống `+0,078 m`, `Cyclist` từ `+0,555 m` xuống `+0,115 m` (hết cờ `L-Z`), đã xác minh trên `s01f43:p11` và `s01f43:p7`.
