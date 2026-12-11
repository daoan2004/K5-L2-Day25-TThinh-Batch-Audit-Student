# Báo cáo lỗi model · Nhóm TThinh

## 1. Tóm tắt

Trong 6 lô pre-label 3D (`lo1`–`lo6`, tổng 1.070 box trong bán kính 50 m), nhóm phát hiện **4 lô mắc lỗi cả lô** và **2 lô sạch (`lo2`, `lo5`)**:
- **`lo1` (`L-XY`):** toàn bộ 220 box (mọi class) bị dịch ngang đồng loạt $(\Delta x \approx +0,39\text{ m}, \Delta y \approx -0,34\text{ m})$ so với cụm điểm LiDAR; đã sửa bằng `--dx -0.39 --dy 0.34` (`lo1_fixed.json`), giúp điểm LiDAR trong box tăng $+45,0\%$ (`Car`) và $+72,2\%$ (`Cyclist`).
- **`lo3` (`L-YAW`):** toàn bộ 38 box `Cyclist` bị quay ngược hướng $180^\circ$ ($70,0\%$ cặp cùng trục ngược hướng với `Car` gần nhất trong $8\text{ m}$); đã sửa bằng `--class Cyclist --dyaw 3.14159265` (`lo3_fixed.json`).
- **`lo4` (`L-SIZE`):** toàn bộ 135 box `Car` bị thu nhỏ khoảng $0,85\times$ (trung vị $3,54 \times 1,49 \times 1,27\text{ m}$, $0,0\%$ lọt Bảng 4.3); đã sửa bằng `--class Car --scale-l 1.176 --scale-w 1.176 --scale-h 1.176 --keep-base` (`lo4_fixed.json`).
- **`lo6` (`L-Z`):** toàn bộ 192 box (mọi class) bay cao hơn mặt đường $\approx +0,44\text{ m}$ (`Car` $+0,518\text{ m}$, `Cyclist` $+0,555\text{ m}$, tỉ lệ cờ `E2` lên tới $71,1\%$); đã sửa bằng `--dz -0.44` (`lo6_fixed.json`).

Sau khi sửa, tổng số cờ box giảm từ **516 xuống 392** và **0/6 lô** còn cảnh báo lỗi cả lô trong `batch_report_sau_sua.json`. Ngoài lỗi cả lô, model PointPillars trên các lô `lo1, lo3, lo5, lo6` còn có thiên lệch tự nhiên: dự đoán `Car` hơi nhỏ hơn chuẩn VF ($4,04 \times 1,73 \times 1,50\text{ m}$ so với $4,42 \times 1,80 \times 1,55\text{ m}$) và xuất hiện box thưa điểm/box ma (`E6`) ở cự ly $30\text{–}50\text{ m}$.

## 2. Lỗi theo class × khoảng cách × batch

Số liệu trong bảng là **số box dính ít nhất 1 cờ (`E2`/`E3`/`E6`) / tổng số box** trong từng khoảng cách ngang (trước sửa, từ `ket-qua/flags.csv` và `data/lo*/prelabel.json`):

| Batch | Class | < 15 m | 15–30 m | 30–50 m | Nguồn số |
| --- | --- | ---: | ---: | ---: | --- |
| lo1 | Car | 10/29 | 22/55 | 24/57 | `flags.csv` |
| lo1 | Cyclist | 7/9 | 23/35 | 8/25 | `flags.csv` |
| lo1 | Pedestrian | 0/1 | 2/3 | 4/5 | `flags.csv` |
| lo2 | Car | 1/17 | 3/17 | 4/27 | `flags.csv` |
| lo2 | Cyclist | 0/3 | 5/16 | 4/11 | `flags.csv` |
| lo2 | Pedestrian | 1/3 | 0/5 | 1/5 | `flags.csv` |
| lo2 | Truck | 0/3 | 1/3 | 0/2 | `flags.csv` |
| lo2 | Bus | 0/0 | 0/0 | 1/2 | `flags.csv` |
| lo3 | Car | 4/31 | 6/43 | 23/64 | `flags.csv` |
| lo3 | Cyclist | 4/9 | 5/15 | 6/14 | `flags.csv` |
| lo3 | Pedestrian | 0/0 | 1/3 | 2/4 | `flags.csv` |
| lo4 | Car | 17/28 | 24/51 | 24/56 | `flags.csv` |
| lo4 | Cyclist | 3/4 | 10/16 | 1/10 | `flags.csv` |
| lo4 | Pedestrian | 0/0 | 0/2 | 2/3 | `flags.csv` |
| lo5 | Car | 8/29 | 17/36 | 16/58 | `flags.csv` |
| lo5 | Cyclist | 3/4 | 9/24 | 6/21 | `flags.csv` |
| lo5 | Pedestrian | 2/2 | 3/6 | 2/2 | `flags.csv` |
| lo6 | Car | 29/32 | 32/51 | 32/45 | `flags.csv` |
| lo6 | Cyclist | 9/9 | 25/31 | 6/19 | `flags.csv` |
| lo6 | Pedestrian | 0/0 | 2/3 | 2/2 | `flags.csv` |

**Nhận xét theo khoảng cách:** Ở các lô sạch (`lo2`, `lo5`) và `lo3`, tỉ lệ cờ tăng rõ khi ra xa $30\text{–}50\text{ m}$ (ví dụ `lo3 Car` tăng từ $4/31 = 12,9\%$ ở $<15\text{ m}$ lên $23/64 = 35,9\%$ ở $30\text{–}50\text{ m}$) do điểm LiDAR thưa dần. Ngược lại, ở lô hỏng cả lô như `lo6` (`L-Z`) và `lo4` (`L-SIZE`), tỉ lệ lỗi cao vọt ngay cả ở cự ly gần $<15\text{ m}$ (`lo6 Car`: $29/32 = 90,6\%$; `lo4 Car`: $17/28 = 60,7\%$).

