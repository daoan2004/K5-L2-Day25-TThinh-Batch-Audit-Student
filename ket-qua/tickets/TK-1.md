# TK-1 · Lô lo1 bị dịch ngang hệ thống trên mặt bằng (L-XY)

- **Mã:** TK-1
- **Batch:** lo1
- **Mức:** nang (nặng)
- **Trạng thái:** mở
- **Kiểu:** L-XY
- **Hiện tượng:** Toàn bộ 220 box (mọi class) trong `lo1` bị dịch ngang hệ thống $(\Delta x \approx +0,39\text{ m}, \Delta y \approx -0,34\text{ m})$ so với cụm điểm LiDAR thật, làm lượng điểm nằm trong box giảm mạnh (`Car` chỉ bắt được 24.158 điểm thay vì 35.620 điểm, `Cyclist` 4.819 thay vì 8.480 điểm).
- **Bằng chứng:** `ket-qua/batch_report.json` (`batch_rule_xy`: `pts_gain_car = 0.450`, `best_fix_dxy_car = [-0.38, 0.32]`; `pts_gain_cyclist = 0.722`, `best_fix_dxy_cyclist = [-0.40, 0.34]`); `ket-qua/audit_log.csv` dòng 2–4 (Vòng 2 xác nhận 3/3 box lệch tâm nặng) và dòng 5–6 (Vòng 3 xác minh sau sửa).
- **Ví dụ:** `s04f15:p1` (`Car`, số điểm LiDAR trong box tăng `894 → 2779`), `s05f39:p29` (`Car`, `139 → 850`), `s01f29:p33` (`Car`, `1113 → 1759`).
- **Tác động:** Ảnh hưởng toàn bộ 220 box (142 `Car`, 69 `Cyclist`, 9 `Pedestrian`); nếu Release nguyên gốc thì phần lớn box sẽ lệch tâm $> 0,3\text{ m}$ (`E7`) và giảm mạnh BEV-IoU.
- **Đề nghị:** Đội model/hạ tầng kiểm tra lại ma trận extrinsic LiDAR–vehicle và offset tọa độ `(x, y)` trong pipeline xuất pre-label cho `lo1`.
- **Đã làm:** Nhóm đã dịch ngược toàn bộ 220 box bằng `--dx -0.39 --dy 0.34` vào `ket-qua/lo1_fixed.json` (`fix_log.csv` dòng 2); sau sửa `batch_report_sau_sua.json` hết cờ `L-XY` (mức tăng điểm dư $< 1\%$), đã xác minh trên `s03f49:p1` và `s01f59:p10`.
