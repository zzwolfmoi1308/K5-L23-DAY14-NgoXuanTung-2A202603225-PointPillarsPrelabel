# Báo cáo Day 14 — Ngô Xuân Tùng — 2A202603225

- Mã học viên dùng với `--student`: `225`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (tăng lên khoảng `0.3–0.4`); còn `min_points` dự đoán ít hiệu quả hơn.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Khi quan sát ảnh BEV tập A và đối chiếu lúc sửa trên CVAT, tôi thấy **box thừa nhiều hơn hẳn box sót** (tổng 90 box pre-label gốc nhưng chỉ còn 24 box tham chiếu: `s02f46` 41→6, `s04f53` 15→10, `s05f36` 34→8). Cụ thể: (1) cả 3 frame đều có 1 box Car nằm ngay tâm LiDAR đè lên mũi tên ego (chính xe mình) nên phải xóa; (2) box thừa tập trung nhiều ở hàng cây, bồn hoa, tường rào xanh ven đường do model KITTI hay nhận nhầm thành Car và Cyclist. Vì các cụm cây và tường rào có khá nhiều điểm LiDAR nên tăng `min_points` (0/5/10) khó lọc được chúng, trong khi tăng `score_thr` lên mức vừa phải (`0.3–0.4`) sẽ loại được phần lớn box thừa có độ tin cậy thấp mà vẫn hạn chế làm sót xe thật (tránh bị phạt nặng `1.0` cho mỗi box thêm mới, nhất là ở `s04f53` nơi tỉ lệ box thật cao hơn).

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 68 | 2 | 6 | 25.4 |
| `best_config.json` | 11 | 3 | 5 | 8.8 |

- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 -> 0.5` (`min_points` giữ `0` vì ở `score_thr >= 0.3`, ba mức `0 / 5 / 10` cho chi phí giống hệt nhau).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```text
  Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
    s02f46: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.0 (tốt nhất có thể 3.0)
    s04f53: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 2.8 (tốt nhất có thể 2.8)
    s05f36: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.0 (tốt nhất có thể 3.0)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình **ổn định trên cả 3 frame** — ở cả 3 lần bỏ ra 1 frame, 2 frame còn lại đều chọn đúng `{'score_thr': '0.5', 'min_points': '0'}` và đạt đúng mức chi phí tốt nhất có thể của frame đó (`3.0`, `2.8`, `3.0`). Vì vậy tôi chọn `best_config.json` này để pre-label tập B, dù vẫn lưu ý `0.5` đang nằm ở biên trên của lưới sweep và số frame tune khá nhỏ.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_225/compare/s02f46.jpg)

- `scripts/pp_compare.py` báo giảm **65%** công sửa trên tập A (tổng chi phí giảm từ `25.4` xuống `8.8`: `s02f46` `11.5 → 3.0`, `s04f53` `4.6 → 2.8`, `s05f36` `9.3 → 3.0`).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán ở mục 1 **đúng về tham số quyết định nhưng sai về mức ngưỡng tối ưu**. Tôi đoán đúng rằng `score_thr` giảm công sửa nhiều nhất còn `min_points` ít hiệu quả (từ `score_thr >= 0.3` trở lên, `min_points = 0, 5, 10` cho chi phí y hệt nhau). Tuy nhiên tôi đoán mức tối ưu khoảng `0.3–0.4` là **sai** vì thực tế `score_thr = 0.5` tốt hơn hẳn (`8.8` so với `14.8` ở `0.4` và `22.4` ở `0.3`). Cụ thể, tăng `score_thr` từ `0.1` lên `0.5` giúp giảm số box cần xóa từ `68 → 11` (bớt `57` box thừa, giảm `17.1` điểm chi phí) và giảm số box cần sửa từ `6 → 5` (giảm `0.5`), trong khi số box sót phải thêm mới chỉ tăng nhẹ từ `2 → 3` (tăng `1.0`). Phần giảm từ việc loại box thừa lớn hơn nhiều so với chi phí thêm 1 box bị sót.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_225/frames_B.txt --config d14_225/best_config.json --gt d14_225/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 49 | 23 | 54 | 64.7 |

*(Tổng 12 frame tập B: GT 156 box trong 50 m, pre-label 182 box, khớp 133 box).*

- Loại box tốn công sửa nhất ở tập B: Tính theo công thức chi phí, nhóm tốn công nhất là **sửa hộp bị lệch** (`54` hộp × `0.5` = `27.0`) và **thêm hộp bị sót** (`23` hộp × `1.0` = `23.0`), cao hơn **xóa hộp thừa** (`49` hộp × `0.3` = `14.7`). Xét theo lớp đối tượng (`pred_B`: 143 Car, 34 Cyclist, 5 Pedestrian; `ref_B`: 121 Car, 21 Cyclist, 9 Pedestrian, 3 Truck, 3 Bus), mất công nhất là chỉnh tâm/kích thước/góc xoay các hộp `Car`, sửa lớp và kích thước cho `Truck`/`Bus` (model KITTI không có 2 lớp này), và vẽ bổ sung các `Pedestrian` cùng xe bị che khuất bị model bỏ sót (nhiều nhất ở `s03f21` thêm 8 box và `s01f02` thêm 5 box).

## 5. Giới hạn

- **Tập tune quá nhỏ (chỉ 3 frame):** kết quả giảm 65% chi phí trên tập A chỉ phản ánh trên 3 frame riêng lẻ, khó đại diện hết độ đa dạng cảnh giao thông của tập B; ngoài ra `score_thr = 0.5` nằm ngay biên trên của lưới sweep và chưa thử ngưỡng riêng theo từng lớp (`thr_car`, `thr_cyc`, `thr_ped`).
- **Giới hạn của model pre-trained trên KITTI:** PointPillars được huấn luyện trên dữ liệu KITTI (chỉ có 3 lớp `Car`, `Pedestrian`, `Cyclist`, LiDAR 64 tia và góc nhìn phía trước), nên khi chạy trên dữ liệu VF không nhận diện được `Truck`/`Bus`, hay bỏ sót `Pedestrian`/`Cyclist` và tạo nhiều box thừa trên hàng cây, tường rào, cũng như box nhiễu tại tâm xe ego.
- **Công thức chi phí chưa phải thời gian sửa thực tế:** công thức `0.3·xóa + 1.0·thêm + 0.5·sửa` chỉ là thước đo quy ước để so sánh cấu hình, không đồng nghĩa với phần trăm giảm giờ công thực tế trên CVAT (việc vẽ mới hoặc căn lại 6 mặt và đầu xe trên cả 3 view + ảnh camera tốn thời gian hơn nhiều so với xóa box thừa).
