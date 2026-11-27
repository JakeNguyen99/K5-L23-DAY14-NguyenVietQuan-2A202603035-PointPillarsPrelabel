# Báo cáo Day 14 — Nguyễn Việt Quân — 2A202603035


- Mã học viên dùng với `--student`: `035`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: score_thr = 0.4 và min_points = 5.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Ảnh BEV tập A xuất hiện nhiều box thừa, những box thừa thường hay vẽ vào những vật khác không liên quan và có ngưỡng score thấp, 
việc tăng score_thr và min_points sẽ giúp loại bỏ số box thừa nhưng phải tăng ở mức vừa phải để tránh mất box thật.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 56 | 5 | 2 | 22.8 |
| `best_config.json` | 13 | 9 | 1 | 13.4 |

- Tham số đã đổi trong `best_config.json`: score_thr: 0.1 -> 0.5 (giữ min_points: 0).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```text
  s03f48: cấu hình chọn {'score_thr': '0.3', 'min_points': '10'} → 9.7 (tốt nhất có thể 4.0)
  s04f55: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 1.5 (tốt nhất có thể 1.3)
  s05f13: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 7.9 (tốt nhất có thể 6.4)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn nó: Chưa hoàn toàn ổn định trên từng frame (s03f48 giảm mạnh 11.8 → 4.0, s04f55 giảm 4.6 → 1.5, nhưng s05f13 tăng nhẹ 6.4 → 7.9 và leave-one-out khi bỏ s03f48 chọn score_thr=0.3, min_points=10). Chọn score_thr=0.5, min_points=0 vì tổng chi phí trên tập A thấp nhất (13.4 so với 22.8), giảm mạnh số box thừa (56 → 13), và trùng với lựa chọn tối ưu ở 2/3 lượt leave-one-out; giữ min_points=0 vì tại score_thr=0.5 cả min_points 0/5/10 cho cùng chi phí 13.4.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_035/compare/s03f48.jpg)

- `scripts/pp_compare.py` báo giảm 41% công sửa trên tập A (22.8 → 13.4).
- Dự đoán ở mục 1 đúng hướng nhưng chưa đạt mức tối ưu nhất:
  - Tập A thực tế thừa rất nhiều box (56 box cần xóa so với chỉ 5 box cần thêm ở cấu hình gốc), nên dự đoán tăng ngưỡng lên score_thr = 0.4, min_points = 5 đã giảm mạnh chi phí từ 22.8 xuống 14.1 (22 xóa, 7 thêm, 1 sửa).
  - Lệch nhẹ so với `best_config.json`: Kết quả sweep tốt nhất là score_thr = 0.5, min_points = 0 (13.4 chi phí: 13 xóa, 9 thêm, 1 sửa). Nâng từ 0.4 lên 0.5 loại thêm được 9 box thừa trong khi chỉ sót thêm 2 box nên vẫn lời chi phí; còn tại score_thr = 0.5, min_points 0/5/10 cho cùng kết quả 13.4.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_035/frames_B.txt --config d14_035/best_config.json --gt d14_035/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 28 | 26 | 5 | 36.9 |

- Loại box tốn công sửa nhất ở tập B: Tốn công nhất là thêm mới các box bị sót (26 box, chiếm 26.0/36.9 tổng chi phí) — nhiều nhất là Pedestrian (12) và Cyclist (5) bị lọc mất do score_thr=0.5, cùng Car (5) và xe lớn Truck (3), Bus (1) mà model chưa có lớp riêng. Tiếp theo là xóa 28 box thừa (chủ yếu Car: 15, Cyclist: 11; 8.4 chi phí) và sửa 5 box (gồm đổi lớp Car → Truck: 2 và chỉnh kích thước/vị trí/hướng: 3).

## 5. Giới hạn

- **Chỉ tune trên 3 frame tập A**: Mẫu quá nhỏ nên cấu hình dễ quá khớp vào 3 frame này (như s05f13 tăng nhẹ chi phí 6.4 → 7.9, và khi áp dụng sang 12 frame tập B thì ngưỡng score_thr=0.5 làm sót nhiều Pedestrian).
- **Model KITTI khác domain dữ liệu VinFast**: Model chỉ có 3 lớp (Car, Cyclist, Pedestrian), không có Truck/Bus nên xe lớn bị nhận nhầm thành Car hoặc bỏ sót; ngoài ra mật độ điểm và góc lắp LiDAR cũng khác biệt.
- **Chi phí chỉ là công thức ước lượng**: Công thức 0.3×xóa + 1.0×thêm + 0.5×sửa chỉ phản ánh tương đối độ nặng thao tác, chưa phải thời gian sửa nhãn thực tế trên CVAT.
