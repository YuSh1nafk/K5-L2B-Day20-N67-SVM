# Kế hoạch nhóm N67 · Day 20 Road/SVM

> Thay `TV1`…`TV5` bằng tài khoản GitHub thật, rồi chép vai sang [TEAM.md](TEAM.md).
> Quy tắc buổi: mọi quyết định ghi lại · không sửa guideline miệng (chỉ qua CR) · mọi kết luận kèm số liệu.
> Lệnh Windows chạy trong **PowerShell tại thư mục gốc repo**. Dùng `py` thay cho `python3`.

## 0. Phân vai và quy ước tên

| Thành viên | Vai vòng 1 | Bí danh (không dấu, chữ thường, không `_`) | Clip riêng phụ trách |
|---|---|---|---|
| TV1 | Guideline owner + Data lead | — | — |
| TV2 | Annotator A1 | `<bd1>` ví dụ `an` | clip_002, clip_152 |
| TV3 | Annotator A2 | `<bd2>` ví dụ `binh` | clip_224, clip_227 |
| TV4 | Annotator A3 | `<bd3>` ví dụ `chi` | clip_308, clip_357 |
| TV5 | Reviewer / QA | — | — |

- Overlap clip **clip_086** do A1, A2, A3 gán **độc lập**. Stretch clip_089, clip_289 là tùy chọn, không tính điểm.
- Tên XML: `N67_<clip>_<bí danh>.xml`, ví dụ `N67_clip_086_an.xml`. Bản phân xử dùng `N67_clip_086_team-gold.xml`.
- **Mỗi người giữ một bí danh từ v0 đến v1.**
- Xuất CVAT luôn theo một cách: **Actions → Export task dataset → CVAT for video 1.1**, tắt *Save images*, giải nén và chỉ lấy `annotations.xml` rồi đổi tên.

## 0b. Quy ước khi mỗi người dùng CVAT local

Script so các XML theo tên video nguồn, kích thước, số frame, tên task và **ID task**. Mỗi người làm đúng các điểm sau để bản xuất so được với nhau.

| # | Quy ước | Vì sao |
|---|---|---|
| 1 | Mỗi người tạo project trên CVAT của mình, vào **Labels → Raw**, dán **nguyên văn** `cvat/labels.json` từ repo. Không thêm, sửa hay đổi tên nhãn hoặc thuộc tính trên giao diện. | Tên lớp và giá trị thuộc tính phải giống hệt nhau thì mới tính được F1 và kappa. |
| 2 | Dùng đúng file video TV1 gửi, **giữ tên `clip_086.mp4`**, không nén lại, không cắt, không đổi tên. | Script báo lỗi nếu tên video nguồn, kích thước hoặc số frame lệch nhau. |
| 3 | Khi tạo task, không chỉnh *Advanced configuration*: không đặt Start/Stop frame, Frame step hay Chunk. Kiểm task có đủ **50 frame (0–49)**. | Số frame phải bằng 50 ở mọi bản xuất. |
| 4 | Đặt tên task overlap là `N67_clip_086_<bí danh>`, tên task clip riêng là `clip_xxx`. | Script nhận diện clip qua tên task và tên file. |
| 5 | **ID task overlap phải khác nhau giữa 3 người.** Ngay sau khi tạo task, xem số trên URL `…/tasks/<id>` và báo vào chat nhóm. Thứ tự tạo trên CVAT mới cài: **TV2** tạo task clip_086 trước (id 1), rồi 2 clip riêng. **TV3** tạo 2 clip riêng trước, rồi clip_086 (id 3). **TV4** tạo 2 clip riêng, 1 clip stretch, rồi clip_086 (id 4). **TV5** tạo task team-gold sau cùng và chọn ID khác 1, 3, 4. Nếu vẫn trùng, tạo lại task để có ID mới. **Không sửa ID bằng tay trong XML.** | Script từ chối các bản xuất có cùng ID task. |
| 6 | Đặt đồng hồ máy đúng giờ Việt Nam. Chỉ tạo task sau giờ bắt đầu phiên. | Thời điểm tạo task trong XML được dùng để kiểm. |
| 7 | Export: **Actions → Export task dataset → CVAT for video 1.1**, tắt Save images, lấy `annotations.xml` rồi đổi tên thành `N67_<clip>_<bí danh>.xml`. Lưu riêng bản v0 trước khi sửa sang v1. | Đúng định dạng và tên file mà script đọc. |
| 8 | **Không gửi XML clip_086 cho nhau trong vòng 1.** Gửi thẳng cho TV1 qua tin nhắn riêng. TV1 chỉ commit cả 3 bản v0 khi đủ 3 người. | Giữ tính độc lập cho IAA v0. |
| 9 | Ở Task 6, TV5 dựng team-gold trên CVAT của mình: tạo task mới với **cùng `clip_086.mp4`**, rồi **Upload annotations** một XML v1. XML của CVAT khác máy vẫn nạp được vì tọa độ tính theo frame. | Không cần dùng chung server. |

