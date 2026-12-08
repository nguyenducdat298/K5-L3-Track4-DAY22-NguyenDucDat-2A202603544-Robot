# Báo cáo Day 22 · Nhánh Robot · Nhận thức 3D

Họ tên: Nguyễn Đức Đạt  ·  MSSV: 2A202603544  ·  Ngày: 08/12/2026

Số liệu lấy từ `results.json`, `results/*.csv`. Ghi số với 3–4 chữ số thập phân.

## 1. Depth và median scaling

| predictor `noisy` | AbsRel | RMSE (m) | δ1 | scale |
|---|---|---|---|---|
| none | 0.2000 | 1.1610 | 0.4993 | 1.0000 |
| median | 0.0419 | 0.2994 | 1.0000 | 1.2671 |

Sai số 3D sau căn chỉnh: `xyz_median_m` = 0.1503, `xyz_p95_m` = 0.6909 (predictor `noisy`). Robot sai tối đa bao nhiêu mét với 95 % điểm? Vì sao phải nhân median khi chấm, và vì sao số sau median scaling không phải là độ chính xác khi chạy thật?

- Với 95 % điểm ảnh hợp lệ, sai số 3D Euclidean sau căn chỉnh `lsq` của predictor `noisy` tối đa là **0.6909 m** (`xyz_p95_m = 0.6909 m`, trung vị `0.1503 m`).
- **Vì sao phải nhân median khi chấm:** các mô hình ước lượng depth đơn ảnh (hoặc dự đoán bị lệch hệ số tỉ lệ toàn cục) chỉ khôi phục cấu trúc tương đối up-to-scale. Nhân `scale = median(gt) / median(pred)` loại bỏ sai lệch tỉ lệ toàn cục (ở đây `noisy` bị nhân nhỏ đi ~1/1.2671, nên khi nhân median scaling, `AbsRel` giảm từ `0.2000` xuống `0.0419` và `δ1` tăng từ `0.4993` lên `1.0000`) để đánh giá riêng chất lượng hình học tương đối của bản đồ depth.
- **Vì sao số sau median scaling không phải độ chính xác khi chạy thật:** khi vận hành thực tế, robot không có bản đồ `ground truth` dày đặc để tính `median(gt)`. Nếu không có cảm biến metric khác (như LiDAR thưa, stereo hoặc độ cao camera cố định trên mặt phẳng) để neo tỉ lệ, robot vẫn gặp sai số tỉ lệ toàn cục (`AbsRel = 0.2000`, `RMSE = 1.1610 m`) và có thể ước lượng sai khoảng cách tới vật cản.

## 2. Mô hình tương đối và điểm thưa

| predictor `relative` | AbsRel | δ1 |
|---|---|---|
| none | 0.7454 | 0.0000 |
| median | 0.1222 | 0.9434 |
| lsq_depth | 0.0786 | 0.9241 |
| lsq_disparity | 0.0397 | 1.0000 |

Vì sao `lsq_disparity` tốt hơn? Mô hình metric cần căn chỉnh thế nào?

- **`lsq_disparity` tốt hơn vì:** mô hình tương đối (như MiDaS / Depth Anything V2 relative) xuất ra nghịch đảo của depth (disparity affine-invariant): $\hat{d} \approx a / z + b$ với cả hệ số tỉ lệ $a$ và độ dịch $b$. Căn chỉnh tuyến tính trong không gian disparity ($s \cdot \text{pred} + t \approx 1 / \text{gt}$) khớp đúng mô hình tuyến tính của đầu ra rồi mới nghịch đảo sang mét, nên `AbsRel` đạt `0.0397` và `δ1 = 1.0000`. Ngược lại, `median` chỉ sửa được tỉ lệ (bỏ qua shift $b$), còn `lsq_depth` ép quan hệ tuyến tính trực tiếp trên $z$ (mối liên hệ phi tuyến với $1/z$), khiến sai số tăng (`AbsRel = 0.0786`, `δ1 = 0.9241`).
- **Mô hình metric cần căn chỉnh thế nào:** mô hình metric đã dự đoán trực tiếp theo đơn vị mét nên lý tưởng không cần căn chỉnh (`none`), hoặc chỉ cần kiểm tra/hiệu chỉnh nhẹ theo sai lệch nội tại/ngoại tại (ví dụ scale/shift tuyến tính nhỏ trong không gian depth nếu camera khác tiêu cự hoặc có độ lệch hệ số tỉ lệ nhỏ).

**2b.** Căn chỉnh chỉ bằng điểm LiDAR thưa (`sparse_align`, predictor `relative`):

| căn bằng | % pixel | AbsRel | xyz_p95 (m) |
|---|---|---|---|
| gt_dense | 90.98% | 0.0397 | 0.6929 |
| sparse, mỗi 6 hàng | 7.54% | 0.0397 | 0.6933 |
| sparse, mỗi 12 hàng | 3.76% | 0.0398 | 0.6946 |
| sparse, mỗi 24 hàng | 1.88% | 0.0399 | 0.6944 |

