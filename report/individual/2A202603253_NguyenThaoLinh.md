# Báo cáo Day 14 — <Nguyễn Thảo Linh> — <2A202603253>

- Mã học viên dùng với `--student`: `2A202603253`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: score_thr= 0.5 và min_ponts = 10.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Box thừa nhiều, dễ bị nhầm lẫn giữa xe và bụi cây bên đường.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc |44 |4 |2 |18.2 |
| `best_config.json` |12 |9 |2 |13.6 |

- Tham số đã đổi trong `best_config.json`: score_thr 0.1 -> 0.5
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  + s01f13: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.9 (tốt nhất có thể 3.9)
  + s03f04: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.6 (tốt nhất có thể 3.5)
  + s05f19: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 6.5 (tốt nhất có thể 5.1)
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó.
    + Cấu hình ổn định trên từng frame. 
    + Vì tổng chi phí trên cả tập A giảm từ 18.2 xuống 13.6

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603253/compare/s01f13.jpg)

- `scripts/pp_compare.py` báo giảm 25% công sửa trên tập A.
- Dự đoán ở mục 1 đúng,
- Giải thích bằng số box xóa/thêm/sửa:
    + Xóa: 44 → 12, tức giảm 32 box.
    + Thêm: 4 → 9, tức tăng 5 box bị sót.
    + Sửa: 2 → 2, không đổi.
    + Chi phí: 18.2 → 13.6, giảm 4.6 (khoảng 25.3%).

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
|28 |26 |1 |34.9 |

- Loại box tốn công sửa nhất ở tập B: Cyclist và Pedestrian

## 5. Giới hạn
- Khác biệt giữa dữ liệu: model không được huấn luyện trực tiếp cho Truck/Bus; việc suy ra lớp xe lớn bằng kích thước có thể nhầm hoặc bỏ sót. Dữ liệu cảm biến và phân bố điểm của VF cũng có thể khác dữ liệu huấn luyện.
- Cần người kiểm tra: vật thể bị che hoặc có ít điểm LiDAR dễ khó phân loại và căn hộp, pre-label không thay thế việc rà nhãn thủ công.