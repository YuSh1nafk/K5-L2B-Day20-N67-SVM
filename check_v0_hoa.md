# Kiểm track tự động: N67_clip_086_hoa.xml

5 track, 230 track-frame, 50 frame.

Đây là **ứng viên**, chưa phải lỗi: reviewer mở CVAT xác nhận từng dòng rồi mới ghi vào Phiếu QC 2.

| Mã | Mức | Số ứng viên |
|---|---|---|
| QCV-21 | chính | 0 |
| QCV-22 | chính | 0 |
| QCV-23 | nhẹ | 1 |
| QCV-24 | chính | 3 |

| Mã | Mức | Track | Lớp | Frame | Chi tiết |
|---|---|---|---|---|---|
| QCV-23 | nhẹ | #1 | lane | f48 | polyline nhảy không đo được (hai frame gần như không chồng nhau) từ f47 sang f48 (ngưỡng 10 px) |
| QCV-24 | chính | #0 | road_curb | f41 | track vắng f41–f41 rồi quay lại, không đánh occluded: nếu bị che thì giữ track và bật occluded |
| QCV-24 | chính | #1 | lane | f23 | track vắng f23–f25 rồi quay lại, không đánh occluded: nếu bị che thì giữ track và bật occluded |
| QCV-24 | chính | #3 | road_curb | f1 | track vắng f1–f2 rồi quay lại, không đánh occluded: nếu bị che thì giữ track và bật occluded |
