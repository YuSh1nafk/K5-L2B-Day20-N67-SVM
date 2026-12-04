# Báo cáo đồng thuận (IAA)

- File: N67_clip_086_Duc.xml, N67_clip_086_binh.xml, N67_clip_086_hoa.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

## Duc ↔ binh

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| lane | polyline | 100 | 0 | 0 | 1,00 | 1,00 | 1,00 | 0,0 | 1,00 |
| road_curb | polyline | 49 | 3 | 1 | 0,94 | 0,98 | 0,96 | 6,1 | 0,51 |
| traffic_sign | rectangle | 128 | 0 | 0 | 1,00 | 1,00 | 1,00 | — | — |

F1 gộp (micro): **0,99**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 100 | 1,00 | tốt (≥ 0,8) |
| lane.color | 100 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 128 | 1,00 | tốt (≥ 0,8) |

ID switch: **1** trên 277 track-frame đã khớp → **0,36 / 100 track-frame**

## Duc ↔ hoa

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

## binh ↔ hoa

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| lane | polyline | 96 | 1 | 4 | 0,99 | 0,96 | 0,97 | 1,9 | 0,95 |
| road_curb | polyline | 48 | 42 | 4 | 0,53 | 0,92 | 0,68 | 5,9 | 0,52 |
| traffic_sign | rectangle | 43 | 0 | 85 | 1,00 | 0,34 | 0,50 | — | — |

F1 gộp (micro): **0,73**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 96 | 1,00 | tốt (≥ 0,8) |
| lane.color | 96 | 0,00 | cần sửa quy tắc (< 0,6) |
| traffic_sign.group | 43 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **1** trên 187 track-frame đã khớp → **0,53 / 100 track-frame**

## Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 3 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 100 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| lane.color | 100 | 3 | 65,8% | 0,247 | [0,164; 0,312] | không dùng (< 0,667) |
| traffic_sign.group | 128 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

## Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| Duc | 0 | 278 | — |
| binh | 0 | 280 | — |
| hoa | 0 | 230 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.
