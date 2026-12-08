# Báo cáo Day 22 · Nhánh Robot · Nhận thức 3D

Họ tên: Nguyễn Trần Tiến  ·  MSSV: 2A202603504  ·  Ngày: 08/12/2026

Số liệu lấy từ `results.json`, `results/*.csv` (và file bonus nếu có). Ghi số với 3–4 chữ số thập phân. Giữ sáu tiêu đề đánh số. Thay các ô <điền> bằng câu trả lời hoặc số đo.

## 1. Depth và median scaling

| predictor `noisy` | AbsRel | RMSE (m) | δ1 | scale |
|---|---|---|---|---|
| none | 0.2000 | 1.1610 | 0.4993 | 1.0000 |
| median | 0.0419 | 0.2994 | 1.0000 | 1.2671 |

Sai số 3D sau căn chỉnh: `xyz_median_m` = 0.1503, `xyz_p95_m` = 0.6909 (predictor `noisy`). Robot sai tối đa bao nhiêu mét với 95 % điểm? Vì sao phải nhân median khi chấm, và vì sao số sau median scaling không phải là độ chính xác khi chạy thật?

- **Sai số theo mét:** Sau căn chỉnh, 95 % điểm 3D có sai số dưới 0.6909 m, còn sai số trung vị là 0.1503 m. Dù AbsRel chỉ khoảng 4 % (0.0419), cảnh trải dài tới ~9 m và các tia ở rìa ảnh dài hơn nên đuôi p95 bị đẩy lên gần 0.7 m. Với robot, mức sai lệch ~0.6909 m là quá lớn nếu cần đi sát vật cản.
- **Vì sao nhân median khi chấm:** Predictor `noisy` bị lệch thang đo khoảng ×0.8, khiến hàng `none` có AbsRel = 0.2000 và δ1 = 0.4993 (do tỉ lệ 1/0.8 = 1.25 nằm ngay ngưỡng δ1 nên gần một nửa số pixel không đạt). Khi nhân `scale = median(gt)/median(pred)` = 1.2671 (≈ 1/0.8), AbsRel giảm còn 0.0419 và chỉ còn nhiễu ngẫu nhiên ~5 % theo từng pixel. Vì ảnh đơn không mang thông tin thang đo tuyệt đối, giao thức KITTI tách riêng phần thang đo để đánh giá chất lượng cấu trúc/hình dạng depth.
- **Vì sao không phải độ chính xác khi chạy thật:** Hệ số `scale` được tính từ median của ground truth (GT) — thông tin robot không có khi vận hành thực tế. Khi không có nguồn đo thang đo độc lập (như LiDAR, stereo, IMU…), robot chỉ có kết quả ở hàng `none` (AbsRel = 0.2000, RMSE = 1.1610 m). Do đó, kết quả sau median scaling chỉ là cận dưới mang tính tham khảo/lạc quan, không dùng làm độ chính xác vận hành hay lập kế hoạch đường đi.

## 2. Mô hình tương đối và điểm thưa

| predictor `relative` | AbsRel | δ1 |
|---|---|---|
| none | 0.7454 | 0.0000 |
| median | 0.1222 | 0.9434 |
| lsq_depth | 0.0786 | 0.9241 |
| lsq_disparity | 0.0397 | 1.0000 |

Vì sao `lsq_disparity` tốt hơn? Mô hình metric cần căn chỉnh thế nào?

- Predictor `relative` xuất ra inverse depth theo dạng `a/depth + b` (với `a`, `b` chưa biết). Nếu dùng `1/pred` trực tiếp (`none`), kết quả sai lệch nặng: AbsRel = 0.7454, δ1 = 0.0000.
- `median` chỉ điều chỉnh hệ số tỉ lệ mà không xử lý độ dời `b`, nên vẫn còn sai số đáng kể (AbsRel = 0.1222).
- `lsq_depth` khớp hàm tuyến tính `s·x + t` trực tiếp trên depth. Tuy nhiên nghịch đảo của biểu thức tuyến tính `1/(s·d + t)` không tương đương dạng `α·depth + β`, gây sai lệch dạng hàm và để lại lỗi hệ thống: AbsRel = 0.0786, δ1 hạ xuống 0.9241.
- `lsq_disparity` khớp trực tiếp `s·pred + t ≈ 1/gt`, đúng với cấu trúc affine trên inverse depth của dữ liệu, nên phần dư chỉ còn mức nhiễu ~5 % (AbsRel = 0.0397, δ1 = 1.0000, tương đương predictor `noisy`).
- **Căn chỉnh mô hình metric:** Các mô hình như Depth Anything V2 Metric đã dự đoán theo đơn vị mét. Nếu chỉ bị lệch thang đo, median scaling hoặc khớp `s`, `t` trên depth là đủ, không cần khớp trên disparity. Khi báo cáo cần ghi rõ cả hàng `none` vì đây mới là mức phản ánh khả năng thực tế khi thiếu GT.

