# Memo quyết định (5 dòng)

Nhóm: N67 Guideline: v1 Ngày: 05/12/2026
Mẫu kiểm: 64 nhãn (≥ 60) trên 4/7 clip bắt buộc (clip_002, clip_152, clip_357, clip_308; 16 nhãn mỗi clip) · lỗi nặng: 0 · lỗi chính: 16/64 = 25,0% (QCV-24, R-TRK-04: nhãn dưới ngưỡng 12 px / 100 px liên tục ≥ 3 frame) · lỗi nhẹ: 0. Phiếu đã đối chiếu video trên CVAT và đo ngưỡng từ XML v1; clip_086, clip_224, clip_227 chưa có mẫu vì thiếu team-gold và XML v1 của binh.
Đồng thuận (overlap clip_086, cặp Duc ↔ hoa): F1 0,74 → 0,86, kappa lane.color 0,00 → 1,00, α lane.color −0,345 → 1,000 (CI [1,000; 1,000]), α traffic_sign.group v1 0,706 (CI [0,538; 0,832]), ID switch/100 track-frame 0,00 → 0,00.
Quyết định: ↻ Rework — lý do: lỗi chính 16/64 = 25,0% > 5%; thêm 11/64 nhãn lane sai hoặc trùng position theo R-LANE-01 (clip_357 f32–f44 gán L1 khi x mép dưới 679–856 px; clip_308 3 vạch cùng L1). Chưa có gold_report.md vì thiếu team-gold.
Rủi ro còn lại: 4/7 clip bắt buộc quay ban đêm (086, 002, 152, 227 theo clip_metadata.csv); 4 ứng viên QCV-21 đã xem video, là cùng một biển (đạt); 3/7 clip (086 bản gold, 224, 227) chưa được kiểm QC.
