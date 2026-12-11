# TK-2 · Class Cyclist ở lô lo3 bị ngược hướng 180 độ hàng loạt (L-YAW)

- **Mã:** TK-2
- **Batch:** lo3
- **Mức:** nang (nặng)
- **Trạng thái:** mở
- **Kiểu:** L-YAW
- **Hiện tượng:** Toàn bộ 38 box `Cyclist` trong `lo3` bị quay ngược hướng $180^\circ$ so với chiều di chuyển thực tế và dòng xe `Car` cùng làn ($7/10 = 70,0\%$ cặp `Cyclist–Car` cùng trục trong $8\text{ m}$ ngược hướng $> 135^\circ$, trong khi các lô sạch chỉ $0\%\text{–}27\%$).
- **Bằng chứng:** `ket-qua/batch_report.json` (`batch_rule_yaw`: `collinear_opp_ratio = 0.700`, `collinear_opposite = 7`, `collinear_aligned = 3`; sai số trục PCA chỉ $4,6^\circ$ chứng tỏ chỉ đảo dấu $180^\circ$); `ket-qua/audit_log.csv` dòng 12–14 (xác nhận trên ảnh camera ở CVAT 3/3 `Cyclist` quay ngược đầu) và dòng 15–16 (xác minh sau sửa).
- **Ví dụ:** `s03f14:p25` (`Cyclist`, lệch $177,3^\circ$ so với `Car p4`), `s03f45:p3` (`Cyclist`, lệch $175,7^\circ$ so với `Car p39`), `s01f33:p3` (`Cyclist`, lệch $168,2^\circ$ so với `Car p14`).
- **Tác động:** Ảnh hưởng toàn bộ 38/38 box `Cyclist` của `lo3` (lỗi nặng `E1` ngược hướng $> 90^\circ$); nếu Release sẽ làm sai hoàn toàn bài toán dự đoán quỹ đạo xe máy/xe đạp.
- **Đề nghị:** Đội model kiểm tra bước gán/chuyển đổi góc `yaw` riêng cho nhánh dự đoán `Cyclist` (có khả năng cộng nhầm $\pi$ hoặc đảo dấu hướng).
- **Đã làm:** Nhóm đã xoay $+180^\circ$ (`--class Cyclist --dyaw 3.14159265`) cho toàn bộ 38 `Cyclist` vào `ket-qua/lo3_fixed.json` (`fix_log.csv` dòng 3); sau sửa `collinear_opp_ratio` giảm từ `0.700` xuống `0.300` (hết cờ `L-YAW`), đã xác minh trên `s01f33:p6` và `s01f33:p23`.