**2b.** Căn chỉnh chỉ bằng điểm LiDAR thưa (`sparse_align`, predictor `relative`):

| căn bằng | % pixel | AbsRel | xyz_p95 (m) |
|---|---|---|---|
| gt_dense | 90.98 | 0.0397 | 0.6929 |
| sparse, mỗi 6 hàng | 7.54 | 0.0397 | 0.6933 |
| sparse, mỗi 12 hàng | 3.76 | 0.0398 | 0.6946 |
| sparse, mỗi 24 hàng | 1.88 | 0.0399 | 0.6944 |

Mật độ thấp nhất chấp nhận được? Vì sao kết luận có thể không giữ trên dữ liệu thật?

- Khi giảm mật độ từ GT dày (90.98 % pixel) xuống còn 1.88 % pixel (lấy mỗi 24 hàng), AbsRel gần như giữ nguyên (0.0397 → 0.0399) và `xyz_p95` biến động rất nhỏ (0.6929 m → 0.6944 m). Bài toán chỉ cần ước lượng 2 tham số `s`, `t`, trong khi 1.88 % của khung 320 × 240 vẫn có khoảng ~1 400 điểm; trên dữ liệu lab có nhiễu độc lập từng pixel, trung bình mẫu triệt tiêu nhiễu nhanh.
- **Mật độ thấp nhất chấp nhận được trên tập dữ liệu này: 1.88 %.** Khi đưa ra thực tế, nên bắt đầu thử nghiệm và đánh giá lại từ mức 7.54 % (mỗi 6 hàng) vì các giả định lý tưởng không còn đầy đủ.
- **Lý do kết luận có thể không giữ trên dữ liệu thật:**
  - Sai số mô hình thực tế có tương quan không gian (cả vùng hoặc cả vật thể lệch cùng hướng).
  - Tia LiDAR tập trung vào các vòng quét nhất định và rơi nhiều xuống mặt sàn, khiến `s`, `t` khớp tốt ở mặt sàn nhưng kém chính xác ở vật thể ở xa hoặc trên cao.
  - Phát sinh thêm sai số hiệu chuẩn ngoại (extrinsic) LiDAR–camera, lệch đồng bộ thời gian, thị sai/che khuất giữa hai cảm biến, cũng như mất điểm trên bề mặt đen hoặc phản xạ mạnh.

  Trong các điều kiện này, mật độ vài phần trăm điểm có thể không đủ ổn định hoặc làm `s`, `t` bị lệch.

## 3. Ngưỡng mặt đường

Số liệu từ sweep trên seed tuning 0–4 (`sweep.table`; ba chỉ số này chỉ phụ thuộc `threshold`, giống nhau với mọi `eps`):

| threshold | ground_recall | object_points_lost | low_obstacle_points_lost |
|---|---|---|---|
| 0.1 | 0.9665 | 0.0270 | 0.2286 |
| 0.15 | 0.9883 | 0.0505 | 0.4390 |
| 0.2 | 0.9957 | 0.0759 | 0.5866 |
| 0.3 | 0.9999 | 0.1291 | 0.9798 |

Nhận xét đánh đổi. Ngưỡng nào chấp nhận được cho robot phải tránh vật thấp?

