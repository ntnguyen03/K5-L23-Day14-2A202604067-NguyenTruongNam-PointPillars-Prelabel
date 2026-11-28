# Báo cáo Day 14 — Nguyễn Trường Nam — 2A202604067


- Mã học viên dùng với `--student`: `2A202604067`
- `seed_tag` trong `frames_A.txt`: `393590736f`.

## 1. Dự đoán trước sweep (bước 5b)

Dự đoán: tăng `min_points` từ `0` lên `5` và giữ nguyên `score_thr` sẽ giảm công sửa trên tập A, vì bộ lọc nhắm vào 4 hộp dự đoán có dưới 5 điểm LiDAR mà mình nghi là hộp thừa.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

Ảnh so sánh sẽ được chèn sau khi chạy `pp_compare.py` trên nhãn tham chiếu A.

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202604067/frames_B.txt --config d14_2A202604067/best_config.json --gt d14_2A202604067/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Chỉ 3 frame dùng để chọn cấu hình. Một cấu hình đứng đầu trên tập A có thể không ổn định khi bỏ đi một frame hoặc khi áp dụng cho tập B.
- PointPillars dùng trọng số KITTI, với dữ liệu và trường nhìn khác VF. Trọng số chỉ nhận diện Car, Cyclist và Pedestrian. Truck và Bus được suy ra bằng luật kích thước, nên dễ nhầm với xe con lớn.
- Chi phí `0,3 × xóa + 1,0 × thêm + 0,5 × sửa` là thước đo quy ước. Hai cuboid cùng nhóm “cần sửa” có thể tốn thời gian thao tác rất khác nhau trên CVAT.
