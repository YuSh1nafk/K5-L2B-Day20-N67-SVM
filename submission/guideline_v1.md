# Guideline v1 · Nhóm N67 · Road v2.0 · Ngày 04/12/2026

> Tối đa một trang. Chỉ gán phần tử đường, không gán xe, người. Gán mọi frame (0–49) ở **Track mode**.
> Bản nháp do AI soạn từ v0 + CR-N67-01/02/03 theo cho phép của Coach; nhóm đã đọc, kiểm frame ví dụ trên CVAT và chịu trách nhiệm nội dung.
> Thay đổi so với v0 đánh dấu **[v1]**; chi tiết và số liệu ở `changelog.md`.

## 1. Lớp cốt lõi (4 lớp, giữ nguyên từ v0)

| Lớp | Kiểu | Thuộc tính bắt buộc | Cách vẽ | Vì sao chọn (7 clip bắt buộc) |
|---|---|---|---|---|
| lane | polyline | position, style, color, kind | Theo **tâm** vạch sơn, từ điểm gần nhất tới điểm xa nhất còn thấy, ≥ 4 điểm | Thấy ở 4/7 clip (086, 002, 308, 357), là phần tử chính của overlap clip_086 |
| road_curb | polyline | — | Theo **đường tiếp giáp** mép vỉa hè/dải phân cách với mặt đường | Phần tử chính ở 3/7 clip theo metadata (152, 224, 227), thấy thêm ở clip_086 |
| traffic_sign | rectangle | group | Hộp ôm sát mặt biển, không gồm cột | Thấy ở 4/7 clip (086, 002, 308, 357), có pre-label YOLOE |
| traffic_light | rectangle | color, type | Hộp ôm sát thân đèn (cả các ô đèn) | 1/7 clip (002) nhưng có đổi màu đỏ → xanh, là thuộc tính đo kappa/α; pre-label có 4 track |

Không gán: stop_line, crosswalk, drivable, road_arrow, road_text.

## 2. Quy tắc cho video

1. **[R-TRK-01] ID ổn định.** Khi cùng một phần tử **ra khỏi khung hình** rồi xuất hiện lại trong **≤ 5 frame** (1 s), thì track phải giữ **cùng ID**, đặt `outside` ở các frame vắng; vắng **> 5 frame** thì tạo track mới. **[v1]** Ca bị che **không** dùng quy tắc này mà theo R-TRK-02. Đạt: 0 ID switch do tách track.
2. **[R-TRK-02] Khi bị che. [v1]** Khi phần tử bị che tạm thời **≤ 5 frame liên tiếp**, thì giữ track liên tục, vẽ vị trí **nội suy** và bật `occluded` ở các frame bị che; **không** đặt `outside`, **không** mở track mới. Chỉ đặt `outside` khi bị che **> 5 frame** hoặc ra khỏi khung. Đạt: 0 ứng viên QCV-24, 0 ID switch do tách track. Dương: vỉa hè phải clip_086 f36–f48 bị xe máy đỗ che → một track, bật occluded. Âm: tách vỉa hè thành hai track f0–f40 và f39–f49.
3. **[R-TRK-03] Kết thúc track.** Khi phần tử ra khỏi khung hình hoặc nhỏ hơn ngưỡng ở R-TRK-04 trong **≥ 3 frame liên tiếp**, thì đặt `outside` tại **frame đầu tiên** của đoạn đó. Đạt: lệch frame kết thúc giữa annotator ≤ 2 frame.
4. **[R-TRK-04] Bắt đầu track mới. [v1]** Khi phần tử lần đầu xuất hiện, thì bắt đầu track tại **frame đầu tiên** rectangle có **cạnh ngắn ≥ 12 px** và polyline có **chiều dài thấy ≥ 100 px**, **đo bằng ruler / kích thước hộp trong CVAT**, không ước lượng bằng mắt. Đạt: lệch frame bắt đầu ≤ 2 frame giữa annotator. Âm: biển #4 clip_086 (10×6 px) và vỉa hè trái clip_086 (≈ 42 px) → **không gán**.
5. **[R-LIGHT-01] Thuộc tính đổi theo thời gian.** Khi đèn đổi trạng thái, thì `color` phải đổi tại **frame đầu tiên** ô đèn mới sáng rõ và trạng thái đó kéo dài **≥ 3 frame**; nhấp nháy < 3 frame giữ màu cũ; không nhìn rõ ô sáng thì `unknown`. Lane đổi `style` (solid ↔ dashed) thì kết thúc track và mở track mới. Đạt: 0 flicker; kappa `color` ≥ 0,8.
6. **[R-LANE-01] Màu và vị trí vạch làn. [v1]** Khi xác định thuộc tính lane, thì `color` phải lấy theo **frame vạch được chiếu sáng rõ nhất** trong track: `yellow` nếu ở frame đó vạch có sắc vàng khác rõ vạch trắng kề bên; không phân biệt được thì `other`. `position` xác định tại **mép dưới ảnh**: vạch gần nhất có x < 640 px là **L1**, x ≥ 640 px là **R1**; vạch kế tiếp là L2/R2. Đạt: κ lane.color ≥ 0,8; 0 track hai vạch cùng position. Ví dụ: vạch liền trái clip_086 (x 166–588 px) → L1, màu theo frame sáng nhất.

Quy ước `traffic_sign.group` (giữ từ v0): tròn viền đỏ = prohibitory, tròn nền xanh = mandatory, tam giác = warning, chữ nhật xanh = information, biển phụ dưới biển chính = supplementary.

## 3. Ca còn để ngỏ

- EC-03 · clip_002 f0–25: đèn dưới cầu vượt nhìn nghiêng. Tạm theo R-LIGHT-01 (`unknown` khi không rõ ô sáng); chưa có CR.