- Nâng `threshold` từ 0.1 lên 0.3 giúp `ground_recall` tăng từ 0.9665 lên 0.9999 (loại bỏ gần như toàn bộ điểm mặt đường), nhưng làm `object_points_lost` tăng từ 0.0270 lên 0.1291 và đặc biệt đẩy `low_obstacle_points_lost` tăng vọt từ 0.2286 lên 0.9798.
- Vật cản thấp thường cao khoảng 0.2–0.35 m; với ngưỡng 0.3 m, gần như toàn bộ điểm của chúng nằm trong vùng bị coi là mặt đường và bị lọc bỏ trước khi phân cụm.
- Ngược lại, đặt ngưỡng quá nhỏ cũng có nhược điểm: mặt đường thực tế có độ dốc và độ cong ở xa nên một mặt phẳng đơn lẻ khó bao quát hết; phần điểm mặt đường sót lại (3.35 % tại ngưỡng 0.1) dễ tạo thành các cụm giả.
- **Ngưỡng chấp nhận được cho bài toán tránh vật thấp: 0.1.** Đây là mức giữ lại được hơn 3/4 số điểm của vật cản thấp trong khi vẫn loại bỏ được 96.65 % điểm mặt đường. Dù vậy, ở ngưỡng 0.1 vẫn mất 22.86 % điểm vật thấp (do phần chân vật dưới 0.1 m bị gộp vào mặt đường), nên cần kết hợp thêm cơ chế kiểm tra riêng cho vật thấp như lưới độ cao (elevation grid).

## 4. DBSCAN và box

Số box mỗi khung so với số box nhãn. Khi nào DBSCAN gộp hoặc tách vật? `eps` nên đổi theo khoảng cách thế nào?

- **Số lượng box dự đoán cao hơn nhiều so với nhãn:** Trên seed 5–9, cấu hình mặc định tạo ra trung bình 38.2 box/khung so với 9.2 box nhãn (tp = 37, fp = 154), còn cấu hình 0.1 / 0.4 tạo ra 35.2 box/khung. Nguyên nhân chính gồm:
  1. Cột, tường và chướng ngại thấp không có nhãn nên các box phát hiện trên chúng đều tính là false positive.
  2. Tường dài dễ bị cắt thành nhiều đoạn.
  3. Điểm mặt đường sót do độ cong/độ dốc sinh ra cụm giả.
  4. Vật thể ở xa có mật độ điểm thưa nên dễ vỡ thành nhiều cụm nhỏ.
- **Khi nào xảy ra gộp vật:** Khi khoảng cách giữa hai vật thể nhỏ hơn `eps` (ví dụ người đứng gần xe hoặc xe gần cột), DBSCAN nối chúng thành một cụm lớn và không khớp tốt với box nhãn riêng lẻ.
- **Khi nào xảy ra tách vật:** Khi khoảng cách giữa các điểm lân cận trên cùng một vật lớn hơn `eps`. Với bước góc 0.4°, khoảng cách điểm tăng theo tầm xa khoảng r · 0.007 (≈ 0.28 m ở khoảng cách 40 m); cộng thêm ~8 % điểm rơi rớt và hiệu ứng che khuất (chỉ quan sát được cạnh dạng chữ L), khoảng cách giữa các điểm có thể vượt 0.4 m. Thực tế trên seed 0–4 cho thấy recall tăng theo `eps` 0.4 / 0.6 / 0.8 lần lượt là 0.632 / 0.711 / 0.737.
- **Lưu ý về IoU box:** Bounding box thẳng trục (axis-aligned) bao quanh xe bị xoay thường có IoU thấp với box nhãn xoay (mean IoU chỉ khoảng 0.45–0.50), do đó ngưỡng ghép IoU = 0.3 là hợp lý.
- **Điều chỉnh `eps` theo khoảng cách:** Nên tăng tuyến tính theo khoảng cách r: `eps(r) = max(eps₀, k · r)`, với `k` vào khoảng 2–3 lần bước góc theo radian (≈ 0.015–0.02), ví dụ `eps` ≈ 0.4 m ở cự ly gần và ≈ 0.7 m ở 40 m, giúp hạn chế gộp nhầm ở gần và giảm tách rời ở xa.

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