Mật độ thấp nhất chấp nhận được? Vì sao kết luận có thể không giữ trên dữ liệu thật?

- **Mật độ thấp nhất chấp nhận được:** trên dữ liệu mô phỏng này, ngay cả **mỗi 24 hàng** (`1.88%` pixel) vẫn cho `AbsRel = 0.0399` và `xyz_p95 = 0.6944 m`, gần như tương đương `gt_dense` (`0.0397` và `0.6929 m`), vì ta chỉ cần ước lượng đúng 2 tham số toàn cục $(s, t)$ bằng bình phương tối thiểu.
- **Vì sao kết luận có thể không giữ trên dữ liệu thật:** ngoài thực tế, phép chiếu LiDAR–camera có sai số đồng bộ thời gian và hiệu chỉnh ngoại tại (extrinsic), các điểm LiDAR thưa dễ rơi vào biên vật thể hoặc bề mặt phản xạ/hấp thụ gây outlier; đồng thời nếu các tia LiDAR tập trung ở một dải độ sâu hẹp (ví dụ chỉ quét mặt đường gần), ma trận thiết kế bình phương tối thiểu bị suy biến (ill-conditioned), làm $(s, t)$ lệch mạnh ở các khoảng cách xa.

## 3. Ngưỡng mặt đường

| threshold | ground_recall | object_points_lost | low_obstacle_points_lost |
|---|---|---|---|
| 0.1 | 0.9665 | 0.0270 | 0.2286 |
| 0.15 | 0.9883 | 0.0505 | 0.4390 |
| 0.2 | 0.9957 | 0.0759 | 0.5866 |
| 0.3 | 0.9999 | 0.1291 | 0.9798 |

Nhận xét đánh đổi. Ngưỡng nào chấp nhận được cho robot phải tránh vật thấp?

- **Đánh đổi:** khi tăng `threshold` từ `0.1` lên `0.3` m, `ground_recall` tăng từ `0.9665` lên `0.9999` (giảm điểm mặt đất sót lại gây ra cụm giả / FP), nhưng đồng thời kéo theo tỷ lệ điểm vật thể bị mất (`object_points_lost`) tăng từ `0.0270` lên `0.1291`, và đặc biệt điểm của vật cản thấp (`low_obstacle_points_lost`) tăng vọt từ `0.2286` lên `0.9798` (gần như xóa sạch vật cản thấp).
- **Ngưỡng chấp nhận được cho robot tránh vật thấp:** `threshold = 0.10` m (hoặc tối đa `0.15` m). Ở `0.10` m, chỉ mất `22.86%` điểm vật cản thấp và `2.70%` điểm vật thể nói chung, vẫn giữ lại phần lớn điểm của lề đường/vật nhỏ để bộ gom cụm phát hiện; còn từ `0.20–0.30` m trở lên đã mất `58.66%–97.98%` điểm vật cản thấp nên quá nguy hiểm cho robot.

## 4. DBSCAN và box

Số box mỗi khung so với số box nhãn. Khi nào DBSCAN gộp hoặc tách vật? `eps` nên đổi theo khoảng cách thế nào?

- Trên tập held-out (seed 5–9), trung bình có **9.2** box nhãn mỗi khung. Với cấu hình mặc định (`threshold = 0.15, eps = 0.6`), thuật toán tạo ra **38.2** box/khung (gấp ~4.15 lần nhãn thật, gây nhiều FP, `precision = 0.1937`). Với cấu hình tuned (`threshold = 0.3, eps = 0.8`), số box giảm xuống **15.0** box/khung (`precision` tăng lên `0.4933`).
- **Khi nào DBSCAN gộp hoặc tách vật:**
  - *Tách vật (over-segmentation):* xảy ra khi `eps` quá nhỏ so với khoảng cách giữa các điểm trên cùng một vật thể (đặc biệt ở xa, nơi mật độ tia LiDAR thưa) hoặc khi `threshold` nhỏ làm sót điểm mặt đất tạo nhiều cụm nhỏ.
  - *Gộp vật (under-segmentation):* xảy ra khi `eps` quá lớn khiến hai vật đứng gần nhau (hoặc vật gần tường/cụm mặt đất sót) bị nối thông qua ngưỡng `eps` và gộp thành một box lớn.
- **`eps` nên đổi theo khoảng cách thế nào:** mật độ điểm LiDAR giảm tỉ lệ nghịch theo khoảng cách $r$ (khoảng cách ngang giữa hai tia $\Delta s \approx r \cdot \Delta\theta$ và khoảng cách dọc giữa các vòng tia cũng giãn theo $r$). Vì vậy `eps` nên **tăng tuyến tính (hoặc đơn điệu) theo khoảng cách $r$** (hoặc dùng lưới phân cực/voxel thích nghi khoảng cách) thay vì giữ hằng số cho cả gần và xa.

## 5. Stereo và ảnh thật

