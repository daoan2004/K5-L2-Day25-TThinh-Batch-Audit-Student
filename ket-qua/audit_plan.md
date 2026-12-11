# Kế hoạch kiểm định · Nhóm TThinh

## 1. Giả thuyết (≥ 3, mỗi giả thuyết có cách bác bỏ)

Dựa trên phân bố số lượng box theo class (`check_setup.py --data data --counts`: 6 lô, mỗi lô 6 frame; `lo1` 220 box, `lo2` 145 box — duy nhất có 11 Truck và 4 Bus, `lo3` 183 box, `lo4` 170 box, `lo5` 182 box, `lo6` 192 box) và các kiểu lỗi cả lô phổ biến của pre-label 3D (`L-Z`, `L-SIZE`, `L-XY`, `L-YAW`):

- **H1 (Lỗi độ cao cả lô `L-Z`):** Ít nhất một lô có một class đủ mẫu ($n \ge 5$, ưu tiên `Car` hoặc `Cyclist`) bị dịch độ cao đồng loạt so với mặt đường. **Bác bỏ nếu** trên cả 6 lô, với mọi class có $n \ge 5$, trung vị hiệu độ cao đáy box so với mặt đất quanh box $|\text{median}(\text{base} - \text{ground\_z})| \le 0,20\text{ m}$ và $|\text{median}(\text{base}) - \text{REF\_BASE}| \le 0,25\text{ m}$.
- **H2 (Lỗi kích thước cả lô `L-SIZE`):** Ít nhất một lô có một class ($n \ge 5$) bị co/giãn đồng loạt chiều dài, rộng hoặc cao làm nhiều box trượt khỏi Bảng 4.3. **Bác bỏ nếu** trên cả 6 lô, với mọi class $n \ge 5$, tỉ lệ box nằm trong Bảng 4.3 đạt $\ge 80\%$ và trung vị $(l, w, h)$ của từng lô không lệch quá $12\%$ so với trung vị chung của 6 lô (hoặc kích thước Car chuẩn $4,42 \times 1,80 \times 1,55\text{ m}$).
- **H3 (Lỗi lệch vị trí mặt bằng `L-XY`):** Ít nhất một lô bị dịch ngang $(dx, dy)$ đồng loạt do sai lệch tọa độ/calib khiến tâm box lệch hệ thống khỏi cụm điểm LiDAR bên trong box. **Bác bỏ nếu** trên cả 6 lô, với mọi class $n \ge 5$ (xét box có $\ge 10$ điểm LiDAR), độ lớn vector trung vị $(\text{median}(x_{\text{box}} - \bar{x}_{\text{pts}}), \text{median}(y_{\text{box}} - \bar{y}_{\text{pts}})) \le 0,25\text{ m}$ và không lệch hẳn so với 5 lô còn lại.
- **H4 (Lỗi ngược hướng `L-YAW`):** Ít nhất một lô có class `Cyclist` (hoặc `Car`) bị đảo hướng gần $180^\circ$ hàng loạt. **Bác bỏ nếu** tỉ lệ `Cyclist` có góc lệch yaw $> 135^\circ$ so với `Car` gần nhất trong bán kính $8\text{ m}$ ở mọi lô đều $< 40\%$ (hoặc khi mở $\ge 2$ box nghi ngờ kiểm tra ảnh camera thấy đầu xe/người đi xe đạp vẫn đúng hướng).
- **H5 (Mẫu nhỏ ở `lo2` và `Pedestrian`):** Các class có số lượng ít (`Bus` $n=4$ ở `lo2`, `Pedestrian` $n=5$ ở `lo4`, `lo6`) dễ gây cảnh báo nhầm nếu chỉ nhìn số lượng tuyệt đối. **Bác bỏ nếu** khi soi trực tiếp trên CVAT các box bị gắn cờ của nhóm nhỏ này, lỗi lặp lại đồng nhất theo cùng một phép biến đổi trên $\ge 80\%$ số box trong class.

## 2. Thống kê sẽ tính (script `src/batch_checks.py`)

