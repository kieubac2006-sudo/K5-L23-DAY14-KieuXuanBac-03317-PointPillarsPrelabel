# Báo cáo Day 14 — Kiều Xuân Bắc — 03317

- Mã học viên dùng với `--student`: `03317`
- `seed_tag` trong `frames_A.txt`: `<dán_giá_trị_seed_tag_từ_frames_A.txt>`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (tăng từ `0.1` lên khoảng `0.3`–`0.4`) kết hợp với `min_points` (tăng từ `0` lên `5`–`10`).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Quan sát 3 ảnh BEV trong `d14_03317/png_A/`, cấu hình mặc định (`score_thr=0.1`, `min_points=0`) sinh ra rất nhiều **box thừa (false positive)** có độ tin cậy thấp hoặc rất ít điểm LiDAR nằm rải rác ở lề đường, bụi cây và vật thể nền. Bên cạnh đó, mô hình cũng bị **sót box (false negative)** ở các vật thể nhỏ như người đi bộ/xe máy do khác biệt miền dữ liệu giữa KITTI và VinFast LiDAR, nhưng việc giữ ngưỡng lọc quá thấp không giúp nhận diện đúng các đối tượng này mà chỉ làm tăng mạnh lượng box nhiễu phải xóa thủ công trên CVAT. Vì vậy, nâng `score_thr` và `min_points` sẽ loại bỏ phần lớn box ảo và giảm đáng kể công xóa hộp.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_<ID>/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