- **Lựa chọn cấu hình SGBM trên seed 0–4:** Theo tiêu chí `xyz_p95` nhỏ nhất trong các cấu hình có độ phủ ≥ 0.8, cấu hình được chọn là `numDisparities = 32`, `blockSize = 7` (p95 = 0.6845 m, độ phủ = 0.8922). `numDisparities = 16` có độ phủ cao (0.923) nhưng AbsRel lớn (khoảng 0.075–0.084) vì `z_min = f·B/16 = 207.8·0.12/16 ≈ 1.56 m`, không bắt đúng các vật gần (~1.38 m), trong khi 32 hạ `z_min` xuống ~0.78 m và 48 làm giảm độ phủ (0.845) do thiếu vùng khớp ở biên ảnh.
- **Kết quả trên seed 5–9:** Cấu hình 32 / 7 đạt độ phủ 0.8935, AbsRel = 0.0428, `xyz_p95` = 0.6708 m, duy trì được hiệu năng như tập tuning.
- **Vì sao ảnh không kết cấu bị hỏng:** SGBM đối sánh khối pixel dọc theo đường gióng (cùng một hàng ảnh); trên bề mặt đồng màu ít kết cấu, nhiều vị trí có chi phí tương đồng nên thiếu cực tiểu rõ ràng. Ràng buộc làm mượt (P1, P2) kéo giá trị disparity từ biên vật thể lan sang vùng phẳng, tạo ra các điểm có độ phủ vẫn cao (0.7721) nhưng sai số rất lớn (AbsRel = 0.2884, `xyz_p95` = 4.7306 m).
- **RMSE và p95 xếp hạng `nearest` / `linear` ngược nhau trên TUM:** `linear` có RMSE thấp hơn ở mọi mật độ (tại 10 %: 0.0639 so với 0.0718) vì nội suy tuyến tính tốt trên vùng phẳng chiếm đa số. Tuy nhiên ở biên vật thể, tam giác nội suy nối tiền cảnh với hậu cảnh sinh ra các điểm "bay" có depth nằm lửng lơ giữa hai bề mặt, làm `xyz_p95` cao gấp đôi (tại 10 %: 0.0718 so với 0.0329; tại 1 %: 0.2621 so với 0.1416). Ngược lại, `nearest` luôn giữ giá trị thuộc bề mặt có thật và chỉ lệch hẹp sát biên.
- **Chỉ số robot nên ưu tiên:** Robot nên ưu tiên `xyz_p95` (đuôi sai số) vì các lỗi lớn nhất dễ gây va chạm hoặc phanh gấp/phanh nhầm do vật cản ảo hay che khuất không gian trống. Do đó, `nearest` hoặc phương pháp nội suy bảo toàn biên an toàn hơn cho robot dù RMSE không nhỏ nhất.

## 6. Đề xuất và rủi ro

| Thiết lập | threshold | eps | P | R | F1 | low lost |
|---|---|---|---|---|---|---|
| mặc định, seed 5–9 | 0.15 | 0.6 | 0.1937 | 0.8043 | 0.3122 | 0.4547 |
| chọn trên seed 0–4, báo trên seed 5–9 | 0.1 | 0.4 | 0.1648 | 0.6304 | 0.2613 | 0.2734 |

Lý do chọn, và một rủi ro khi chuyển sang dữ liệu thật.

- **Lý do chọn `threshold = 0.1`, `eps = 0.4` (dựa trên seed 0–4):** Ưu tiên an toàn cho vật cản thấp trước khi tối ưu F1. Ngưỡng 0.1 cho `low_obstacle_points_lost` thấp nhất (0.2286) và `object_points_lost` thấp nhất (0.0270); trong nhóm này, `eps = 0.4` đạt F1 cao nhất (0.2308 so với 0.1203 ở `eps = 0.6` và 0.1385 ở `eps = 0.8`). Không chọn cấu hình 0.3 / 0.8 (dù F1 trên seed 0–4 cao hơn, 0.5045) vì mức `low_obstacle_points_lost` lên tới 0.9798, khiến robot gần như bỏ sót vật cản thấp.
- **Đánh giá trên seed 5–9 (`results/ground_choice.json`):** Đạt P = 0.1648, R = 0.6304, F1 = 0.2613, mean IoU = 0.4995 và `low_obstacle_points_lost` = 0.2734. So với cấu hình mặc định (F1 = 0.3122, `low_obstacle_points_lost` = 0.4547), tỷ lệ mất điểm vật thấp giảm gần một nửa, đổi lại recall giảm từ 0.8043 xuống 0.6304 (tp = 29, fn = 17). Hướng cải thiện tiếp theo là dùng `eps` tăng theo khoảng cách (mục 4) để kéo recall lên mà không phải tăng ngưỡng mặt đường.
- **Rủi ro khi chuyển sang dữ liệu thật (KITTI hoặc VinFast):** Mặt đường thật không phẳng đều mà có vỉa hè (cao hơn ~0.1–0.2 m), độ dốc và độ vồng. Nếu dùng một mặt phẳng RANSAC với ngưỡng chặt 0.1, mặt đường dễ bị sót cụm giả hoặc nhầm sang vỉa hè; đồng thời đặc trưng chùm tia/nhiễu cảm biến thật khác dữ liệu tổng hợp khiến `eps = 0.4` có thể gộp hoặc tách cụm khác đi, và dữ liệu thật thường thiếu nhãn điểm cho vật thấp để đo trực tiếp `low_obstacle_points_lost`. Nên thử nghiệm tách mặt đường theo vùng (ví dụ `--ground patchwork`) và hiệu chỉnh tham số trên một tập dữ liệu thật riêng biệt với tập đánh giá cuối.

