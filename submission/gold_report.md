# So với team-gold và quyết định

Team-gold: `N11_clip_086_team-gold.xml`

| Annotator | F1 (micro) | Điểm F1 /15 | ID switch | IDsw/100 track-frame |
|---|---|---|---|---|
| N11_clip_086_HoangSyKhiem | 0,83 | 14,1 | 0 | 0,00 |
| N11_clip_086_HoangThuanThien | 0,96 | 15,0 | 0 | 0,00 |

F1 theo lớp:

| Annotator | Lớp | TP | FP | FN | F1 |
|---|---|---|---|---|---|
| N11_clip_086_HoangSyKhiem | drivable | 70 | 80 | 30 | 0,56 |
| N11_clip_086_HoangSyKhiem | lane | 100 | 0 | 0 | 1,00 |
| N11_clip_086_HoangSyKhiem | road_curb | 50 | 0 | 0 | 1,00 |
| N11_clip_086_HoangSyKhiem | traffic_sign | 48 | 0 | 0 | 1,00 |
| N11_clip_086_HoangThuanThien | drivable | 100 | 0 | 0 | 1,00 |
| N11_clip_086_HoangThuanThien | lane | 89 | 11 | 11 | 0,89 |
| N11_clip_086_HoangThuanThien | road_curb | 50 | 0 | 0 | 1,00 |
| N11_clip_086_HoangThuanThien | traffic_sign | 45 | 0 | 3 | 0,97 |

Kappa thuộc tính trên cặp khớp với gold (n = số cặp):

| Annotator | Thuộc tính | n | kappa |
|---|---|---|---|
| N11_clip_086_HoangSyKhiem | lane.style | 100 | 1,00 |
| N11_clip_086_HoangSyKhiem | lane.color | 100 | 1,00 |
| N11_clip_086_HoangSyKhiem | traffic_sign.group | 48 | — |
| N11_clip_086_HoangThuanThien | lane.style | 89 | 1,00 |
| N11_clip_086_HoangThuanThien | lane.color | 89 | 1,00 |
| N11_clip_086_HoangThuanThien | traffic_sign.group | 45 | — |

## Tệp đầu vào (SHA-256)

- `N11_clip_086_HoangSyKhiem.xml` · `ece39cc354f78c22d4f9b4d97e86a0d6d61fbbed642f4f490f53f22f81b5dd44`
- `N11_clip_086_HoangThuanThien.xml` · `a0d492755591b430ef64a4c2f60f22e8db5d87a787deb6b45153fb5ac4617777`
- `N11_clip_086_team-gold.xml` · `1a379446825f4b649cd8c1c96773c87e6ade8f8ba9e0c7e7b96a53584d3f787b`
