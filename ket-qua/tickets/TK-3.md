# TK-3 · Class Car ở lô lo4 bị thu nhỏ kích thước ~0.85x hàng loạt (L-SIZE)

- **Mã:** TK-3
- **Batch:** lo4
- **Mức:** nang (nặng)
- **Trạng thái:** mở
- **Kiểu:** L-SIZE
- **Hiện tượng:** Toàn bộ 135 box `Car` trong `lo4` bị thu nhỏ đồng đều khoảng $0,85\times$ cả 3 chiều (trung vị $3,54 \times 1,49 \times 1,27\text{ m}$ so với $4,05 \times 1,73 \times 1,49\text{ m}$ ở các lô PointPillars khác), khiến **$0,0\%$ (0/135)** box `Car` lọt Bảng 4.3, trong khi `Cyclist` vẫn bình thường ($96,7\%$ lọt Bảng 4.3).
- **Bằng chứng:** `ket-qua/batch_report.json` (`batch_rule_size`: `median_lwh_car = [3.54, 1.486, 1.274]`, `inside_t43_car = 0.0`, `n_car = 135`); `ket-qua/audit_log.csv` dòng 17–19 (Vòng 2 xác nhận 3/3 box `Car` nhỏ hơn rõ rệt cụm điểm LiDAR thân xe) và dòng 20–21 (Vòng 3 xác minh sau sửa).
- **Ví dụ:** `s02f06:p13` (`Car`, $3,03 \times 1,42 \times 1,20\text{ m}$), `s02f27:p9` (`Car`, $3,54 \times 1,49 \times 1,26\text{ m}$), `s03f52:p3` (`Car`, $3,37 \times 1,46 \times 1,26\text{ m}$).
- **Tác động:** Ảnh hưởng toàn bộ 135/135 box `Car` của `lo4` (100% sai kích thước $> 15\%$ / ngoài Bảng 4.3, mã `E3`), làm giảm mạnh IoU 3D và cắt cụt phần đầu/đuôi xe.
- **Đề nghị:** Đội model kiểm tra lại cấu hình kích thước anchor hoặc hệ số hậu xử lý kích thước riêng cho class `Car` khi chạy inference trên `lo4`.
- **Đã làm:** Nhóm đã phóng đại `1.176x` (tương ứng $1/0,85$) kèm giữ đáy `--keep-base` cho toàn bộ 135 `Car` vào `ket-qua/lo4_fixed.json` (`fix_log.csv` dòng 4); sau sửa trung vị `Car` đạt $[4,16, 1,75, 1,50]\text{ m}$, tỉ lệ lọt Bảng 4.3 tăng từ `0,0%` lên `64,4%` (hết cờ `L-SIZE`), đã xác minh trên `s04f07:p2` và `s04f27:p9`.
