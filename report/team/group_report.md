# Báo cáo nhóm · Day 25

- **Mã nhóm:** `TThinh` · **Lớp:** `K5-L2`
- **Phân công:** Xem [TEAM.md](../../TEAM.md) — `P1` Nguyễn Minh Triết (`2A202603279`), `P2` Nguyễn Hữu Thịnh (`2A202603308`), `P3` Đào Bình An (`2A202603264`).
- **T1 (Đo mốc đối chiếu trên `s04f20` Day 24):** Sửa pre-label chỉ tốn `3,0` công so với `24,0` công vẽ mới từ đầu, tiết kiệm **87,5%** ([prelabel_report.md](../../ket-qua/prelabel_report.md)).
- **T2–T3 (Kế hoạch & Script):** Push [audit_plan.md](../../ket-qua/audit_plan.md) trước 15:00; [src/batch_checks.py](../../src/batch_checks.py) bắt chính xác 4/4 lô lỗi cả lô (`lo1:L-XY`, `lo3:L-YAW`, `lo4:L-SIZE`, `lo6:L-Z`) và 0 báo nhầm trên 2 lô sạch (`lo2`, `lo5`).
- **Ngân sách mở box T4:** Dùng **30 / 40** lượt soi (`P1: 10`, `P2: 10`, `P3: 10`; mỗi lô 5 lượt: 3 lượt Vòng 2 + 2 lượt Vòng 3), còn dư 10 lượt ([audit_log.csv](../../ket-qua/audit_log.csv)).

## Bảng tổng hợp 6 batch

| Lô | Chẩn đoán ban đầu | Phép sửa giữ lại (`fix_log.csv`) | Kết quả QC 60 box (`seed="TThinh"`) | Quyết định cuối |
| --- | --- | --- | --- | --- |
| `lo1` | `L-XY` (ALL, 220 box) | `--dx -0.39 --dy 0.34` → `lo1_fixed.json` | 9 box · 0 nặng · 2 chính (`E6 1/9`, `E2 1/9`) | **Release** |
| `lo2` | `L-NONE` (lô sạch, nguồn khác) | Giữ nguyên pre-label gốc | 9 box · 0 nặng · 0 chính | **Release** |
| `lo3` | `L-YAW` (`Cyclist`, 38 box) | `--class Cyclist --dyaw 3.14159265` → `lo3_fixed.json` | 13 box · 0 nặng · 2 chính (`E2 1/13`, `E6 1/13`) | **Release** |
| `lo4` | `L-SIZE` (`Car`, 135 box) | `--class Car --scale-l/w/h 1.176 --keep-base` → `lo4_fixed.json` | 8 box · 0 nặng · 0 chính | **Release** |
| `lo5` | `L-NONE` (lô sạch PointPillars) | Giữ nguyên pre-label gốc | 10 box · 0 nặng · 0 chính | **Release** |
| `lo6` | `L-Z` (ALL, 192 box) | `--dz -0.44` → `lo6_fixed.json` | 11 box · 0 nặng · 2 chính (`E2 2/11`) | **Release** |

Sau sửa, tổng cờ box giảm từ **516 → 392**, **0/6 lô** còn cảnh báo trong [batch_report_sau_sua.json](../../ket-qua/batch_report_sau_sua.json).

## Dẫn chứng trong thư mục bài nộp

- Kế hoạch & T1: [prelabel_report.md](../../ket-qua/prelabel_report.md), [audit_plan.md](../../ket-qua/audit_plan.md)
- Script & chẩn đoán: [batch_report.json](../../ket-qua/batch_report.json), [batch_report_sau_sua.json](../../ket-qua/batch_report_sau_sua.json), [script_note.md](../../ket-qua/script_note.md), [flags.csv](../../ket-qua/flags.csv)
- Nhật ký & tệp đã sửa: [audit_log.csv](../../ket-qua/audit_log.csv), [fix_log.csv](../../ket-qua/fix_log.csv), `lo1_fixed.json`, `lo3_fixed.json`, `lo4_fixed.json`, `lo6_fixed.json`
- Báo cáo lỗi model & phiếu lỗi: [model_defect_report.md](../../ket-qua/model_defect_report.md), `tickets/TK-1.md` … `TK-5.md`
- QC & Quyết định: [qc.csv](../../ket-qua/qc.csv), [decision.md](../../ket-qua/decision.md), [diagnosis.json](../../ket-qua/diagnosis.json), [present.pdf](../../ket-qua/present.pdf)

## Kết luận sau phản biện và điều nhóm bỏ sót

- **Quyết định sau phản biện:** Giữ nguyên phán quyết **Release** cho cả 6/6 lô (không phát sinh `verdict_revised.json`) vì toàn bộ 4 lỗi cả lô đã được gỡ với tham số đo từ LiDAR/thống kê nằm gọn trong dung sai và xác minh lại bằng 60 box QC độc lập (`0` lỗi nặng, không có mã lỗi lặp $> 30\%$).
- **Điều nhóm bỏ sót / cần cải thiện:** (1) Chưa kiểm tra các box ngoài bán kính $50\text{ m}$ và chưa quét toàn diện vật bị model bỏ sót (`E5`) trên cả 36 frame do giới hạn 40 lượt soi; (2) Class `Bus` ($n=2$ trong $50\text{ m}$ ở `lo2`) và `Pedestrian` ($n=5$ ở `lo4`, `lo6`) quá ít mẫu để kết luận thống kê tự động; (3) Ở bản nháp script đầu tiên, quy tắc `box_x - mean(pts_x)` bị lệch do tự che khuất LiDAR và ngưỡng `inside_t43 < 75%` báo nhầm do thiên lệch kích thước `Car` tự nhiên của PointPillars.
