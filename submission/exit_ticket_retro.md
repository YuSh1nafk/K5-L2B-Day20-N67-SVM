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

## Retro nhóm (3 điểm)

1. Bước nào trong quy trình nhóm muốn giữ lại? Vì sao?
2. Bước nào khiến nhóm mất thời gian hoặc bất đồng nhiều nhất? Nêu một tình huống cụ thể.
3. Lần sau nhóm sẽ đổi việc gì và ai sẽ phụ trách?