## Bonus (nếu làm)

**Bonus A · Depth Anything V2 trên ảnh MuJoCo và ảnh TUM.** Chạy trên CPU (`torch 2.15.0+cpu`, `transformers 5.27.0`), seed 0, ảnh 320 × 240. File kết quả: `results/depth_hf.json`, `results/depth_hf_metric.json`, `results/tum_hf.csv`, `results/tum_hf.json`.

**A1. Ảnh MuJoCo: mô hình relative (`Depth-Anything-V2-Small-hf`) và metric (`Depth-Anything-V2-Metric-Indoor-Small-hf`), so với predictor giả lập**

| cách căn | DA-V2 relative: AbsRel / δ1 | DA-V2 Metric Indoor: AbsRel / δ1 | giả lập `relative`: AbsRel | giả lập `noisy`: AbsRel |
|---|---|---|---|---|
| none | 1.0694 / 0.0416 | 0.2489 / 0.4346 | 0.7454 | 0.2000 |
| median | 2.3099 / 0.2754 | 0.1267 / 0.7056 | 0.1222 | 0.0419 |
| lsq_depth | 0.7322 / 0.2227 | 0.1394 / 0.8833 | 0.0786 | 0.0405 |
| lsq_disparity | 0.0661 / 0.9979 | 0.1625 / 0.6777 | 0.0397 | 0.0397 |

Sai số 3D sau căn chỉnh (`xyz_after_lsq`): relative (căn trên disparity) `xyz_median_m` = 0.2911, `xyz_p95_m` = 0.9946; metric (căn trên depth) `xyz_median_m` = 0.6137, `xyz_p95_m` = 1.1020. Thời gian chạy một ảnh trên CPU: 33.3 s (relative) và 28.3 s (metric), gồm cả nạp mô hình.

- **Mô hình relative** xuất inverse depth chỉ đúng tới phép affine, nên lặp lại đúng quy luật của predictor giả lập `relative`: hàng `none` vô nghĩa (AbsRel 1.0694), `median` còn tệ hơn (2.3099) vì độ dời `t` lớn làm phép nhân tỉ lệ đi sai hướng, `lsq_depth` sai dạng hàm (0.7322), chỉ `lsq_disparity` dùng được (AbsRel 0.0661, δ1 0.9979). So với giả lập (0.0397), mô hình thật kém hơn vì lỗi của nó không phải nhiễu độc lập từng pixel mà là lỗi hình dạng có tương quan (mép vật, mặt phẳng nghiêng, vật xa bị ép phẳng), nên phép khớp 2 tham số không khử được.
- **Mô hình metric** cho depth theo mét ngay cả khi không có GT: hàng `none` có AbsRel 0.2489, RMSE 1.0621 m, cùng cỡ với predictor `noisy` lệch thang đo (0.2000). Đây là ưu điểm lớn nhất của nó: con số dùng được khi chạy thật. `scale` median là 0.7532, tức mô hình đoán xa hơn thực tế khoảng 1.33 lần trên cảnh này. Sau căn chỉnh, tốt nhất là `median` (0.1267) và `lsq_depth` (0.1394), còn `lsq_disparity` kém hơn (0.1625) vì đầu ra đã là depth chứ không phải inverse depth, khớp sai không gian thì sai dạng hàm. Đúng như lý thuyết ở câu 2: mô hình metric căn trên depth, mô hình relative căn trên disparity.
- **Vì sao metric sau căn chỉnh vẫn kém relative (0.13 so với 0.066):** mô hình metric phải tự đoán cả thang đo lẫn hình dạng, và học thang đo từ cảnh trong nhà thật. Ảnh render ở đây là mảng màu phẳng, không có kết cấu, ánh sáng hay vật dụng quen thuộc để suy ra kích thước, nên cả hình dạng cũng méo hơn. Vì vậy đây **không phải phép đánh giá công bằng** cho hai mô hình. Số này chỉ cho thấy cơ chế căn chỉnh, không cho thấy chất lượng mô hình trên ảnh thật.

