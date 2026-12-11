# Báo cáo cá nhân · Day 25 — Nguyễn Hữu Thịnh (`2A202603308`)

- **Nhóm:** `TThinh` (`K5-L2`) · **Mã vai:** `P2`
- **Phần việc chính:** Phụ trách nhật ký & QC (`audit_log.csv`, `fix_log.csv`, `model_defect_report.md`, `tickets/TK-1..5.md`, `qc.csv`, `decision.md`), đọc báo cáo script `lo3, lo4` (Vòng 1), mở box và sửa `lo1, lo2` (Vòng 2), xác minh sau sửa `lo5, lo6` (Vòng 3), và thực hiện QC `lo3, lo4` (`21` box trong `qc.csv`).

## Phiếu cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu (`s04f20`) | Sửa pre-label giúp giảm 87,5% công so với vẽ từ đầu | `checks.py` bắt 10 cờ `E2` và 1 cờ `E3` nhưng bỏ sót hướng 180° và `E5` | Luôn kết hợp script hình học với kiểm tra trực quan |
| Lô của tôi ở vòng 1 (`lo3, lo4`) | `lo3` nghi `L-YAW` (`Cyclist`); `lo4` lỗi `L-SIZE` (`Car`) | `lo3` có `7/10` cặp `Cyclist-Car` ngược hướng; `lo4` có `0%` `Car` lọt Bảng 4.3 | Chuyển `P3` soi camera `lo3` và sửa cả hai lô ở Vòng 2 |
| Lô của tôi ở vòng 2 (`lo1, lo2`) | `lo1` lỗi `L-XY` toàn lô; `lo2` sạch (`L-NONE`) | `lo1` (`s04f15:p1`, `s05f39:p29`, `s01f29:p33`) lệch hẳn cụm LiDAR; `lo2` 3/3 box soi đều khớp | Sửa `lo1` bằng `--dx -0.39 --dy 0.34`, giữ nguyên `lo2` |
| Lô của tôi ở vòng 3 (`lo5, lo6`) | `lo5` sạch; `lo6_fixed.json` đã hết bay cao | `lo6` (`s01f43:p11, p7`) sau `--dz -0.44` bám sát mặt đường; `lo5` 2/2 box xác minh `OK` | Rút mẫu QC 60 box bằng `seed="TThinh"` |
| Một cảnh báo của script mà tôi cho là nhầm | Cảnh báo `L-SIZE` trên `lo2` (`Cyclist`) ở bản nháp đầu | `lo2` đến từ nguồn không có `pp_score`, `Cyclist` cao trung vị `1,48 m` (lọt Bảng 4.3 53,3%) nhưng ôm khít đỉnh LiDAR (`+0,137 m`) | Không sửa `lo2` để tránh phá hỏng lô sạch |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | `lo1 s04f15:p1` (`Car`) trông vẫn chứa 894 điểm nhưng thực tế bị lệch sang một bên | Khi dịch `(-0.39, +0.34)`, số điểm LiDAR trong box tăng vọt `894 → 2779` | Luôn kiểm mật độ điểm quanh viền box, không chỉ đếm điểm bên trong |

**Phần của tôi cho slide 4.** Ban đầu tôi định giữ box Car `lo1/s04f15:p1` vì có 894 điểm LiDAR bên trong. Khi dịch tâm −0,39 m theo X và +0,34 m theo Y, số điểm tăng lên 2.779. Hai box Car khác cũng tăng từ 139 lên 850 và từ 1.113 lên 1.759 điểm với cùng phép dịch. Tôi đổi đề xuất từ giữ nguyên box sang sửa độ lệch tâm của lô. Nhóm đã kiểm tra lại trên hai box khác ở vòng 3 trước khi giữ phép sửa. [Nhật ký mở box](../../ket-qua/audit_log.csv) · [Nhật ký sửa](../../ket-qua/fix_log.csv)

## Kết quả QC tôi phụ trách

