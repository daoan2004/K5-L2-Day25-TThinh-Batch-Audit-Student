# Báo cáo cá nhân · Day 25 — Nguyễn Minh Triết (`2A202603279`)

- **Nhóm:** `TThinh` (`K5-L2`) · **Mã vai:** `P1`
- **Phần việc chính:** Phụ trách hướng dẫn (lập kế hoạch `audit_plan.md`, mã lỗi, luật quyết định `decision.md`, nguyên nhân gốc), đọc báo cáo script `lo1, lo2` (Vòng 1), mở box và sửa `lo5, lo6` (Vòng 2), xác minh sau sửa `lo3, lo4` (Vòng 3), và tham gia QC `lo1, lo2` (`18` box trong `qc.csv`).

## Phiếu cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu (`s04f20`) | Pre-label tiết kiệm 87,5% công (3,0 vs 24,0 công) | 18/24 box giữ nguyên, 6 box lệch độ cao `E2` | Ưu tiên kiểm độ cao đáy `E2` và box `score < 0,75` |
| Lô của tôi ở vòng 1 (`lo1, lo2`) | `lo1` lỗi `L-XY`; `lo2` sạch (`L-NONE`) | `lo1` tăng $+45\%/+72\%$ điểm khi dịch `(-0.39, +0.34)`; `lo2` có `Truck/Bus`, `score` trống | Chuyển `lo1` cho `P2` mở 3 box xác nhận lệch tâm; tránh báo nhầm `lo2` |
| Lô của tôi ở vòng 2 (`lo5, lo6`) | `lo5` sạch; `lo6` lỗi `L-Z` (+0,44 m) toàn lô | `lo6` có `Car base-g = +0,518 m`, `Cyclist +0,555 m`, 3/3 box soi lơ lửng trên mặt đường | Áp dụng `--dz -0.44` tạo `lo6_fixed.json` và chuyển `P2` xác minh |
| Lô của tôi ở vòng 3 (`lo3, lo4`) | Cả `lo3_fixed.json` và `lo4_fixed.json` đạt | `lo3` (`s01f33:p6, p23`) đã quay đúng chiều; `lo4` (`s04f07:p2, s04f27:p9`) kích thước `Car` ôm khít xe | Đưa vào rút mẫu QC độc lập T6 |
| Một cảnh báo của script mà tôi cho là nhầm | Cảnh báo `L-Z` trên `Pedestrian` của `lo5` ở bản nháp đầu | `lo5` có 10 `Pedestrian` với `base - ground = +0,494 m` do đứng trên vỉa hè, trong khi `Car`/`Cyclist` bình thường | Siết cỡ mẫu tối thiểu $n \ge 15$ và soi xác nhận `s01f18:p21` |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | `lo6 s01f43:p10` (`Car`) nhìn BEV tưởng đúng nhưng góc nhìn bên bay cao $+0,53\text{ m}$ | Nhìn từ trên xuống (BEV) không thấy lỗi độ cao `L-Z` | Luôn kiểm góc nhìn bên (side view) khi đánh giá độ cao |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu: Cần luôn kết hợp kiểm chéo 6 lô trước khi kết luận lỗi cả lô, vì thiên lệch tự nhiên của PointPillars (như `Car` hơi nhỏ) có thể làm hiểu nhầm nếu chỉ đối chiếu đơn lẻ với Bảng 4.3.

## Exit ticket

1. **Lỗi cả lô của lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.**
   - Lỗi một box (như `E2`, `E6`) xuất hiện rải rác, ngẫu nhiên ở từng đối tượng riêng lẻ (ví dụ xe ở xa bị che khuất) và có mặt ở mọi lô. Ngược lại, **lỗi cả lô** là sai lệch có hệ thống lặp lại theo cùng một quy luật (cùng chiều, cùng biên độ) trên toàn bộ một lô hoặc toàn bộ một class đủ lớn, lệch rõ so với mặt bằng chung các lô khác và thường sửa được bằng một phép biến đổi duy nhất.
   - Ví dụ: mã **`L-Z`** ở **`lo6`** — số đo `median(base - ground_z) = +0,518 m` trên `Car` ($n_{\text{ground}} = 117$, tỉ lệ cờ `E2 = 71,1%`) và `+0,555 m` trên `Cyclist` ($n_{\text{ground}} = 56$), trong khi 4 lô PointPillars còn lại chỉ ở mức `+0,049` đến `+0,143 m`. Bất kỳ ai chạy `src/batch_checks.py` hoặc mở góc nhìn bên `s01f43:p10` đều xác minh được kết luận này.

2. **Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.**
   - Chỉ **giữ** phép sửa khi đồng thời thỏa mãn: (a) chỉ số thống kê toàn lô cải thiện rõ rệt và hết cờ lỗi cả lô trong `batch_report_sau_sua.json`, (b) không phát sinh lỗi mới sang chiều/class khác, và (c) mở xác minh trực tiếp trên **ít nhất 2 box khác** (chưa dùng để ước lượng tham số) thấy khớp tốt trên LiDAR/camera. Nếu chỉ số xấu đi hoặc công sửa tăng, phải **hoàn tác** ngay.
   - Ví dụ ở `lo6` sau khi chạy `--dz -0.44`: `median(base - ground_z)` của `Car` giảm từ **`+0,518 m` xuống `+0,078 m`** (và `Cyclist` từ `+0,555 m` xuống `+0,115 m`), hết cờ `L-Z`; xác minh ở Vòng 3 trên 2 box khác là `s01f43:p11` (`+0,58 m → +0,14 m`) và `s01f43:p7` (`+0,56 m → +0,12 m`) đều chạm đúng mặt đường.

3. **Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?**
   - Vì $7 < 8$ (không đủ ngưỡng tối thiểu 8 box/lô để QC có độ tin cậy), nhóm phải xem hết cả 7 box đó, chọn quyết định **`Hold`** (giữ `Hold` cho đến lúc nộp), điền trường `root_cause` hợp lệ (ví dụ `"quy trình"`), và ghi rõ trường **`"qc_shortfall"`** trong **`ket-qua/diagnosis.json`** (ví dụ: `"qc_shortfall": "Còn 7 box trong bán kính 50 m sau sửa"`), đồng thời giải trình trong `ket-qua/decision.md`.
