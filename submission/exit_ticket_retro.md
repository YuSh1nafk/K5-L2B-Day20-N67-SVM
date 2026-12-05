# Exit ticket và retro · Day 20

Nếu Coach thu trong repo, sao chép mẫu vào `submission/exit_ticket_retro.md`. Mỗi thành viên điền phần tự chấm dưới tên tài khoản GitHub của mình. Nhóm trả lời retro một lần. Nếu Coach phát form, dùng câu hỏi và nơi nộp do Coach cung cấp.

## Tự chấm (7 điểm)

1. Chỉ số đồng thuận nào thay đổi rõ nhất từ v0 sang v1? Ghi cả hai giá trị.
2. Quy tắc hoặc ca biên nào khó xử lý nhất? Ghi Rule ID hoặc CR ID và một clip/frame minh họa.
3. Nhóm quyết định Release, Hold hay Rework? Dẫn cỡ mẫu và số liệu QC giải thích quyết định.

### letuananhcntt05-star · TV5 Reviewer / QA

1. κ lane.color trên clip_086 (cặp Duc ↔ hoa) thay đổi rõ nhất: **0,00 → 1,00**; α lane.color −0,345 → 1,000. Nguyên nhân là quy tắc mới R-LANE-01 (CR-N67-01) thống nhất cách chọn màu vạch ban đêm. F1 gộp cùng cặp tăng 0,74 → 0,86.
2. Khó nhất là **R-TRK-04** (ngưỡng bắt đầu track, CR-N67-02): biển và đèn ở xa nằm sát ngưỡng 12 px nên người gán vẫn vẽ khi còn quá nhỏ. Ví dụ clip_002 đèn #12 chỉ rộng 5–6 px ở f18 và f45 mà vẫn được gán. Cả 17/17 lỗi chính trong phiếu QC đều thuộc quy tắc này.
3. **↻ Rework.** Mẫu QC 80 nhãn trên 5/7 clip (16 nhãn mỗi clip, clip_086 lấy từ team-gold): 0 lỗi nặng, 17 lỗi chính = 21,2% > ngưỡng 5%, 0 lỗi nhẹ. Thêm 11/80 nhãn lane sai hoặc trùng position theo R-LANE-01 (clip_357, clip_308).

### HoaNguyen1903 · TV2 Annotator A1

1. Chỉ số thay đổi rõ nhất trên `clip_086` (cặp Duc ↔ hoa) là **κ `lane.color`: 0,00 → 1,00** và **α `lane.color`: −0,345 → 1,000** (CI `[1,000; 1,000]`) nhờ quy tắc `R-LANE-01` (`CR-N67-01`) thống nhất chọn màu vạch ban đêm; đồng thời **F1 gộp** tăng **0,74 → 0,86**.
2. Quy tắc khó xử lý nhất là **`R-TRK-04`** (`CR-N67-02`, ngưỡng `≥ 12 px` cho rectangle và `≥ 100 px` cho polyline): đèn/biển ở xa nằm sát ngưỡng nên dễ gán quá sớm hoặc giữ quá lâu, ví dụ trên `clip_002` đèn `#12` ở `f18` và `f45` chỉ rộng `5–6 px` vẫn bị gán (cả `17/17` lỗi chính trong phiếu QC đều thuộc quy tắc này).
3. Nhóm quyết định **↻ Rework**. Cỡ mẫu QC là **80 nhãn** (`≥ 60`) trên 5/7 clip bắt buộc (16 nhãn/clip, `clip_086` lấy từ `team-gold`): **0 lỗi nặng**, **17 lỗi chính = 21,2%** (> ngưỡng 5%), **0 lỗi nhẹ**, kèm `11/80` nhãn `lane` sai hoặc trùng `position` theo `R-LANE-01` (`clip_357`, `clip_308`).
### YuSh1nafk · TV1 Leader / guideline owner