## 3. Nguyên nhân gốc

| Batch | Nguyên nhân (nhãn / model / cảm biến / quy trình) | Bằng chứng |
| --- | --- | --- |
| lo1 | `cảm biến` (hoặc `quy trình` đổi hệ trục) | Dịch ngang đồng nhất $(\Delta x \approx +0,39\text{ m}, \Delta y \approx -0,34\text{ m})$ trên **mọi class** (`Car`, `Cyclist`, `Pedestrian`), điển hình cho sai lệch extrinsic/offset tọa độ LiDAR → xuất nhãn. |
| lo2 | Không có lỗi cả lô (`L-NONE`) | Nguồn nhãn khác (`pp_score` trống, có `Truck`/`Bus`, `Car` $4,39\times 1,83\times 1,56\text{ m}$); không có chỉ số nào vượt ngưỡng, 5/5 box soi ở T4 đều `OK`. |
| lo3 | `quy trình` (hoặc `model` hậu xử lý góc yaw) | Chỉ ảnh hưởng riêng class `Cyclist` ($n=38$), trục PCA chính xác ($4,6^\circ$) nhưng quay ngược đúng $180^\circ$ ($+\pi\text{ rad}$), trong khi `Car` đúng hướng — dấu hiệu sai quy ước dấu/góc yaw theo class khi chuyển đổi định dạng. |
| lo4 | `model` (hoặc `quy trình` anchor/scale class) | Chỉ ảnh hưởng riêng class `Car` ($n=135$), thu nhỏ đều $\approx 0,85\times$ cả 3 chiều trong khi giữ nguyên đáy box (`base - ground = +0,091 m`) và `Cyclist` hoàn toàn bình thường. |
| lo5 | Không có lỗi cả lô (`L-NONE`) | PointPillars chuẩn, các chỉ số nền bình thường; `Pedestrian` ($n=10$) có `base - ground` cao hơn do đứng trên vỉa hè, không phải lỗi cả lô. |
| lo6 | `cảm biến` (sai độ cao gắn LiDAR / mặt đất) | Toàn bộ **mọi class** (`Car`, `Cyclist`, `Pedestrian`) đều bay cao đồng loạt $\approx +0,44\text{ m}$ so với mặt đường cục bộ (`ground_z`), đặc trưng của sai lệch chiều cao cảm biến `z_sensor` hoặc bước hiệu chuẩn mặt đất. |

## 4. So với Day 24

Đối chiếu trực tiếp với hai điểm yếu lớn nhất của nhóm ở Day 24 (`ket-qua/gold_report.md` và `ket-qua/decision.md` Day 24):
1. **Lỗi độ cao đáy (`E2` / `R_DAY`) vẫn là điểm yếu chủ đạo:** Ở Day 24, `R_DAY` chiếm tỉ trọng lớn nhất trong 115 cờ hình học Vòng 1 (và ngay ở T1 Day 25 trên `s04f20`, `checks.py` bắt tới 10/11 cờ là `E2`). Sang Day 25, lỗi độ cao không chỉ xuất hiện rải rác ở các lô sạch (`lo5 Car`: $29,3\%$) mà còn bị khuếch đại thành lỗi cả lô ở `lo6` (`E2 = 71,1%` trên `Car`).
2. **Kiểm định thuần LiDAR/PCA bỏ sót ngược đầu $180^\circ$ (`E1`) và vật bị sót (`E5`):** Ở Day 24, nhóm rút ra bài học rằng `R_YAW_PCA` đối xứng $180^\circ$ nên không tự phát hiện được xe ngược đầu. Sang Day 25, đúng điểm yếu này lặp lại ở `lo3` (`Cyclist` bị đảo $180^\circ$ nhưng sai số PCA chỉ $4,6^\circ$!). Nhóm đã khắc phục bằng cách bổ sung quy tắc so hướng `Cyclist` với `Car` lân cận trong `batch_rule_yaw` kết hợp bắt buộc xác minh ảnh camera trên CVAT.
3. **Khác biệt giữa lỗi người gán (Day 24) và lỗi model/pipeline (Day 25):** Lỗi người gán ở Day 24 thường lẻ tẻ theo từng box hoặc khác nhau giữa các người gán; ngược lại lỗi ở Day 25 mang tính **hệ thống theo cả lô/cả class**, có thể phát hiện bằng thống kê trung vị và sửa hàng loạt bằng một phép biến đổi duy nhất.

## 5. Chưa xem

- **Các box ngoài bán kính $50\text{ m}$:** Bị loại theo quy chuẩn đánh giá (`MAX_RANGE = 50 m`), chưa kiểm tra chất lượng ở vùng $> 50\text{ m}$.
- **Class cỡ mẫu cực nhỏ (`Bus` $n=2$ trong $50\text{ m}$ ở `lo2`, `Pedestrian` $n=5$ ở `lo4` và `lo6`):** Không đủ mẫu ($n < 15$) để kết luận thống kê theo lô, chỉ soi rải rác qua T4 và QC T6.
- **Tỉ lệ bỏ sót vật thật (`E5`) toàn diện trên cả 36 frame:** Vì ngân sách soi T4 giới hạn 40 box, nhóm chỉ kiểm tra các box có sẵn và khu vực lân cận thay vì quét `E5` toàn bộ 36 frame.
