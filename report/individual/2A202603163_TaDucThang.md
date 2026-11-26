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
| Gốc                |     |      |     |         |
| `best_config.json` |     |      |     |         |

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
| --: | ---: | --: | ------: |
|     |      |     |         |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Chỉ tune trên 3 frame (41 box tham chiếu), nên cấu hình tốt nhất dễ bị khớp quá vào 3 frame này.
- Model KITTI chỉ có Car/Cyclist/Pedestrian, không nhận ra Truck/Bus. Cả 2 vật dạng xe tải trong tập A đều bị bỏ sót, và cảnh đường phố Việt Nam (xe máy dựng vỉa hè, cây sát đường) khác xa KITTI nên sinh nhiều box thừa.
- Chi phí là công thức `0,3·xóa + 1,0·thêm + 0,5·sửa`, chưa phải thời gian sửa thật. Chi phí cũng không xét độ cao đáy hộp (z), trong khi nhiều box phải hạ đáy.
- Nhãn tham chiếu có phần do AI hỗ trợ dựa trên hình học point cloud (xem mục 6), nên có thể còn sai ở vật thưa điểm hoặc ở xa.

## 6. Khai báo dùng AI và công cụ tự động
