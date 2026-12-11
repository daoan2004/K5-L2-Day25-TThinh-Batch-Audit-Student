# TK-5 · Thiên lệch kích thước Car hơi nhỏ và box thưa điểm ở 30–50 m trên PointPillars

- **Mã:** TK-5
- **Batch:** lo1, lo3, lo5, lo6 (lỗi hệ thống của model trên nhiều lô)
- **Mức:** chinh (đáng kể)
- **Trạng thái:** mở
- **Kiểu:** E3 / E6
- **Hiện tượng:** Trên tất cả các lô do PointPillars sinh ra (`lo1`, `lo3`, `lo5`, `lo6`), trung vị kích thước `Car` chỉ khoảng $4,02\text{–}4,12 \times 1,72\text{–}1,74 \times 1,49\text{–}1,50\text{ m}$ (nhỏ hơn chuẩn VF $4,42 \times 1,80 \times 1,55\text{ m}$ và làm $31\%\text{–}47\%$ box `Car` trượt nhẹ dưới cận dưới Bảng 4.3), đồng thời ở cự ly $30\text{–}50\text{ m}$ xuất hiện các box ít hơn 5 điểm LiDAR (`E6`: $6\%\text{–}8\%$ trên `Car`).
- **Bằng chứng:** `ket-qua/batch_report.json` (`lo1 Car [4.04, 1.73, 1.49]`, `lo3 Car [4.02, 1.74, 1.50]`, `lo5 Car [4.12, 1.74, 1.50]`, `lo6 Car [3.99, 1.72, 1.50]`, đối chiếu với `lo2 Car [4.39, 1.83, 1.56]`); bảng thống kê khoảng cách trong `ket-qua/model_defect_report.md` và `ket-qua/flags.csv`.
- **Ví dụ:** `lo3 s01f33` và `lo5 s01f18` (nhiều `Car` có `w ≈ 1,65–1,69 m` trượt nhẹ ngưỡng `1,70 m`, và các box xa $> 35\text{ m}$ dính cờ `E6` do $< 5$ điểm).
- **Tác động:** Không làm hỏng lô riêng lẻ (do xuất hiện đồng đều ở mọi lô cùng model, nên vẫn Release sau khi xử lý lỗi cả lô), nhưng làm tăng công tinh chỉnh kích thước và lọc box ma ở giai đoạn hậu kiểm.
- **Đề nghị:** Đội model hiệu chỉnh lại anchor size của `Car` theo phân bố xe thực tế của tập VF ($4,42 \times 1,80 \times 1,55\text{ m}$) và tăng ngưỡng lọc `score` theo khoảng cách $> 35\text{ m}$ để giảm box ma `E6`.
- **Đã làm:** Ghi nhận là lỗi nền của model trong `model_defect_report.md`; không tự ý co giãn các lô sạch (`lo5`) để tránh làm lệch nhóm xe nhỏ.