**A2. Ảnh thật TUM: căn mô hình relative bằng chính các điểm depth thưa (`hf_sparse_aligned`, căn trên disparity) so với nội suy thuần**

| mật độ | nearest: AbsRel / RMSE / xyz_p95 | linear: AbsRel / RMSE / xyz_p95 | hf_sparse_aligned: AbsRel / RMSE / xyz_p95 |
|---|---|---|---|
| 1 % | 0.0281 / 0.1455 / 0.1416 | 0.0302 / 0.1268 / 0.2621 | 0.0399 / 0.1328 / 0.2806 |
| 5 % | 0.0126 / 0.0917 / 0.0537 | 0.0146 / 0.0811 / 0.1179 | 0.0399 / 0.1336 / 0.2826 |
| 10 % | 0.0088 / 0.0718 / 0.0329 | 0.0102 / 0.0639 / 0.0718 | 0.0399 / 0.1346 / 0.2868 |

- Kết quả của mô hình **gần như không đổi theo mật độ** (AbsRel 0.0399 ở cả ba mức). Phép căn chỉnh chỉ có 2 tham số `s`, `t`; 1 % điểm (khoảng 530–600 điểm mỗi khung) đã ước đủ, thêm điểm không sửa được lỗi hình dạng còn lại của mô hình. Đây là cùng hiện tượng ở câu 2b, nhưng trên ảnh thật mức sàn sai số là 0.04 chứ không phải mức nhiễu của predictor giả lập.
- Nội suy thuần thì ngược lại: càng nhiều điểm càng chính xác (`nearest` AbsRel 0.0281 → 0.0088), vì mỗi điểm thật trực tiếp sửa vùng lân cận của nó. Ở mọi mật độ đã thử, nội suy thắng mô hình về AbsRel và xyz_p95.
- Mô hình chỉ cạnh tranh khi điểm rất thưa: ở 1 %, RMSE của mô hình (0.1328) đã tốt hơn `nearest` (0.1455) và gần `linear` (0.1268), vì nó cho hình dạng hợp lý ở những vùng cách xa điểm đo. Đuôi `xyz_p95` của mô hình (~0.28 m) vẫn cao, do mép vật bị làm mờ giống nội suy tuyến tính.
- **Kết luận cho robot:** khi có cảm biến depth cho ≥ 5 % điểm hợp lệ như Kinect, nội suy `nearest` đơn giản vừa nhanh vừa chính xác hơn. Mô hình depth đơn ảnh có ích khi điểm đo cực thưa (LiDAR ít tia, ToF tầm ngắn) hoặc để lấp vùng cảm biến không đo được (kính, mặt đen, quá xa). Hướng tốt hơn là kết hợp: dùng điểm đo thật ở nơi có, và dùng mô hình đã căn để lấp phần còn lại. Ngoài ra, mỗi khung tốn ~30 s trên CPU nên muốn chạy thời gian thực trên robot sẽ cần GPU hoặc mô hình nhỏ hơn.

## Dùng AI

Có sử dụng hỗ trợ từ AI (Claude Code) cho các công việc:

- Đọc và tổng hợp yêu cầu đề bài, quy tắc và tiêu chí chấm.
- Hỗ trợ viết code cho các phần TODO 1–9 (`camera.py`, `metrics.py`, `stereo.py`, `lidar.py`), chạy kiểm thử và chạy `run_all.py`.
- Tổng hợp số liệu từ `results.json` vào các bảng.
- Soạn thảo bản nháp trả lời cho các câu hỏi 1–6.
- Bonus A: cài `torch`/`transformers`, chạy Depth Anything V2 (relative, Metric Indoor, TUM) và soạn bản nháp mục Bonus.

Bản thân đã trực tiếp kiểm tra lại mã nguồn và nội dung câu trả lời, đối chiếu số liệu với các file kết quả đầu ra và tự quyết định lựa chọn cấu hình LiDAR (0.1 / 0.4).
