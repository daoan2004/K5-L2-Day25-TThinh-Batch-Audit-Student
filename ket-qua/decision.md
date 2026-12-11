# Quyết định cho 6 batch · Nhóm TThinh

Seed QC: `random.seed("TThinh")` · lệnh: `python scripts/qc_sample.py draw data --group TThinh --fixed ket-qua --out ket-qua/qc.csv` · số box: **60** (`lo1: 9`, `lo2: 9`, `lo3: 13`, `lo4: 8`, `lo5: 10`, `lo6: 11`; toàn bộ trong bán kính 50 m, mỗi lô ≥ 8 box).

| Batch | Quyết định | Lỗi hàng loạt | Số lỗi `chinh` trong mẫu | Số lỗi `nang` | Nguyên nhân gốc | Số liệu |
| --- | --- | --- | ---: | ---: | --- | --- |
| lo1 | **Release** | `L-XY` (đã sửa `lo1_fixed.json`) | 2 / 9 (`E6 1/9`, `E2 1/9`) | 0 | `cảm biến` | `--dx -0.39 --dy 0.34` trên 220 box; `pts_gain` Car $+45,0\%$, Cyclist $+72,2\%$ → sau sửa `<1%`, 0 cờ `L-XY`; QC 0 lỗi nặng |
| lo2 | **Release** | `L-NONE` | 0 / 9 | 0 | — | Không có chỉ số vượt ngưỡng (`Car 4,39×1,83×1,56 m`, `base-g = +0,079 m`, `XY gain = +0,6%`); T4 5/5 `OK`; QC 0/9 lỗi chính |
| lo3 | **Release** | `L-YAW` (đã sửa `lo3_fixed.json`) | 2 / 13 (`E2 1/13`, `E6 1/13`) | 0 | `quy trình` | `--class Cyclist --dyaw 3.14159265` trên 38 `Cyclist`; `collinear_opp_ratio` giảm `0,700 → 0,300`, 0 cờ `L-YAW`; QC 0 lỗi nặng |
| lo4 | **Release** | `L-SIZE` (đã sửa `lo4_fixed.json`) | 0 / 8 | 0 | `model` | `--class Car --scale-l/w/h 1.176 --keep-base` trên 135 `Car`; trung vị `[3,54,1,49,1,27] → [4,16,1,75,1,50] m`, lọt Bảng 4.3 `0,0% → 64,4%`; QC 0/8 lỗi chính |
| lo5 | **Release** | `L-NONE` | 0 / 10 | 0 | — | Không có chỉ số vượt ngưỡng (`Car 4,12×1,74×1,50 m`, `base-g = +0,143 m`, `XY gain = +0,9%`); T4 5/5 `OK`; QC 0/10 lỗi chính |
| lo6 | **Release** | `L-Z` (đã sửa `lo6_fixed.json`) | 2 / 11 (`E2 2/11`) | 0 | `cảm biến` | `--dz -0.44` trên 192 box; `Car base-g` giảm `+0,518 → +0,078 m`, `Cyclist` `+0,555 → +0,115 m`, 0 cờ `L-Z`; QC 0 lỗi nặng, lặp nhiều nhất `18,2% ≤ 30%` |

Luật quyết định nhóm dùng: **Giữ nguyên luật trong README và `qc_sample.py summary`**. Quyết định áp dụng cho phiên bản **sau khi đã sửa** (`final_file`):
- Cả 4 lô từng hỏng (`lo1`, `lo3`, `lo4`, `lo6`) đều đã gỡ triệt để lỗi cả lô (`batch_report_sau_sua.json` ghi nhận **0/6 lô** còn cờ), tổng cờ box giảm từ `516 → 392`, và kết quả QC 60 box cho thấy **0 lỗi nặng**, không có mã lỗi nào lặp $> 30\%$ mẫu (mức lặp cao nhất chỉ `2/11 = 18,2%` ở `lo6`), nên cả 6 lô đều đủ điều kiện **Release**.
- Các lỗi lẻ còn sót (box thưa điểm `E6` ở $30\text{–}50\text{ m}$ và thiên lệch kích thước `Car` hơi nhỏ của PointPillars) đã được ghi vào `ket-qua/model_defect_report.md` và 5 phiếu lỗi `ket-qua/tickets/TK-1.md` … `TK-5.md`.