1. κ lane.color trên clip_086 (cặp Duc ↔ hoa) thay đổi rõ nhất: **0,00 (96 cặp, v0) → 1,00 (100 cặp, v1)**; α lane.color −0,345 → 1,000. R-LANE-01 (CR-N67-01): chọn màu ở frame vạch sáng rõ nhất, xác định position theo x mép dưới < 640 px / ≥ 640 px. Mục tiêu ghi trong CR là κ ≥ 0,8, và v1 đạt. Cùng vòng này F1 traffic_sign tăng 0,50 → 0,84 (recall 0,34 → 0,74).
2. Khó nhất là **R-TRK-04** (CR-N67-02). Đã nâng ngưỡng 10 → 12 px cho rectangle và 40 → 100 px cho polyline, nhưng road_curb gần như không đổi: F1 0,69 → 0,70 và vẫn 42 FP. Nguyên nhân là vỉa hè trái clip_086 f0–f49 (x 0–42 px) vẫn được hai người xử lý khác nhau. QC còn tìm thấy 17/17 lỗi chính thuộc quy tắc này, ví dụ clip_002 đèn #12 chỉ rộng 5–6 px ở f18 và f45. Có ngưỡng rồi nhưng người gán vẫn ước lượng bằng mắt; v2 cần thêm bước đo và ảnh ví dụ.
3. **↻ Rework.** Mẫu QC 80 nhãn trên 5/7 clip: 0 lỗi nặng, 17 lỗi chính = 21,2% > ngưỡng 5%, 0 lỗi nhẹ. Ngoài ra còn 11/80 nhãn lane sai hoặc trùng position theo R-LANE-01 (clip_357 f32–f44, clip_308). Như vậy 28/80 nhãn có vấn đề đều liên quan đến hai quy tắc đã viết (R-TRK-04, R-LANE-01), nên phải sửa cách diễn đạt trong guideline trước khi gán lại.

### entity-solo · TV3 Annotator A2

1. Theo báo cáo hiện tại của nhóm, κ `lane.color` trên `clip_086` của cặp Đức ↔ Hoa thay đổi từ **0,00 ở v0 lên 1,00 ở v1**. Báo cáo này chưa tính bản v1 của mình, nên số liệu cần cập nhật sau khi nhóm nhận XML.
2. Mình thấy khó nhất là **R-TRK-02**, xử lý vỉa hè bị che. Ở `clip_224` khoảng frame 17–19, vỉa hè bên trái bị xe buýt che và nằm sát mép ảnh; mình phải phân biệt khi nào giữ track với `occluded` và khi nào đặt `outside`. Trường hợp này bị che lâu nên track được đặt `outside` từ frame 19.
3. Nhóm hiện quyết định **↻ Rework**: mẫu QC có **80 nhãn trên 5/7 clip**, trong đó **17 lỗi chính (21,2%)**, vượt ngưỡng 5%. Phiếu hiện chưa có mẫu của `clip_224` và `clip_227`, nên kết quả cần cập nhật sau khi kiểm thêm.

## Retro nhóm (3 điểm)

1. Bước nào trong quy trình nhóm muốn giữ lại? Vì sao?
2. Bước nào khiến nhóm mất thời gian hoặc bất đồng nhiều nhất? Nêu một tình huống cụ thể.
3. Lần sau nhóm sẽ đổi việc gì và ai sẽ phụ trách?

**Trả lời của nhóm:**

1. **Giữ chuỗi IAA v0 → edge case → CR → guideline v1, mỗi bước kèm số liệu.** Từ một clip overlap (clip_086), nhóm ghi được 9 edge case (EC-01…EC-09), rút ra 3 CR và sửa 4 Rule ID. Chỉ sau một vòng, F1 gộp tăng 0,74 → 0,86 và κ lane.color 0,00 → 1,00. Mỗi CR đều có ngưỡng đạt đo được (ví dụ κ ≥ 0,8; 0 ứng viên QCV-24), nên nhóm kiểm tra được quy tắc có hiệu quả hay không.
2. **Tốn thời gian nhất là xác định số đồng thuận nào đáng tin.** Ở v0, Duc và binh bắt đầu từ cùng một pre-label nên 216/278 hình trùng tọa độ. Cặp này cho F1 0,99 và κ 1,00, nhưng đó không phải đồng thuận độc lập, nên nhóm phải phân tích lại chỉ dựa trên các cặp có hoa (F1 0,74 và 0,73). Sang v1, binh không nộp kịp: IAA hai vòng chỉ còn cặp Duc ↔ hoa, và 2/7 clip (clip_224, clip_227) chưa có XML v1 nên chưa được QC. Bản v1 của Duc trùng 276/278 hình với v0.
3. **Lần sau nhóm đổi ba việc:**
   - (a) Clip overlap được gán tay từ đầu, không dùng chung pre-label, để IAA phản ánh đồng thuận thật. Người phụ trách: TV1 (YuSh1nafk), khi chia việc.
   - (b) Đặt hạn nội bộ nộp XML v1 trước hạn lớp, và kiểm tra đủ 7/7 clip trước khi chạy QC. Người phụ trách: TV5 (letuananhcntt05-star).
   - (c) Guideline v2 thêm bước đo bằng ruler của CVAT và ảnh ví dụ cho R-TRK-04, R-LANE-01, vì hai quy tắc này chiếm 28/80 nhãn có vấn đề trong QC. Người phụ trách: TV1 (YuSh1nafk), mở CR mới trước khi sửa.
