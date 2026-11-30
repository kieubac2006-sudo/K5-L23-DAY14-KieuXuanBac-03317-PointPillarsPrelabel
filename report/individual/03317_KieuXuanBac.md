# Báo cáo Day 14 — Kiều Xuân Bắc — 03317

- Mã học viên dùng với `--student`: `03317`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (tăng từ `0.1` lên khoảng `0.3`–`0.4`) kết hợp với `min_points` (tăng từ `0` lên `5`–`10`).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Quan sát 3 ảnh BEV trong `d14_03317/png_A/`, cấu hình mặc định (`score_thr=0.1`, `min_points=0`) sinh ra rất nhiều **box thừa (false positive)** có độ tin cậy thấp hoặc rất ít điểm LiDAR nằm rải rác ở lề đường, bụi cây và vật thể nền. Bên cạnh đó, mô hình cũng bị **sót box (false negative)** ở các vật thể nhỏ như người đi bộ/xe máy do khác biệt miền dữ liệu giữa KITTI và VinFast LiDAR, nhưng việc giữ ngưỡng lọc quá thấp không giúp nhận diện đúng các đối tượng này mà chỉ làm tăng mạnh lượng box nhiễu phải xóa thủ công trên CVAT. Vì vậy, nâng `score_thr` và `min_points` sẽ loại bỏ phần lớn box ảo và giảm đáng kể công xóa hộp.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 30 | 18 | 9 | 31.5 |
| `best_config.json` | 22 | 18 | 9 | 29.1 |

- Tham số đã đổi trong `best_config.json`: `score_thr` từ `0.1` lên `0.3` và `min_points` từ `0` lên `10`.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```text
  Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
  s01f24: cấu hình chọn {'score_thr': '0.3', 'min_points': '10'} → 18.2 (tốt nhất có thể 17.5)
  s03f03: cấu hình chọn {'score_thr': '0.3', 'min_points': '10'} → 3.7 (tốt nhất có thể 3.7)
  s05f16: cấu hình chọn {'score_thr': '0.3', 'min_points': '10'} → 7.2 (tốt nhất có thể 7.2)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình `(score_thr=0.3, min_points=10)` rất ổn định khi cả 3 lần chạy leave-one-out đều hội tụ về cùng một bộ tham số này. Trên 2 frame `s03f03` (`3.7`) và `s05f16` (`7.2`), nó đạt đúng mức chi phí thấp nhất có thể; còn trên `s01f24` đạt `18.2` (chỉ chênh `0.7` so với mức `17.5` của `score_thr=0.4`, nhưng tránh được việc nâng ngưỡng quá cao làm rơi mất hộp đúng ở các frame còn lại). Tôi chọn cấu hình này vì nó loại bỏ được 8 hộp nhiễu mà không làm tăng số hộp phải thêm mới (`18`).

## 3. Trước/sau (bước 8)

![so sánh](../../d14_03317/compare/s01f24.jpg)

- `scripts/pp_compare.py` báo giảm **8%** công sửa so với cấu hình gốc trên tập A (tổng chi phí giảm từ `31.5` xuống `29.1`).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán ở mục 1 **đúng hướng**. Việc nâng `score_thr` từ `0.1` lên `0.3` và `min_points` từ `0` lên `10` giúp giảm số hộp cần **xóa** từ `30` xuống `22` (loại bỏ 8 hộp nhiễu có độ tin cậy thấp hoặc ít điểm LiDAR), trong khi số hộp cần **thêm** (`18`) và **sửa** (`9`) không bị tăng lên. Mức giảm đạt 8% do tập A vẫn còn một số hộp nhiễu có `score ≥ 0.3` và phần lớn chi phí đến từ 18 hộp bị mô hình bỏ sót (trọng số `1.0`/hộp).

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_03317/frames_B.txt --config d14_03317/best_config.json --gt d14_03317/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 117 | 5 | 1 | 40.6 |

- Loại box tốn công sửa nhất ở tập B: Các hộp dự đoán thừa (**xóa 117 hộp**, chiếm `35.1 / 40.6` điểm chi phí), chủ yếu là các cụm điểm nhiễu ven đường bị mô hình nhận nhầm thành `Cyclist` và `Car` (nhiều nhất ở các frame `s01f30`, `s02f41`, `s05f02`). Ngược lại, tỷ lệ bắt đúng đối tượng thật rất cao (`185 / 190` GT khớp), chỉ cần vẽ thêm `5` hộp bị sót và sửa `1` hộp.

## 5. Giới hạn

- **Tập tinh chỉnh nhỏ (chỉ 3 frame ở tập A):** Bộ tham số tối ưu trên 3 frame tập A chưa bao quát hết mật độ vật thể và nhiễu của 12 frame tập B, dẫn đến tập B vẫn phát sinh 117 hộp thừa cần xóa.
- **Chênh lệch miền dữ liệu (Domain Gap) KITTI → VF:** Mô hình được huấn luyện trên LiDAR 64 tia của KITTI (chỉ quét góc phía trước, không có nhãn `Truck`/`Bus` mà phải đổi lớp bằng luật kích thước hậu xử lý), nên dễ sinh dự đoán nhầm sang lớp `Cyclist`/`Car` trên dữ liệu VinFast.
- **Công thức chi phí chưa phản ánh đầy đủ thời gian thao tác thực tế:** Công thức `0.3·xóa + 1.0·thêm + 0.5·sửa` gán trọng số cố định, trong khi thực tế trên CVAT việc căn chỉnh góc xoay (`yaw`) và hạ đáy hộp chạm mặt đất của một hộp sai thường tốn thời gian hơn việc xóa một hộp nhiễu.