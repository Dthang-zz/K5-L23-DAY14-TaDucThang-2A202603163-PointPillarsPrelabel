# Báo cáo Day 14 — Tạ Đức Thắng — 2A202603163

- Mã học viên dùng với `--student`: `163`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số giảm công sửa nhiều nhất: **`score_thr`** (tăng từ 0,1 lên khoảng 0,4–0,5). `min_points` gần như không giúp gì.
- Vì tập A **thừa box nhiều hơn hẳn sót box**. Cấu hình gốc ra 104 box trong 50 m, nhãn đã sửa còn 41. Như vậy phải xóa 67 box, chỉ thêm 4 và sửa 10 (chi phí 29,1, trong đó xóa chiếm 20,1). Box thừa có score thấp: trung vị 0,38, so với 0,76 ở box đúng. Nhưng phần lớn box thừa vẫn có nhiều điểm (trung vị 58 điểm): nhiều khả năng là cây, tường hoặc xe máy dựng vỉa hè, nên lọc theo số điểm sẽ không loại được. Tăng `score_thr` sẽ bỏ được nhiều box thừa. Nếu tăng quá cao thì bắt đầu mất box đúng (chi phí thêm 1,0/box so với xóa 0,3/box), nên tôi đoán điểm tối ưu nằm ở mức trung bình chứ không phải cao nhất.

## 2. Tập A: sửa tay và tune

| Cấu hình           | Xóa | Thêm | Sửa | Chi phí |
| ------------------ | --: | ---: | --: | ------: |
| Gốc                |  67 |    4 |  10 |    29,1 |
| `best_config.json` |  17 |   10 |   8 |    19,1 |

- Tham số đã đổi trong `best_config.json`: `score_thr` 0,1 → 0,5 (`min_points` giữ 0; ở `score_thr` 0,4–0,5, `min_points` 0/5/10 cho cùng chi phí).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```
  s01f24: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 8.2 (tốt nhất có thể 6.5)
  s02f53: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 5.9 (tốt nhất có thể 3.2)
  s03f33: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 7.7 (tốt nhất có thể 7.7)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: **chưa ổn định hoàn toàn**. Trên s01f24, `score_thr=0,5` còn tệ hơn cấu hình gốc (8,2 so với 7,0), vì frame này ít box thừa nên ngưỡng cao làm mất 4 xe thật. Leave-one-out chọn 0,4 hoặc 0,5 tùy frame bỏ ra, và chi phí tăng tối đa 2,7 so với tốt nhất có thể. Tôi vẫn chọn 0,5 vì tổng chi phí thấp nhất (giảm 34%) và s02f53, s03f33 giảm mạnh. Lưu ý 0,5 nằm ở biên lưới sweep, nên ngưỡng tối ưu có thể còn cao hơn hoặc nằm giữa 0,4 và 0,5.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_163/compare/s02f53.jpg)

- `scripts/pp_compare.py` báo **giảm 34%** công sửa trên tập A (29,1 → 19,1).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: **đúng phần lớn**. `score_thr` là tham số giảm công sửa, còn `min_points` hầu như không tác dụng (chỉ bớt 0,9 ở ngưỡng 0,1–0,3, và bằng 0 ở 0,4–0,5). Số box phải xóa giảm từ 67 xuống 17. Đổi lại, số box phải thêm tăng từ 4 lên 10, vì ngưỡng cao cắt mất 6 xe thật có score thấp (mỗi box thêm tốn 1,0, gấp hơn 3 lần một box xóa). Số box sửa gần như không đổi (10 → 8). Ảnh s02f53 thể hiện rõ nhất: 39 → 16 box, xóa 32 → 9, không phải thêm box nào (10,1 → 3,2). Chỗ dự đoán chưa đúng: tôi đoán tối ưu ở mức trung bình, nhưng sweep chọn 0,5 là mức cao nhất của lưới. Ngoài ra, ở s01f24 ngưỡng cao làm tăng chi phí (thêm 1 → 5 box), đúng với rủi ro tôi đã nêu.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_163/frames_B.txt --config d14_163/best_config.json --gt d14_163/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
| --: | ---: | --: | ------: |
|  31 |   16 |  29 |    39,8 |

(GT 156 box, dự đoán 171, khớp 140, trên 12 frame.)

- Loại box tốn công sửa nhất ở tập B: **Car**, chiếm 31,6/39,8 điểm chi phí.
  - Phải **thêm** 14 Car bị sót (14,0 điểm). Đó là xe có score dưới ngưỡng 0,5 hoặc model không thấy, nhiều chiếc ở xa trên 30 m hoặc đỗ dưới tán cây.
  - Phải **sửa** 25 Car (12,5 điểm), chủ yếu vì kích thước nhỏ hơn bảng 4.3 hoặc tâm lệch.
  - **Cyclist** sai nhiều nhất theo tỉ lệ: 14/26 Cyclist dự đoán phải xóa (54%). Đó là xe máy dựng không người, cột hoặc cây ven đường.
  - Model KITTI không có lớp Bus/Truck, nên 1 Bus và 1 Truck phải thêm tay.

## 5. Giới hạn

- Chỉ tune trên 3 frame (41 box tham chiếu), nên cấu hình tốt nhất dễ bị khớp quá vào 3 frame này.
- Model KITTI chỉ có Car/Cyclist/Pedestrian, không nhận ra Truck/Bus. Cả 2 vật dạng xe tải trong tập A đều bị bỏ sót, và cảnh đường phố Việt Nam (xe máy dựng vỉa hè, cây sát đường) khác xa KITTI nên sinh nhiều box thừa.
- Chi phí là công thức `0,3·xóa + 1,0·thêm + 0,5·sửa`, chưa phải thời gian sửa thật. Chi phí cũng không xét độ cao đáy hộp (z), trong khi nhiều box phải hạ đáy.
- Nhãn tham chiếu có phần do AI hỗ trợ dựa trên hình học point cloud (xem mục 6), nên có thể còn sai ở vật thưa điểm hoặc ở xa.

## 6. Khai báo dùng AI và công cụ tự động

Theo `RULES.md` ("Nếu dùng công cụ tự động nào khác ngoài pre-label của lab, ghi rõ trong báo cáo")
