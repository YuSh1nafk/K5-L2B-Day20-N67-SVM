# Changelog guideline v0 → v1

Mỗi dòng trỏ tới một đề xuất (CR) trong `cr_form.csv`. Coach cho phép nhóm tự viết guideline v1 (04/12/2026), không duyệt từng CR; cả 3 CR được áp dụng.

| Rule ID | Thay đổi (thêm / sửa / bỏ) | CR | Lý do (có số liệu) |
|---|---|---|---|
| R-LANE-01 | thêm | CR-N67-01 | κ lane.color = 0,00 (Duc ↔ hoa, binh ↔ hoa); α = 0,247, CI [0,164; 0,312], % thô 65,8% trên clip_086 v0 (EC-04) |
| R-TRK-04 | sửa: ngưỡng 10 → 12 px (rectangle), 40 → 100 px (polyline), đo bằng công cụ CVAT | CR-N67-02 | F1 traffic_sign Duc ↔ hoa = 0,50 (85 FN); F1 road_curb Duc ↔ hoa = 0,69 (42 FP); biển #4 10×6 px, vỉa hè trái ≈ 42 px (EC-05, EC-06, EC-07) |
| R-TRK-02 | sửa: che ≤ 5 frame giữ track, nội suy + occluded, không outside | CR-N67-03 | 3 ứng viên QCV-24 (hoa, f1–f2, f23–f25, f41); 1 ID switch do tách track vỉa hè (binh) (EC-02, EC-08) |
| R-TRK-01 | sửa phạm vi: chỉ áp cho ra khỏi khung; ca bị che chuyển sang R-TRK-02 | CR-N67-03 | Tránh mâu thuẫn với R-TRK-02 mới; cùng số liệu EC-08 |
