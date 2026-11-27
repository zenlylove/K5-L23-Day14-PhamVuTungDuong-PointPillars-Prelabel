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
| `best_config.json` | 47 | 5 | 0 | 19.1 |

- Tham số đã đổi trong `best_config.json`: `score_thr` 0.1 → **0.3**, `min_points` giữ **0**. Các tham số còn lại giữ mặc định. Chi phí giảm từ 21.3 xuống 19.1 (−10.3%).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

  ```
  s01f10: cấu hình chọn {'score_thr': '0.3', 'min_points': '0'} → 5.4 (tốt nhất có thể 5.2)
  s03f53: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 8.9 (tốt nhất có thể 6.8)
  s05f04: cấu hình chọn {'score_thr': '0.3', 'min_points': '0'} → 6.9 (tốt nhất có thể 6.5)
  ```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Chỉ ổn định một phần. Ở 2/3 lượt leave-one-out, sweep vẫn chọn đúng `score_thr=0.3, min_points=0`, và kết quả chỉ kém mức tốt nhất 0.2–0.4. Khi bỏ s03f53 ra, hai frame còn lại lại chọn `score_thr=0.5`, và trên s03f53 cấu hình này kém mức tốt nhất 2.1 (8.9 so với 6.8). Như vậy ngưỡng tối ưu khác nhau giữa các frame. Ngưỡng cao cắt được nhiều box thừa nhưng làm sót xe: ở 0.5 phải xóa 12 nhưng phải thêm 17. Đường chi phí theo `score_thr` khá phẳng ở 0.3–0.5 (19.1 / 20.5 / 20.6). Tôi vẫn chọn 0.3 vì nó cho tổng chi phí thấp nhất và được chọn ở đa số lượt leave-one-out. Nó cũng an toàn hơn cho tập B: mỗi box sót tốn 1 điểm, mỗi box thừa chỉ tốn 0.3. `min_points` > 0 luôn làm chi phí tăng ở ngưỡng thấp vì nó lọc mất cả box đúng ở xa hoặc thưa điểm, nên tôi giữ bằng 0.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603319/compare/s03f53.jpg)

*s03f53, trái là cấu hình gốc, phải là `best_config` (xanh lá = đúng, đỏ = thừa/xóa, xanh dương = bị sót/thêm). Chi phí giảm từ 8.1 (xóa 27, thêm 0) xuống 6.8 (xóa 16, thêm 2).*

| Frame | Chi phí gốc | `best_config` |
|---|---:|---:|
| s01f10 | 6.3 | 5.4 |
| s03f53 | 8.1 | 6.8 |
| s05f04 | 6.9 | 6.9 |
| **Tổng** | **21.3** | **19.1** |

- `scripts/pp_compare.py` báo **giảm 10%** công sửa trên tập A (21.3 → 19.1). Tham số đã đổi: `score_thr` 0.1 → 0.3.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: **Đúng một phần.** Phần đúng: tăng `score_thr` là tham số giảm công sửa. Số box phải xóa giảm từ 61 xuống 47 (−14 × 0.3 = −4.2). Đổi lại, số box phải thêm tăng từ 3 lên 5 (+2 × 1 = +2), nên tổng chỉ giảm 2.2. Đúng như tôi lo, ngưỡng cao hơn cũng làm sót box đúng: ở 0.4 phải thêm 13, ở 0.5 phải thêm 17, nên chi phí tăng lại. Phần sai: `min_points=5` không giúp gì mà còn làm chi phí tăng (21.3 → 24.3 ở ngưỡng 0.1), vì nó lọc cả các xe đúng ở xa hoặc bị che, vốn có ít điểm. Mức giảm cũng nhỏ hơn tôi nghĩ: vẫn còn 47 box thừa. Trong ảnh s03f53, nhiều box đỏ còn lại là các box nhỏ dọc mép đường bên phải (tường hoặc cây bị nhận là Cyclist/Pedestrian) và vài box cỡ xe ở vùng thưa điểm bên trái. Các box này có score > 0.3 nên ngưỡng chung không lọc được. s05f04 không đổi (6.9 → 6.9) vì box thừa ở frame này đều có score cao. Hướng tốt hơn có thể là đặt ngưỡng riêng theo lớp (`thr_cyc`, `thr_ped` cao hơn `thr_car`).

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603319/frames_B.txt --config d14_2A202603319/best_config.json --gt d14_2A202603319/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 41 | 11 | 0 | 23.3 |

GT có 236 box, dự đoán 266 box, khớp 225 box.

- Loại box tốn công sửa nhất ở tập B: **box thừa (xóa)**, tổng 41 × 0.3 = 12.3 điểm. Box sót (thêm) là 11 × 1 = 11 điểm. Theo lớp, dự đoán có 212 Car và 49 Cyclist, còn GT có 190 Car, 38 Cyclist, 5 Pedestrian và 4 Bus. Như vậy Car dư khoảng 22 box và Cyclist dư khoảng 11 box. Frame s01f52 bị dự đoán 13 Cyclist, phải xóa 8 box. Tính trên từng box thì box **sót** đắt hơn (1 điểm so với 0.3). Trong 11 box phải thêm có 4 **Bus**, lớp mà model KITTI không biết. Chi phí dồn vào vài frame đông, cảnh phức tạp: s01f19 (6.7) và s01f01 (4.9) chiếm khoảng 50% tổng chi phí. Phần lớn các frame còn lại chỉ tốn 0.3–1.6.

## 5. Giới hạn

- **Tune trên chỉ 3 frame:** leave-one-out cho thấy ngưỡng tối ưu thay đổi theo frame (s03f53 chọn 0.5). Tập B có chi phí trung bình 23.3/12 ≈ 1.9 mỗi frame, thấp hơn tập A (19.1/3 ≈ 6.4), nên khó nói `best_config` thật sự tối ưu cho tập B.
- **Model pre-train trên KITTI** không có lớp Truck/Bus. Toàn bộ 4 Bus ở tập B phải vẽ tay. Model cũng hay nhận nhầm tường, cây, cột thành Cyclist.
- **Chi phí là công thức** (xóa 0.3, thêm 1, sửa) chứ không phải thời gian sửa thật. Chỉ chấm box trong bán kính 50 m. Hạng mục "sửa" luôn bằng 0, nên chưa phản ánh công chỉnh kích thước và hướng box.
- **Ngưỡng `score_thr` dùng chung cho mọi lớp:** chưa thử `thr_car`/`thr_cyc`/`thr_ped` riêng, trong khi box thừa chủ yếu là Cyclist có score cao.
- **Nhãn tham chiếu do một người sửa** nên có thể có sai sót hoặc thiên lệch chủ quan.