| Lô sau sửa | Box đã xem | OK | Lỗi nhẹ | Lỗi chính | Lỗi nặng |
| --- | ---: | ---: | ---: | ---: | ---: |
| lo3 | 13 | 10 | 1 E2 | 1 E2, 1 E6 | 0 |
| lo4 | 8 | 6 | 2 E2 | 0 | 0 |

Ở `lo3`, tôi ghi E2 cho Cyclist `s03f45:p5` vì đáy box cao hơn mặt đất 0,89 m. Box Car `s03f45:p6` chỉ có 2 điểm ở cự ly 27,4 m nên tôi ghi E6, nghi box ma. Mỗi mã lỗi chính xuất hiện một lần trong 13 box. Ở `lo4`, cả hai lỗi còn lại đều nhẹ. Hai lô đã hết cảnh báo lỗi cả lô sau sửa và đạt điều kiện **Release** theo luật QC của nhóm. [Mẫu QC](../../ket-qua/qc.csv) · [Quyết định của nhóm](../../ket-qua/decision.md)

## Exit ticket

1. **Lỗi cả lô của lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.**
   - Lỗi một box là sai sót cục bộ, không lặp theo quy luật chung giữa các box khác trong cùng class/lô (ví dụ 1 box ma `E6` ở $45\text{ m}$). Lỗi cả lô là sai lệch đồng bộ trên diện rộng (toàn bộ một class hoặc toàn bộ lô) theo cùng một phép biến đổi hình học, vượt hẳn mức nhiễu nền của các lô còn lại.
   - Ví dụ: mã **`L-XY`** ở **`lo1`** — khi dịch đồng đều toàn lô theo `(-0.39, +0.34)`, tổng số điểm LiDAR nằm trong box `Car` tăng **`+45,0%`** (`24.158 → 35.620` điểm) và `Cyclist` tăng **`+72,2%`** (`4.819 → 8.480` điểm), trong khi các lô sạch chỉ thay đổi `< 1%`. Người khác có thể chạy `batch_checks.py` hoặc kiểm tra `s04f15:p1` (`894 → 2.779` điểm) để xác minh.

2. **Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.**
   - Giữ phép sửa khi chỉ số mục tiêu của `batch_report_sau_sua.json` trở về mức bình thường (hết cờ `L-*`), tổng cờ box giảm, không làm xấu các chỉ số khác và được xác nhận trực quan trên ít nhất 2 box mới (ngoài các box đã soi ở Vòng 2). Hoàn tác ngay nếu chỉ số sau sửa tệ hơn bản gốc hoặc box xác minh bị lệch ngược.
   - Ví dụ ở `lo4` (`L-SIZE` trên `Car`) sau khi áp dụng `--scale-l 1.176 --scale-w 1.176 --scale-h 1.176 --keep-base`: trung vị kích thước `Car` tăng từ **`[3,54, 1,49, 1,27] m` lên `[4,16, 1,75, 1,50] m`** và tỉ lệ lọt Bảng 4.3 tăng từ **`0,0%` lên `64,4%`** (hết cờ `L-SIZE`, giữ nguyên đáy `-1,70 m`); xác minh Vòng 3 trên 2 box khác (`s04f07:p2` và `s04f27:p9`) thấy box ôm sát thân xe trên LiDAR.

3. **Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?**
   - Nhóm xem hết toàn bộ 7 box đủ điều kiện, chọn quyết định **`Hold`** (và giữ `Hold` đến khi nộp bài), ghi `root_cause` hợp lệ và bổ sung trường **`"qc_shortfall"`** (nêu rõ chỉ còn 7 box trong bán kính 50 m sau sửa) vào **`ket-qua/diagnosis.json`**, đồng thời ghi giải thích trong `ket-qua/decision.md`. Nhóm bù mẫu từ lô khác để đủ 60 box nếu có thể. Nếu cả sáu lô cộng lại vẫn thiếu, nhóm xem hết và ghi số thực tế trong `decision.md`.