**Tránh conflict Git:** mỗi file chỉ có một người được sửa, như bảng dưới. Luôn chạy `git pull --rebase` trước khi commit, và chỉ `git add` đúng file của mình.

| File | Người được sửa |
|---|---|
| `guideline_v0.md`, `guideline_v1.md`, `changelog.md`, `cr_form.csv`, `TEAM.md`, `plan.md`, `submission/cvat_export/`, `submission/prelabel/` | TV1 |
| `edge_cases.csv`, `qc2_sheet.csv`, `iaa_report.md`, `gold_report.md`, `decision.md` | TV5 |
| XML của mình | gửi cho TV1, không tự commit |

---

## TASK 1 · Guideline v0 (20′) ← đang làm

Làm theo đúng thứ tự dưới đây. Các bước cùng số (ví dụ 1.4a và 1.4b) chạy song song.

### Bước 1.1 · Kiểm clip trên máy (TV1 · PowerShell · 2′)
1. Chép 30 clip của Coach vào `data\clips\`, giữ nguyên tên.
2. Chạy:
   ```powershell
   py -m svmlab.session assign --team N67 --code "D20-AI20k" --pool data/pool.txt --clips-dir data/clips --out submission/session.md
   ```
3. Đạt khi lệnh không báo thiếu hoặc thừa clip và bảng phân clip giữ nguyên (overlap clip_086).

### Bước 1.2 · Tạo project CVAT local (TV2, TV3, TV4, TV5 · mỗi người trên máy mình · 2′)
1. **Projects → + → Create a new project**, tên `N67-Day20`.
2. Ở **Labels**, chọn tab **Raw** và dán toàn bộ nội dung `cvat/labels.json` → **Done** → **Submit & Open**.
3. Kiểm có đủ 9 lớp Road v2.0 và không có lớp xe hay người.

### Bước 1.3 · Tạo task (TV2, TV3, TV4 · CVAT local · 4′)
Chỉ tạo task **sau giờ bắt đầu phiên**. Tạo theo đúng thứ tự ở quy ước số 5 (mục 0b) để ID task overlap không trùng.

| Người | Thứ tự tạo task | ID task overlap dự kiến |
|---|---|---|
| TV2 | `N67_clip_086_<bd1>` → `clip_002` → `clip_152` | 1 |
| TV3 | `clip_224` → `clip_227` → `N67_clip_086_<bd2>` | 3 |
| TV4 | `clip_308` → `clip_357` → `clip_289` (stretch) → `N67_clip_086_<bd3>` | 4 |

Sau khi tạo xong:
1. Mở task và kiểm đủ **50 frame** (frame 0–49).
2. Báo ID task overlap (số trên URL) vào chat nhóm.
3. TV5 tạo sẵn project để dùng cho team-gold ở Task 6.

### Bước 1.4 · Xem clip và đếm lớp (6′, song song)
- **1.4a · TV2, TV3, TV4:** mở task clip riêng của mình trong CVAT, chỉ xem, chưa gán. Đếm từng lớp Road v2.0 xuất hiện (số đối tượng, khoảng frame). Ghi các frame khó: đèn đổi màu, bị che, vạch mờ, đêm.
- **1.4b · TV5:** xem clip_086 rồi báo **danh sách lớp và số đối tượng**. Chỉ xem, không gán, không bàn chi tiết nhãn với A1–A3.
- Mỗi người điền dòng của mình vào **Bảng đếm lớp** ở cuối file này.

### Bước 1.5 · Họp chọn 4–5 lớp (cả nhóm · 3′)
1. Nhìn bảng đếm, ưu tiên lớp có trên clip_086, vì F1 chấm trên clip này, và lớp xuất hiện ở nhiều clip bắt buộc.
2. **TV1** điền bảng mục 1 trong `submission/guideline_v0.md`: lớp, kiểu shape, thuộc tính bắt buộc, lý do có số (ví dụ "road_curb là phần tử chính ở 3/7 clip").
3. Từ đây, cả hai vòng chỉ gán các lớp đã chọn.

### Bước 1.6 · Nháp quy tắc và gán thử (6′, song song)
Khuôn: `[R-<NHÓM>-<số>] Khi <kịch bản>, thì <lớp | thuộc tính | hình học> phải <hành vi>, đạt <tiêu chí đo được>.` NHÓM là LANE, LIGHT, SIGN, MARK, TRK hoặc AMB, ví dụ `R-TRK-01`.

| Ai | Nháp quy tắc | Gán thử 3 frame (0, 25, 49) ở đâu |
|---|---|---|
| TV2 | Quy tắc 1 · ID ổn định; quy tắc 2 · khi bị che | task `clip_002` |
| TV3 | Quy tắc 3 · kết thúc track; quy tắc 4 · bắt đầu track mới | task `clip_227` |
| TV4 | Quy tắc 5 · thuộc tính đổi theo thời gian | task `clip_308` |

- Gán ở **Track mode** (chọn shape → **Track**), chỉ dùng các lớp đã chọn.
- Mỗi quy tắc cần một ví dụ dương và một ví dụ âm có clip + frame. Gửi nháp cho TV1 qua chat nhóm.
- Mọi chỗ phân vân thì ghi lại để làm edge case ở bước 1.7.

### Bước 1.7 · Ghi edge case (TV2–TV4 gửi, TV5 gom · 2′)
- File: `submission/edge_cases.csv`, cần **≥ 3 dòng**. Cột: `ec_id,clip,frame,description,choices,triage,rule_id,cr_id,status`
- Mẫu một dòng (thay `…` bằng nội dung thật):
  `EC-01,clip_002,…,<mô tả>,<lựa chọn A | B>,,R-LIGHT-01,,open`

### Bước 1.8 · Soát quy tắc (TV5 → TV1 · 2′)
TV5 kiểm từng quy tắc:
- đúng khuôn `Khi… thì… phải… đạt…`;
- tiêu chí đo được (px, số frame, %);
- có frame minh họa;
- Rule ID không trùng.

TV1 sửa theo góp ý. **Chỉ TV1 ghi vào file guideline.**

### Bước 1.9 · Chốt và lưu (TV1 · 2′)
1. Kiểm `guideline_v0.md` dài **≤ 1 trang**, có 4–5 lớp kèm lý do có số, 5 quy tắc có Rule ID và mục "Ca chưa rõ".
2. Xuất PDF: mở bản xem trước Markdown (VS Code: `Ctrl+Shift+V`) hoặc trình duyệt → `Ctrl+P` → *Save as PDF* → `submission/guideline_v0.pdf`.
3. Điền Level học, tài khoản và vai vào `TEAM.md`, rồi commit:
   ```powershell
   git add -- TEAM.md plan.md submission/
   git diff --cached --name-only
   git commit -m "Task 1: guideline v0"
   git push
   ```
   Trước khi commit, kiểm danh sách không có video hay ảnh.

**Xong Task 1 khi có:** `guideline_v0.md` + `.pdf` · `edge_cases.csv` ≥ 3 dòng · TV2–TV4 có đủ task trên CVAT local, 3 ID task overlap khác nhau · `TEAM.md` đủ 5 người.

---

## Các task tiếp theo (làm theo thứ tự)

### TASK 2 · Pre-label (20′)
> **Cập nhật:** nhóm không có nguồn pre-label, nên TV2–TV4 gán tay toàn bộ. TV1 **hỏi Coach cách nộp** `prelabel_report.md` và `prelabel/`, rồi ghi câu trả lời của Coach vào báo cáo. Lệnh `session verify` vẫn đòi đúng 2 XML trong `prelabel/`. **Không tự tạo XML pre-label giả.** Các bước dưới đây chỉ áp dụng nếu Coach cấp nguồn.

1. **TV1** nhận XML pre-label từ Coach, chọn **một** clip riêng có pre-label, rồi lưu bản gốc thành `submission/prelabel/N67_<clip>_model.xml`.
2. **Annotator phụ trách clip đó · CVAT:** mở task của clip → **Actions → Upload annotations** → *CVAT for video 1.1* → chọn XML gốc.
3. Review tối đa **10 track đầu theo ID**: giữ nguyên (accept), sửa (edit) hoặc xóa (delete). Thêm track bị bỏ sót (missed) trong phần đã xem. Ghi lại các ID đã review, lấy theo **XML gốc**.
4. Export rồi đổi tên thành `submission/prelabel/N67_<clip>_review.xml`.
5. **TV1** chạy:
   ```powershell
   py -m svmlab.prelabel_acceptance --prelabel submission/prelabel/N67_<clip>_model.xml --corrected submission/prelabel/N67_<clip>_review.xml --model "<nguồn Coach cấp>" --reviewed-ids "<id1,id2,…>" --out submission/prelabel_report.md
   ```
6. Ghi tối đa 3 ví dụ missed có clip/frame vào `prelabel_report.md`.

### TASK 3 · Round 1 (35′)
1. **A1, A2, A3 · CVAT:** mỗi người mở task `N67_clip_086_<bí danh>` của mình. Gán **độc lập** đủ 50 frame, Track mode, chỉ các lớp đã chọn. **Không xem bản của nhau.** Màu đèn phải đổi đúng frame.
2. Export, đổi tên `N67_clip_086_<bí danh>.xml` rồi chép vào `submission/cvat_export/v0/`.
3. Kiểm track từng file:
   ```powershell
   py -m svmlab.check_tracks submission/cvat_export/v0/N67_clip_086_<bí danh>.xml
   ```
4. Gán tiếp 2 clip riêng của mình. Chưa export, để làm tiếp ở vòng 2.

### TASK 4 · IAA v0 (20′)
1. **TV5** chạy:
   ```powershell
   py -m svmlab.iaa_video submission/cvat_export/v0/N67_clip_086_<bd1>.xml submission/cvat_export/v0/N67_clip_086_<bd2>.xml submission/cvat_export/v0/N67_clip_086_<bd3>.xml --out iaa_v0.md
   ```
2. Đọc F1, độ lệch polyline, kappa, α (CI 95%), ID switch và flicker. Chọn **3 bất đồng**, mở hai bản ở cùng frame trên CVAT và ghi clip, frame, mỗi người gán gì.

### TASK 5 · Triage + guideline v1 (20′)
1. **TV1 + TV5:** phân loại từng bất đồng: A (một người sai), B (quy tắc mơ hồ), C (quá khó, không gán cũng đúng). `edge_cases.csv` phải có **≥ 5 dòng**.
2. **TV1:** gửi **≥ 3 CR** theo kênh Coach công bố. Mỗi CR có mã CR, Rule ID, clip/frame, quy tắc hiện tại và câu chữ đề nghị. Ghi vào `submission/cr_form.csv` hoặc `cr_ids.txt`.
3. Chỉ áp dụng **CR đã duyệt**: sửa guideline thành v1, ghi `submission/changelog.md` (mỗi dòng có CR ID), xuất `guideline_v1.pdf`. CR chưa có phản hồi thì giữ quy tắc v0 và ghi trạng thái `chờ duyệt`.
4. Từ đây A1–A3 mới được trao đổi về overlap clip.

### TASK 6 · Round 2 + QA (25′)
1. **A1, A2, A3:** sửa bản overlap của mình theo v1, trong cùng task và với cùng bí danh. Export vào `submission/cvat_export/v1/N67_clip_086_<bí danh>.xml`.
2. **A1, A2, A3:** hoàn thiện 2 clip riêng. Export mỗi clip **một** XML vào `submission/cvat_export/v1/N67_<clip>_<bí danh>.xml`.
3. **Đổi vai kiểm chéo.** TV5 tạo task mới `N67_clip_086_team-gold` trên CVAT local của mình, dùng cùng file `clip_086.mp4`, đủ 50 frame, ID khác 3 task overlap, **Upload annotations** một bản v1, đối chiếu với các bản v1 còn lại và sửa theo rule. Ghi bất đồng quan trọng vào `edge_cases.csv`. Export thành `submission/cvat_export/v1/N67_clip_086_team-gold.xml`.
4. **QA (người kiểm không phải người gán):** kiểm **≥ 60 nhãn** trên 7 clip bắt buộc. Với clip_086, lấy nhãn từ team-gold. Ghi vào `submission/qc2_sheet.csv`. Dòng lỗi phải có `qc_code`, `severity` và `rule_id`.
5. **TV5** chạy:
   ```powershell
   py -m svmlab.cvat_video scrub submission
   py -m svmlab.iaa_video submission/cvat_export/v0/N67_clip_086_<bd1>.xml submission/cvat_export/v0/N67_clip_086_<bd2>.xml submission/cvat_export/v0/N67_clip_086_<bd3>.xml --v1 submission/cvat_export/v1/N67_clip_086_<bd1>.xml submission/cvat_export/v1/N67_clip_086_<bd2>.xml submission/cvat_export/v1/N67_clip_086_<bd3>.xml --out submission/iaa_report.md
   py -m svmlab.gold_compare --gold submission/cvat_export/v1/N67_clip_086_team-gold.xml submission/cvat_export/v1/N67_clip_086_<bd1>.xml submission/cvat_export/v1/N67_clip_086_<bd2>.xml submission/cvat_export/v1/N67_clip_086_<bd3>.xml --qc submission/qc2_sheet.csv --qc-exports submission/cvat_export/v1 --team N67 --session-report submission/session.md --out submission/gold_report.md
   ```
6. Điền mục **Phân tích bất đồng** trong `iaa_report.md`. Điền `submission/decision.md` theo `gold_report.md`: chọn đúng một kết luận ✓ Release, ⏸ Hold hoặc ↻ Rework, kèm số liệu.

### TASK 7 · Trình bày và nộp
1. `submission/present.pdf` gồm 5 slide:
   1. clip và tỷ lệ accept/edit/delete;
   2. quy trình và phân vai;
   3. đồng thuận v0 → v1;
   4. 2 edge case, CR và kết quả duyệt;
   5. quyết định và 1 bài học.
2. `submission/exit_ticket_retro.md`: mỗi người tự chấm, cả nhóm viết retro một lần. Nếu Coach dùng form thì điền form.
3. **TV1** kiểm toàn bộ hồ sơ:
   ```powershell
   py -m svmlab.session verify --team N67 --code "D20-AI20k" --pool data/pool.txt --submission submission
   ```
4. Sửa đến khi verify sạch, rồi push. **Từng thành viên** nộp cùng link fork public trên LMS trước **23:59**.

---

## Bảng đếm lớp (điền ở bước 1.4)

| Clip | Người xem | lane | road_curb | stop_line | crosswalk | drivable | road_arrow | road_text | traffic_light | traffic_sign | Frame khó |
|---|---|---|---|---|---|---|---|---|---|---|---|
| clip_086 (overlap, đêm) | TV5 | | | | | | | | | | |
| clip_002 (đêm) | TV2 | | | | | | | | | | |
| clip_152 (đêm) | TV2 | | | | | | | | | | |
| clip_224 (ngày) | TV3 | | | | | | | | | | |
| clip_227 (đêm) | TV3 | | | | | | | | | | |
| clip_308 (ngày) | TV4 | | | | | | | | | | |
| clip_357 (ngày, cầu) | TV4 | | | | | | | | | | |