| SGBM (chọn trên seed 0–4) | numDisparities | blockSize | độ phủ | AbsRel | xyz_p95 (m) |
|---|---|---|---|---|---|
| seed 5–9, có kết cấu | 32 | 7 | 0.8935 | 0.0428 | 0.6708 |
| seed 5–9, không kết cấu | 32 | 7 | 0.7721 | 0.2884 | 4.7306 |

| TUM | 1 % | 5 % | 10 % |
|---|---|---|---|
| nearest: RMSE / xyz_p95 | 0.1455 / 0.1416 | 0.0917 / 0.0537 | 0.0718 / 0.0329 |
| linear: RMSE / xyz_p95 | 0.1268 / 0.2621 | 0.0811 / 0.1179 | 0.0639 / 0.0718 |

Vì sao ảnh không kết cấu hỏng? Vì sao RMSE và p95 xếp hạng `nearest`/`linear` ngược nhau, và robot nên tin chỉ số nào?

- **Vì sao ảnh không kết cấu hỏng:** Stereo SGBM dựa vào so khớp khối pixel (block matching) dọc theo hàng epipolar. Khi bề mặt phẳng đồng màu không có kết cấu (textureless), mọi cửa sổ lân cận đều có cường độ giống nhau, chi phí so khớp trở nên mơ hồ/phẳng, dẫn đến độ phủ giảm từ `0.8935` xuống `0.7721`, `AbsRel` tăng vọt từ `0.0428` lên `0.2884` và `xyz_p95` lên tới `4.7306 m`.
- **Vì sao RMSE và `xyz_p95` xếp hạng `nearest`/`linear` ngược nhau:** trên các bề mặt phẳng liên tục, nội suy `linear` mượt hơn nên giảm sai số trung bình bình phương (`RMSE` của `linear` luôn thấp hơn `nearest`, ví dụ ở 5% là `0.0811 m` so với `0.0917 m`). Tuy nhiên, tại các biên nhảy vọt độ sâu (rìa vật thể–nền), `linear` tạo ra các điểm "lơ lửng" trung gian giữa tiền cảnh và hậu cảnh (flying pixels) có sai số rất lớn, đẩy đuôi phân phối 95% (`xyz_p95`) lên gấp đôi (`0.1179 m` so với `0.0537 m` ở 5%; `0.2621 m` so với `0.1416 m` ở 1%).
- **Robot nên tin chỉ số nào:** robot tránh vật cản nên ưu tiên **`xyz_p95`** (cùng với kiểm tra biên vật thể) vì sai số đuôi lớn ở vùng rìa có thể tạo vật cản ảo giữa không trung hoặc làm lệch mép vật cản thật; `RMSE` thấp nhưng `p95` cao có thể che giấu lỗi nghiêm trọng ở ranh giới vật thể.

## 6. Đề xuất và rủi ro

| Thiết lập | threshold | eps | P | R | F1 | low lost |
|---|---|---|---|---|---|---|
| mặc định, seed 5–9 | 0.15 | 0.6 | 0.1937 | 0.8043 | 0.3122 | 0.4547 |
| chọn trên seed 0–4, báo trên seed 5–9 | 0.3 | 0.8 | 0.4933 | 0.8043 | 0.6116 | 0.9237 |

Lý do chọn, và một rủi ro khi chuyển sang dữ liệu thật.

- **Lý do chọn:** trên tập tuning seed 0–4, cấu hình `(threshold = 0.3, eps = 0.8)` đạt `F1` cao nhất (`0.505` trên tuning; giữ vững `0.6116` trên tập held-out seed 5–9 so với `0.3122` của mặc định). Việc tăng `threshold` loại bỏ triệt để nhiễu mặt đất còn sót (`ground_recall = 0.9999`), còn tăng `eps` lên `0.8` giúp nối các điểm thưa của cùng một vật thể, giảm mạnh số box giả từ `38.2` xuống `15.0` box/khung (tăng Precision từ `0.1937` lên `0.4933`) mà vẫn giữ nguyên Recall (`0.8043`).
- **Rủi ro khi chuyển sang dữ liệu thật:** `threshold = 0.3 m` làm mất tới **`92.37%`** điểm vật cản thấp trên held-out (`97.98%` trên tuning). Khi đưa ra môi trường thật có lề đường, bậc thấp, gờ giảm tốc hoặc vật rơi nhỏ dưới `0.3 m`, bộ lọc mặt phẳng sẽ nuốt trọn chúng vào mặt đất khiến robot không phát hiện được vật cản thấp; ngoài ra nếu địa hình thật không phẳng hoàn toàn (dốc, gồ ghề) hoặc hai vật đứng sát nhau hơn `0.8 m`, cấu hình cố định này sẽ gây bỏ sót hoặc gộp nhầm box.

## Bonus (nếu làm)

Không làm phần bonus.

## Dùng AI

Có sử dụng trợ lý AI để hỗ trợ cài đặt các hàm TODO trong `src/robot/perc3d/`, chạy kiểm thử tự động và tổng hợp số liệu thực nghiệm vào báo cáo. Toàn bộ mã nguồn và số liệu đã được kiểm tra lại qua `tests/test_todos.py`, `run_all.py all` và `verify.py --rerun`.
