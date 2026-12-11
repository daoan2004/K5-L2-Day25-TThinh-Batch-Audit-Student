# Pre-label có tiết kiệm công không · Nhóm TThinh

Frame Day 24 đã đo: `s04f20` · bản CSV sau khi sửa: `local/t1_final.csv` (đối chiếu với bản Day 24 v1 `local/day24_v1.csv` từ `ket-qua/snapshots/r2_L1_K2.csv`) · lệnh: `python scripts/prelabel.py cost local/t1_pre.csv local/day24_v1.csv --frame s04f20`

| So sánh | Giữ nguyên | Sửa | Xóa | Thêm | Công sửa (0,3·xóa + 1·thêm + 0,5·sửa) |
| --- | ---: | ---: | ---: | ---: | ---: |
| pre-label → bản bạn sửa (10 box đầu `p1`–`p10`) | 23 | 1 | 0 | 0 | 0,5 |
| pre-label → Day 24 v1 (toàn frame 24 box) | 18 | 6 | 0 | 0 | 3,0 |
| bản bạn sửa → Day 24 v1 | 19 | 5 | 0 | 0 | 2,5 |

*(Ghi chú: trong 10 box đầu `p1`–`p10`, `p7` lệch $dz = -0,243\text{ m}$ và `p10` lệch $dz = +0,580\text{ m}$; theo ngưỡng tâm 3D $> 0,3\text{ m}$ của `prelabel.py cost`, `p10` tính là 1 box sửa. Trên toàn frame 24 box của `s04f20`, có 6 box vượt ngưỡng $> 0,3\text{ m}$ cần sửa so với Day 24 v1).*

Vẽ mới toàn bộ tốn $1 \times 24 = 24,0$ công. Sửa pre-label (so với bản Day 24 v1) chỉ tốn $3,0$ công, tiết kiệm được: **$21,0$ công ($87,5\%$)**.

Một lỗi `checks.py` bắt được: **`E2` (`R_DAY`) trên 10 box** (ví dụ `p10` lệch $dz = +0,580\text{ m}$, `p13` lệch $dz = +1,064\text{ m}$) và **`E3` (`R_SIZE`) trên `p14`** · Một lỗi nó bỏ sót: **lỗi ngược đầu $180^\circ$ (`E1`) ở xe đỗ xa và vật bị model bỏ sót (`E5`)**, vì các quy tắc hình học chỉ dựa trên LiDAR không phân biệt được đầu/đuôi xe và không biết vật chưa được vẽ box.

## 3 box tôi tin

| Frame | box_id | Class | pp_score | Vì sao tin |
| --- | --- | --- | ---: | --- |
| s04f20 | p1 | Car | 0,948 | Điểm tin cậy rất cao, cự ly gần ($18,2\text{ m}$), 0 cờ từ `checks.py`, khớp hoàn toàn với bản Day 24 v1 ($\Delta z = 0$, $\Delta l = \Delta w = 0$, $\Delta\text{yaw} = 0^\circ$) |
| s04f20 | p3 | Car | 0,936 | Rất gần xe thu dữ liệu ($6,2\text{ m}$), mật độ điểm LiDAR dày, kích thước và đáy box chuẩn, không cần chỉnh sửa so với Day 24 v1 |
| s04f20 | p6 | Car | 0,923 | Cự ly gần ($7,7\text{ m}$), không dính cờ `R_DAY`/`R_SIZE`, tọa độ và hướng giữ nguyên 100% ở bản Day 24 v1 |

## 3 box tôi không tin

| Frame | box_id | Class | pp_score | Vì sao không tin |
| --- | --- | --- | ---: | --- |
| s04f20 | p13 | Car | 0,860 | Dính cờ `E2 (R_DAY)` rất nặng, thực tế phải chỉnh độ cao $dz = +1,064\text{ m}$ ở bản Day 24 v1 dù `pp_score` vẫn cao ($0,860$) |
| s04f20 | p14 | Car | 0,854 | Dính đồng thời 2 cờ `E2 (R_DAY)` và `E3 (R_SIZE)`, phải chỉnh $dz = +0,232\text{ m}$ |
| s04f20 | p23 | Car | 0,511 | Điểm tin cậy thấp ($0,511$), cự ly xa ($39,1\text{ m}$), dính cờ `E2 (R_DAY)` và lệch độ cao $dz = -0,465\text{ m}$ so với mặt đất |

Tôi tin model ở **class `Car` trong phạm vi gần ($\le 20\text{ m}$), có `pp_score` $\ge 0,90$ và không dính cờ `R_DAY`/`R_SIZE`** vì 8/10 box đầu (`p1`–`p6`, `p8`, `p9`) khớp hoàn toàn với Day 24 v1 mà không cần sửa, giúp tiết kiệm $87,5\%$ công gán nhãn so với vẽ từ đầu; ngược lại vẫn phải kiểm tra kỹ độ cao đáy (`E2`) và các box ở xa ($> 25\text{ m}$) hoặc `pp_score` thấp ($< 0,75$).