| Chỉ số | Theo class | So với | Ngưỡng cảnh báo |
| --- | --- | --- | --- |
| Trung vị đáy box ($z - h/2$) và trung vị $(\text{base} - \text{ground\_z})$ | Car, Cyclist, Pedestrian, Truck ($n \ge 5$) | `REF_BASE` trong README và `ctx.ground_z` | $|\text{median}(\text{base} - \text{ground\_z})| > 0,20\text{ m}$ hoặc $|\text{median}(\text{base}) - \text{REF\_BASE}| > 0,25\text{ m}$ (`L-Z`) |
| Trung vị $(l, w, h)$ và tỉ lệ lọt Bảng 4.3 | Car, Cyclist, Pedestrian, Truck ($n \ge 5$) | Bảng 4.3 và trung vị chéo 6 lô | Tỉ lệ trong Bảng 4.3 $< 75\%$ hoặc trung vị $l/w/h$ lệch $> 12\%$ so với trung vị 6 lô (`L-SIZE`) |
| Vector trung vị độ lệch tâm box vs tâm điểm LiDAR $(\Delta x, \Delta y)$ trong hệ tọa độ lô | Car, Cyclist, Truck ($n \ge 5$, box $\ge 10$ điểm) | $0\text{ m}$ và trung vị 6 lô | $\sqrt{\text{med}(\Delta x)^2 + \text{med}(\Delta y)^2} > 0,25\text{ m}$ và lệch rõ hơn các lô còn lại (`L-XY`) |
| Tỉ lệ `Cyclist` lệch yaw $> 135^\circ$ so với `Car` gần nhất trong $8\text{ m}$ | Cyclist ($n_{\text{pair}} \ge 5$) | Hướng `Car` lân cận (`ctx.neighbors(box, 8)`) | Tỉ lệ ngược hướng $\ge 45\%$ (`L-YAW`, bắt buộc kiểm camera) |
| Tỉ lệ box dính cờ `E2`, `E3`, `E6` | Tất cả class | So sánh chéo giữa 6 lô | Tỉ lệ cờ của một lô cao hơn hẳn mức nền các lô còn lại ($\ge 40\%$ và gấp $\ge 2$ lần trung vị 6 lô) |

## 3. Ngân sách 40 lần mở box

| Batch | T1 đã mở | Vòng 2 | Vòng 3 | Dự phòng | Tổng |
| --- | ---: | ---: | ---: | ---: | ---: |
| lo1 | 0 | 3 | 2 | 2 | 7 |
| lo2 | 0 | 4 | 2 | 2 | 8 |
| lo3 | 0 | 3 | 2 | 1 | 6 |
| lo4 | 0 | 3 | 2 | 1 | 6 |
| lo5 | 0 | 3 | 2 | 1 | 6 |
| lo6 | 0 | 3 | 2 | 2 | 7 |
| **Cộng** | **0** | **19** | **12** | **9** | **40** |

*(Lưu ý: T1 dùng frame Day 24 nên không tốn lượt thuộc 6 lô; tổng ngân sách phân bổ đúng **40 lượt**, tuyệt đối không vượt 40).*

Cách rút box:
- **Lô có cảnh báo từ script:** Rút 2–3 box bị cảnh báo nặng nhất (nằm trong bán kính 50 m, đủ điểm LiDAR và thấy rõ trên ảnh camera) để xác nhận lỗi hàng loạt ở Vòng 2; sau khi sửa, rút thêm 2 box **khác** (ngẫu nhiên theo `seed="TThinh"`) trong cùng class ở Vòng 3 để xác minh.
- **Lô không có cảnh báo từ script:** Rút 2–3 box ngẫu nhiên (phân tầng theo class chính `Car`/`Cyclist`, trong bán kính 50 m) để kiểm tra chéo tránh script bỏ sót (đặc biệt lỗi `L-YAW` trên `Car` hoặc lỗi lẻ nặng).
- Ưu tiên thêm dự phòng cho `lo2` (có tới 5 class gồm cả `Truck`, `Bus`) và các lô cần kiểm tra thêm sau khi sửa.

## 4. Khi nào dừng, khi nào kết luận

- **Script cảnh báo một batch:** Mở tối đa **3 box** ở Vòng 2, kiểm tra cả góc nhìn từ trên xuống (BEV), góc nhìn bên (side view) và ảnh camera. Nếu cả 3/3 (hoặc $\ge 2/3$ kèm số liệu script đồng nhất) xác nhận cùng một lỗi hệ thống thì dừng soi để tiến hành sửa cả lô bằng `fix_lot.py`; sau sửa mở thêm **2 box khác** để xác minh.
- **Coi batch không có lỗi hàng loạt (`L-NONE`) khi:** Không có quy tắc `batch_rule_*` nào vượt ngưỡng (sau khi đối chiếu với 5 lô còn lại), và khi mở kiểm tra ngẫu nhiên 2–3 box không thấy lỗi lặp có hệ thống (chỉ gặp 0 lỗi chính hoặc vài lỗi lẻ `E5`/`E6` xuất hiện tương tự ở các lô khác).
- **Kết luận là lỗi hàng loạt (`L-Z`, `L-SIZE`, `L-XY`, `L-YAW`, `L-OTHER`) khi:** Đồng thời thỏa mãn (1) chỉ số thống kê của script trên class có đủ mẫu ($n \ge 5$) vượt ngưỡng và lệch rõ so với mặt bằng chung 6 lô, và (2) mở kiểm tra trực tiếp trên CVAT (kèm side view / camera) xác nhận lỗi lặp lại theo cùng một quy luật trên các box đã soi.

## 5. Thay đổi sau khóa (ghi giờ và lý do)

-
