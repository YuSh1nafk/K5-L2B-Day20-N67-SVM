# So với team-gold và quyết định

Team-gold: `N67_clip_086_team-gold.xml`

| Annotator | F1 (micro) | Điểm F1 /15 | ID switch | IDsw/100 track-frame |
|---|---|---|---|---|
| N67_clip_086_Duc | 0,85 | 14,9 | 0 | 0,00 |
| N67_clip_086_hoa | 1,00 | 15,0 | 0 | 0,00 |

F1 theo lớp:

| Annotator | Lớp | TP | FP | FN | F1 |
|---|---|---|---|---|---|
| N67_clip_086_Duc | lane | 96 | 4 | 4 | 0,96 |
| N67_clip_086_Duc | road_curb | 50 | 0 | 42 | 0,70 |
| N67_clip_086_Duc | traffic_sign | 95 | 33 | 4 | 0,84 |
| N67_clip_086_hoa | lane | 100 | 0 | 0 | 1,00 |
| N67_clip_086_hoa | road_curb | 92 | 0 | 0 | 1,00 |
| N67_clip_086_hoa | traffic_sign | 99 | 0 | 0 | 1,00 |

Kappa thuộc tính trên cặp khớp với gold (n = số cặp):

| Annotator | Thuộc tính | n | kappa |
|---|---|---|---|
| N67_clip_086_Duc | lane.style | 96 | 1,00 |
| N67_clip_086_Duc | lane.color | 96 | 1,00 |
| N67_clip_086_Duc | traffic_sign.group | 95 | 0,71 |
| N67_clip_086_hoa | lane.style | 100 | 1,00 |
| N67_clip_086_hoa | lane.color | 100 | 1,00 |
| N67_clip_086_hoa | traffic_sign.group | 99 | 1,00 |

## Tệp đầu vào (SHA-256)

- `N67_clip_086_Duc.xml` · `9b983dc7c647c3a3de8fa129b5660c748b46d1d50f27be3f7d06c4deb89328b6`
- `N67_clip_086_hoa.xml` · `478cef7e04f6de4c8a6b8da77ae2faef600cb61976541c0b26016f5b0bfb5cc3`
- `N67_clip_086_team-gold.xml` · `3db57ee7c2583f5bb4d4afe39a24b514d5f9a0b8101b909f7ba77cf8e4dcaedc`
