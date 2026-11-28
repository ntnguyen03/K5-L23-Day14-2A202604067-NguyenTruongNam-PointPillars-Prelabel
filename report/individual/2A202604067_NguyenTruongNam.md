# Báo cáo Day 14 — Nguyễn Trường Nam — 2A202604067


- Mã học viên dùng với `--student`: `2A202604067`
- `seed_tag` trong `frames_A.txt`: `393590736f`.

## 1. Dự đoán trước sweep (bước 5b)

Dự đoán: tăng `min_points` từ `0` lên `5` và giữ nguyên `score_thr` sẽ giảm công sửa trên tập A, vì bộ lọc nhắm vào 4 hộp dự đoán có dưới 5 điểm LiDAR mà mình nghi là hộp thừa.

## 2. Tập A: nhãn đã lưu và kết quả sweep

`ref_A.json` được xuất từ nhãn đã Save trên CVAT job #27. Ba frame `s02f40`, `s04f13` và `s05f36` lần lượt có 34, 28 và 34 hộp. So với pre-label, bản lưu có một thay đổi hình học ở Car `pp_id=13` trên `s02f40`.

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc (`score_thr=0.1`, `min_points=0`) | 0 | 0 | 1 | 0,5 |
| `best_config.json` | 0 | 0 | 1 | 0,5 |
| Dự đoán 5b (`score_thr=0.1`, `min_points=5`) | 0 | 4 | 1 | 4,5 |

Sweep thử 15 cấu hình. `score_thr=0.1` và `0.2` cùng đạt chi phí thấp nhất khi `min_points=0`. Script chọn `score_thr=0.1`, `min_points=0`, trùng cấu hình gốc.

| Frame giữ lại để đánh giá leave-one-out | Cấu hình chọn trên hai frame kia | Chi phí trên frame giữ lại |
|---|---|---:|
| `s02f40` | `score_thr=0.1`, `min_points=0` | 0,5 |
| `s04f13` | `score_thr=0.1`, `min_points=0` | 0,0 |
| `s05f36` | `score_thr=0.1`, `min_points=0` | 0,0 |

Cả ba lượt chọn cùng một cấu hình trong tập A. Bản tham chiếu vẫn giữ phần lớn hộp PointPillars, nên phép đo ưu tiên các cấu hình giữ lại nhiều hộp gốc. Cần nhãn đã rà ở tập B để đánh giá chi phí ngoài tập A.

## 3. Trước/sau

![So sánh cấu hình trên s02f40](../../d14_2A202604067/compare/s02f40.jpg)

Cấu hình được chọn giữ nguyên chi phí **0,5**, tức giảm **0%** so với cấu hình gốc. Dự đoán ở mục 5b không khớp với bản tham chiếu A. Khi tăng `min_points` từ `0` lên `5`, bốn hộp bị lọc đều có hộp tương ứng trong bản tham chiếu. Vì vậy số hộp cần thêm tăng từ 0 lên 4, còn số hộp cần xóa và sửa giữ nguyên. Chi phí tăng từ **0,5** lên **4,5**.

## 4. Tập B

`ref_B.json` lấy từ bản annotation đã Save của CVAT job #28. File có đủ **12 frame** theo `frames_B.txt`, với **396 cuboid**. Đo lại bằng `pp_prelabel.py` với `best_config.json` và `ref_B.json` cho kết quả sau.

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 0 | 0 | 0 | 0,0 |

Bản lưu B giữ nguyên số lượng, lớp và hình học của các hộp pre-label trong sai số làm tròn khi xuất. Do đó cả 396 hộp đều ghép được và không có lớp nào ghi nhận công sửa theo thước đo của lab. Kết quả 0,0 chỉ thể hiện mức chênh lệch giữa hai bản nhãn. Chất lượng phát hiện, nhất là vật bị bỏ sót và các trường hợp có cờ kích thước, cần được đánh giá bằng đối chiếu ảnh camera và điểm LiDAR.

## 5. Giới hạn

- Chỉ 3 frame dùng để chọn cấu hình. Một cấu hình đứng đầu trên tập A có thể không ổn định khi bỏ đi một frame hoặc khi áp dụng cho tập B.
- PointPillars dùng trọng số KITTI, với dữ liệu và trường nhìn khác VF. Trọng số chỉ nhận diện Car, Cyclist và Pedestrian. Truck và Bus được suy ra bằng luật kích thước, nên dễ nhầm với xe con lớn.
- Chi phí `0,3 × xóa + 1,0 × thêm + 0,5 × sửa` là thước đo quy ước. Hai cuboid cùng nhóm “cần sửa” có thể tốn thời gian thao tác rất khác nhau trên CVAT.
