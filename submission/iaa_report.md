# Báo cáo đồng thuận (IAA) · v0 và v1

## IAA v0

- File: N67_clip_086_Duc.xml, N67_clip_086_hoa.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### Duc ↔ hoa

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| lane | polyline | 96 | 1 | 4 | 0,99 | 0,96 | 0,97 | 1,9 | 0,95 |
| road_curb | polyline | 48 | 42 | 2 | 0,53 | 0,96 | 0,69 | 4,1 | 0,69 |
| traffic_sign | rectangle | 43 | 0 | 85 | 1,00 | 0,34 | 0,50 | — | — |

F1 gộp (micro): **0,74**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 96 | 1,00 | tốt (≥ 0,8) |
| lane.color | 96 | 0,00 | cần sửa quy tắc (< 0,6) |
| traffic_sign.group | 43 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **0** trên 187 track-frame đã khớp → **0,00 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 96 | 2 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| lane.color | 96 | 2 | 47,9% | -0,345 | [-0,436; -0,265] | không dùng (< 0,667) |
| traffic_sign.group | 43 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| Duc | 0 | 278 | — |
| hoa | 0 | 230 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `N67_clip_086_Duc.xml` · `687882f7eccfd473c594cff89523fa8c1b03d0b80de31972c854a1795605104a`
- `N67_clip_086_hoa.xml` · `a9a3db7d5002dd92682a511bb2d4c2ae497cd67a113974595e7ea44f30053054`

## IAA v1

- File: N67_clip_086_Duc.xml, N67_clip_086_hoa.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### Duc ↔ hoa

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| lane | polyline | 100 | 0 | 0 | 1,00 | 1,00 | 1,00 | 2,1 | 0,94 |
| road_curb | polyline | 50 | 42 | 0 | 0,54 | 1,00 | 0,70 | 4,1 | 0,68 |
| traffic_sign | rectangle | 95 | 4 | 33 | 0,96 | 0,74 | 0,84 | — | — |

F1 gộp (micro): **0,86**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 100 | 1,00 | tốt (≥ 0,8) |
| lane.color | 100 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 95 | 0,71 | tạm được (0,6–0,8) |

ID switch: **0** trên 245 track-frame đã khớp → **0,00 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 100 | 2 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| lane.color | 100 | 2 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| traffic_sign.group | 95 | 2 | 85,3% | 0,706 | [0,538; 0,832] | chỉ cho kết luận thăm dò (0,667–0,800) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| Duc | 0 | 278 | — |
| hoa | 0 | 291 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `N67_clip_086_Duc.xml` · `9b983dc7c647c3a3de8fa129b5660c748b46d1d50f27be3f7d06c4deb89328b6`
- `N67_clip_086_hoa.xml` · `478cef7e04f6de4c8a6b8da77ae2faef600cb61976541c0b26016f5b0bfb5cc3`

## Phân tích bất đồng

**Phạm vi báo cáo hai vòng.** binh không nộp bản v1 clip_086 trước hạn, nên phần IAA v0 → v1 ở trên chỉ so cặp **Duc ↔ hoa** (cùng bí danh ở cả hai vòng). Số liệu v0 ba người (Duc, binh, hoa) giữ ở phần phân tích dưới đây.

**Thay đổi v0 → v1 (Duc ↔ hoa, clip_086).** F1 gộp 0,74 → 0,86; κ lane.color 0,00 → 1,00 và α lane.color −0,345 → 1,000 (sau CR-N67-01 / R-LANE-01); F1 traffic_sign 0,50 → 0,84 (recall 0,34 → 0,74); ID switch 0 → 0 / 100 track-frame; flicker 0 ở cả hai bản. Chưa cải thiện: F1 road_curb 0,69 → 0,70, vẫn 42 FP (vỉa hè trái chưa được hai bản xử lý giống nhau theo CR-N67-02); κ traffic_sign.group = 0,71, α = 0,706 [0,538; 0,832] → chỉ dùng thăm dò. Bản v1 của Duc trùng 276/278 hình với bản v0 và vẫn giữ biển #4 (check_tracks: 4 ứng viên QCV-21 ở f45–f48), nên phần lớn mức tăng đến từ bản v1 của hoa.

**Lưu ý về tính độc lập (v0).** Duc và binh bắt đầu từ cùng một nguồn pre-label rồi gán riêng; hoa gán tay từ đầu. 216/278 hình của Duc trùng tọa độ tuyệt đối với binh (khác nhau chủ yếu ở road_curb), nên số liệu cặp Duc ↔ binh (F1 0,99; lệch lane 0,0 px; kappa 1,00) phản ánh pre-label được giữ nguyên, **không** phải đồng thuận độc lập. Số đáng tin hơn là các cặp với hoa: F1 gộp 0,74 (Duc ↔ hoa) và 0,73 (binh ↔ hoa).

Ba bất đồng chính (mở hai bản trên CVAT ở cùng frame):

1. **clip_086 f0–f49 · lane.color · R-LANE-01 (đề xuất).** Vạch liền bên trái (x ≈ 166–588 px): Duc, binh gán `yellow`, hoa gán `white`. κ lane.color = 0,00 ở cả hai cặp có hoa; α = 0,247 (CI 95% [0,164; 0,312]) → không dùng. Ánh đèn đường ban đêm làm khó phân biệt sơn vàng/trắng; guideline v0 chưa có quy tắc màu vạch. Triage **B** → CR-N67-01.
2. **clip_086 f0–f48 · traffic_sign nhỏ · R-TRK-04.** Duc, binh gán 3 biển; hoa gán 1 (biển cấm #5, 12×11 px). Biển #4 của Duc/binh chỉ 10×6 px (dưới ngưỡng cạnh ngắn ≥ 10 px) và bị check_tracks báo nhảy 31–51 px ở f45–f48. F1 traffic_sign Duc ↔ hoa = 0,50 (recall 0,34). Biển #4: triage **A** (sai theo R-TRK-04); biển #3 (38×25 px): ngưỡng chưa rõ khi biển nằm xa, triage **B** → CR-N67-02.
3. **clip_086 f0–f49 · road_curb · R-TRK-02 / R-TRK-04.** hoa gán thêm vỉa hè trái (x 0–42 px, sát ngưỡng 40 px) mà hai bản kia không có → 42 FP, F1 road_curb 0,69. hoa để trống curb f41, lane f23–f25, curb f1–f2 mà không bật occluded (3 ứng viên QCV-24); binh tách vỉa hè phải thành 2 track (f0–f40, f39–f49) → 1 ID switch (0,53 / 100 track-frame với hoa). Triage **B** → CR-N67-02 (ngưỡng polyline), CR-N67-03 (che tạm thời).

Không đo được: `traffic_light.color` vì clip_086 không có đèn tín hiệu (0 cặp). Flicker = 0 ở cả ba annotator.
