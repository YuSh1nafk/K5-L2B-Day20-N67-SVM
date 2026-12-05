# Memo quyết định (5 dòng)

Nhóm: N67 Guideline: v1 Ngày: 05/12/2026
Mẫu kiểm: 80 nhãn (≥ 60) trên 5/7 clip bắt buộc (clip_086 từ team-gold, clip_002, clip_152, clip_357, clip_308; 16 nhãn mỗi clip) · lỗi nặng: 0 · lỗi chính: 17/80 = 21,2% (QCV-24, R-TRK-04: nhãn dưới ngưỡng 12 px / 100 px liên tục ≥ 3 frame) · lỗi nhẹ: 0. Phiếu đã đối chiếu video trên CVAT và đo ngưỡng từ XML v1; clip_224, clip_227 chưa có mẫu vì thiếu XML v1 của binh.
Đồng thuận (overlap clip_086, cặp Duc ↔ hoa): F1 0,74 → 0,86, kappa lane.color 0,00 → 1,00, α lane.color −0,345 → 1,000 (CI [1,000; 1,000]), α traffic_sign.group v1 0,706 (CI [0,538; 0,832]), ID switch/100 track-frame 0,00 → 0,00. So với team-gold: F1 Duc 0,85 (14,9/15), hoa 1,00 (15,0/15), trung bình 14,95/15; team-gold dựng từ bản v1 của hoa rồi sửa vạch R1 ở 43/50 frame, nên F1 của hoa thiên cao.
Quyết định: ↻ Rework — lý do: lỗi chính 17/80 = 21,2% > 5%; thêm 11/80 nhãn lane sai hoặc trùng position theo R-LANE-01 (clip_357 f32–f44 gán L1 khi x mép dưới 679–856 px; clip_308 3 vạch cùng L1). Bản v1 của Duc còn F1 road_curb 0,70 (42 FN) và F1 traffic_sign 0,84 (33 FP) so với gold.
Rủi ro còn lại: 4/7 clip bắt buộc quay ban đêm (086, 002, 152, 227 theo clip_metadata.csv); 2/7 clip (224, 227) chưa có XML v1 và chưa kiểm QC; gold_report.md chưa có phần QC tự động vì script cần đủ XML v1 của 7 clip.
