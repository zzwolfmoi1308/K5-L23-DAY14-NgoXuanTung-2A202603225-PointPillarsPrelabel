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
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_225/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_225/frames_B.txt --config d14_225/best_config.json --gt d14_225/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
