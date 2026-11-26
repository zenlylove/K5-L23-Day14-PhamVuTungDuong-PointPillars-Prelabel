# Báo cáo Day 14 — Phạm Vũ Tùng Dương — 2A202603319

- Mã học viên dùng với `--student`: `2A202603319`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: **`score_thr`** (tăng từ mặc định 0.1 lên khoảng 0.3–0.4). Thêm `min_points` (≈5) có thể giúp thêm một chút.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Cấu hình gốc dự đoán quá nhiều box. Có 104 box dự đoán trong khi GT chỉ có 46. Kết quả là **61 box phải xóa** và chỉ **3 box phải thêm** (chi phí 21.3, trong đó 61 × 0.3 = 18.3 là chi phí xóa). Trên BEV, phần lớn box thừa là box có điểm thấp, nằm xa hoặc trên vùng thưa điểm. Có tới 12 Cyclist ở s01f10/s03f53, có thể là cây, cột hoặc tường bị nhận nhầm. Vì vậy, nâng ngưỡng điểm sẽ cắt được nhiều box thừa. Chỉ có 3 box sót, nên rủi ro mất box đúng (mỗi box tốn 1 điểm để thêm lại) là nhỏ. Nếu đặt ngưỡng quá cao (0.5), có thể sẽ mất các xe ở xa và chi phí "thêm" tăng lên.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 61 | 3 | 0 | 21.3 |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603319/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603319/frames_B.txt --config d14_2A202603319/best_config.json --gt d14_2A202603319/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
