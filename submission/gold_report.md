# So với team-gold và quyết định

Team-gold: `043_clip_086_team-gold.xml`

| Annotator | F1 (micro) | Điểm F1 /15 | ID switch | IDsw/100 track-frame |
|---|---|---|---|---|
| 043_clip_086_binh | 0,67 | 7,4 | 2 | 1,27 |
| 043_clip_086_ngoc | 1,00 | 15,0 | 0 | 0,00 |

F1 theo lớp:

| Annotator | Lớp | TP | FP | FN | F1 |
|---|---|---|---|---|---|
| 043_clip_086_binh | lane | 61 | 49 | 16 | 0,65 |
| 043_clip_086_binh | road_curb | 39 | 24 | 8 | 0,71 |
| 043_clip_086_binh | traffic_light | 0 | 6 | 0 | 0,00 |
| 043_clip_086_binh | traffic_sign | 57 | 24 | 25 | 0,70 |
| 043_clip_086_ngoc | lane | 77 | 0 | 0 | 1,00 |
| 043_clip_086_ngoc | road_curb | 47 | 0 | 0 | 1,00 |
| 043_clip_086_ngoc | traffic_sign | 82 | 0 | 0 | 1,00 |

Kappa thuộc tính trên cặp khớp với gold (n = số cặp):

| Annotator | Thuộc tính | n | kappa |
|---|---|---|---|
| 043_clip_086_binh | lane.style | 61 | 1,00 |
| 043_clip_086_binh | lane.color | 61 | 1,00 |
| 043_clip_086_binh | traffic_sign.group | 57 | 0,47 |
| 043_clip_086_ngoc | lane.style | 77 | 0,00 |
| 043_clip_086_ngoc | lane.color | 77 | 0,08 |
| 043_clip_086_ngoc | traffic_sign.group | 82 | 1,00 |

## Phiếu QC 2

Mẫu kiểm: 60 nhãn (≥ 60) · lỗi nặng: 0 · lỗi chính: 0 (0,0%) · lỗi nhẹ: 2 · ca mơ hồ chờ duyệt: 0

**Quyết định: ✓ Release** — lý do: 0 lỗi nặng, lỗi chính 0,0% ≤ 5%, không còn ca mơ hồ chờ.

| Clip | Nhãn đã kiểm | Nhãn trong XML | Trạng thái mẫu |
|---|---:|---:|---|
| clip_086 | 34 | 206 | Đã lấy mẫu |
| clip_052 | 1 | 218 | Đã lấy mẫu |
| clip_083 | 9 | 340 | Đã lấy mẫu |
| clip_157 | 1 | 299 | Đã lấy mẫu |
| clip_174 | 2 | 146 | Đã lấy mẫu |
| clip_198 | 1 | 507 | Đã lấy mẫu |
| clip_243 | 12 | 48 | Đã lấy mẫu |

Chép số liệu vào memo 5 dòng (templates/decision.md). Rủi ro còn lại lấy từ thẻ metadata clip.

## Tệp đầu vào (SHA-256)

- `043_clip_052_binh.xml` · `4ee033aed6e9c00bdfe1b6774c100e721536becbf673a35966341a751aefe712`
- `043_clip_083_binh.xml` · `4328886c8f8e13f7ea1802820e7b16e3c106b53149b7612f1e46076796c52898`
- `043_clip_086_binh.xml` · `4c9471ed17b2a534cf1d9a5a52c5935f0b9d4572f62b36a6f32ea0c04cee97b8`
- `043_clip_086_ngoc.xml` · `cbe05cb3abdde7a662a9a13fc1fca6f11fdc64f010da48539b11a3dba45492fc`
- `043_clip_086_team-gold.xml` · `8fc77e00307a13c8a15f09bb1640d0771b1fee0f6fa63aaa9025ee165c9432aa`
- `043_clip_157_ngoc.xml` · `9eb6cbac6e7a629ea42211aa16bcbbe135d8f41a47102fb0492eee7a0b43eaf5`
- `043_clip_174_ngoc.xml` · `5ca331bfad8b3bd110614862aebbea60b45b99f4740141c5d80bdcb729618c4f`
- `043_clip_198_huyen.xml` · `d7e747542ddb231aa5b6447ef1fd7bb42583f2eaab0a6f5ce7113083285e91d2`
- `043_clip_243_nam.xml` · `417599bf862bd047f997ad833a79ea5e83dda9ae374b9573f6f53aadca9385cf`
- `qc2_sheet.csv` · `e7d7d1447a3cb56c2b24a92f5829843dfd32f37109818897f758e644cb91a959`
