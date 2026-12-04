# Guideline v0 · Nhóm N67 · Road v2.0 · Ngày 04/12/2026

> Tối đa một trang. Chỉ gán phần tử đường, không gán xe, người. Gán mọi frame (0–49) ở **Track mode**.
> Bản nháp do AI soạn theo cho phép của Coach; nhóm đã đọc, kiểm frame ví dụ trên CVAT và chịu trách nhiệm nội dung.

## 1. Lớp cốt lõi (4 lớp) và lý do

| Lớp | Kiểu | Thuộc tính bắt buộc | Cách vẽ | Vì sao chọn (7 clip bắt buộc) |
|---|---|---|---|---|
| lane | polyline | position, style, color, kind | Theo **tâm** vạch sơn, từ điểm gần nhất tới điểm xa nhất còn thấy, ≥ 4 điểm | Thấy ở 4/7 clip (086, 002, 308, 357), là phần tử chính của overlap clip_086 |
| road_curb | polyline | — | Theo **đường tiếp giáp** mép vỉa hè/dải phân cách với mặt đường | Phần tử chính ở 3/7 clip theo metadata (152, 224, 227), thấy thêm ở clip_086 |
| traffic_sign | rectangle | group | Hộp ôm sát mặt biển, không gồm cột | Thấy ở 4/7 clip (086, 002, 308, 357), có pre-label YOLOE |
| traffic_light | rectangle | color, type | Hộp ôm sát thân đèn (cả các ô đèn) | 1/7 clip (002) nhưng có đổi màu đỏ → xanh, là thuộc tính đo kappa/α; pre-label có 4 track |

Không gán: stop_line, crosswalk, drivable, road_arrow, road_text (ít gặp hoặc tốn thời gian vẽ polygon trong 50 frame).

## 2. Năm quy tắc quan trọng nhất cho video

1. **[R-TRK-01] ID ổn định.** Khi cùng một phần tử biến mất (bị che, ra khỏi tầm) rồi xuất hiện lại trong **≤ 5 frame** (1 s), thì track phải giữ **cùng ID**, đánh dấu `outside` ở các frame vắng; vắng **> 5 frame** thì tạo track mới. Đạt: 0 ID switch do tách track. Dương: lane trái clip_086 f18→f24 giữ một ID. Âm: tạo ID mới cho cùng biển chỉ vì mờ 2 frame.
2. **[R-TRK-02] Khi bị che.** Khi phần tử bị xe/người che, thì vẽ **phần còn thấy** nếu thấy **≥ 50 %** và bật `occluded`; thấy **< 50 %** thì đặt `outside` (theo R-TRK-01 nếu ≤ 5 frame). Đạt: không vẽ hình đoán cho phần bị che. Dương: road_curb phải clip_086 khi bị xe máy đỗ che (từ ~f36). Âm: kéo polyline curb xuyên qua xe đỗ.
3. **[R-TRK-03] Kết thúc track.** Khi phần tử ra khỏi khung hình hoặc nhỏ hơn ngưỡng ở R-TRK-04 trong **≥ 3 frame liên tiếp**, thì đặt `outside` tại **frame đầu tiên** của đoạn đó. Đạt: lệch frame kết thúc giữa annotator ≤ 2 frame. Dương: biển trên cầu vượt clip_002 kết thúc khi xe đi qua dưới cầu. Âm: kéo track tới f49 dù đối tượng đã ra khỏi khung.
4. **[R-TRK-04] Bắt đầu track mới.** Khi phần tử lần đầu đạt ngưỡng nhìn thấy, thì bắt đầu track tại **frame đầu tiên** đạt ngưỡng: rectangle có **cạnh ngắn ≥ 10 px**; polyline (lane, curb) có **chiều dài thấy ≥ 40 px**. Đạt: không gán đối tượng dưới ngưỡng; lệch frame bắt đầu ≤ 2 frame. Dương: biển cảnh báo tam giác clip_357 ~f25. Âm: gán biển xanh xa ở clip_086 khi cạnh < 10 px.
5. **[R-LIGHT-01] Thuộc tính đổi theo thời gian.** Khi đèn đổi trạng thái, thì `color` phải đổi tại **frame đầu tiên** ô đèn mới sáng rõ và trạng thái đó kéo dài **≥ 3 frame**; nhấp nháy < 3 frame giữ màu cũ; không nhìn rõ ô sáng thì `unknown`. Lane đổi `style` (solid ↔ dashed) thì **kết thúc track và mở track mới** (thuộc tính lane không đổi được trong track). Đạt: 0 flicker; kappa `color` ≥ 0,8. Dương: clip_002 đèn đỏ ở f0, xanh ở f49. Âm: để màu đèn thay đổi đỏ→xanh→đỏ trong 2 frame do lóa.

Quy ước thuộc tính: `lane.position` tính theo xe ghi hình — L1/R1 là vạch gần nhất bên trái/phải, L2/R2 vạch kế tiếp, còn lại `other`. `traffic_sign.group`: tròn viền đỏ = prohibitory, tròn nền xanh = mandatory, tam giác = warning, chữ nhật xanh = information, biển phụ dưới biển chính = supplementary.

## 3. Ca chưa rõ (để ngỏ, ghi vào edge_cases.csv)

- Vạch làn mờ hoặc bị lóa đèn ban đêm (clip_086): có gán khi chỉ thấy đứt quãng?
- Mép vỉa hè bị xe máy đỗ che kín nhiều đoạn (clip_086 từ ~f36): một track hay nhiều track?
- Biển trên cầu vượt và đèn nhìn nghiêng (clip_002): đèn không thấy mặt có gán `unknown` hay bỏ?
