# Báo cáo đồng thuận (IAA) · v0 và v1

## IAA v0

- File: 043_clip_086_binh.xml, 043_clip_086_ngoc.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### binh ↔ ngoc

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| lane | polyline | 61 | 16 | 49 | 0,79 | 0,55 | 0,65 | 0,9 | 1,00 |
| road_curb | polyline | 37 | 8 | 26 | 0,82 | 0,59 | 0,69 | 4,4 | 0,62 |
| traffic_light | rectangle | 0 | 0 | 6 | 0,00 | 0,00 | 0,00 | — | — |
| traffic_sign | rectangle | 54 | 23 | 27 | 0,70 | 0,67 | 0,68 | — | — |

F1 gộp (micro): **0,66**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 61 | 0,00 | cần sửa quy tắc (< 0,6) |
| lane.color | 61 | 0,00 | cần sửa quy tắc (< 0,6) |
| traffic_sign.group | 54 | 0,51 | cần sửa quy tắc (< 0,6) |

ID switch: **6** trên 152 track-frame đã khớp → **3,95 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 61 | 2 | 21,3% | -0,635 | [-0,779; -0,494] | không dùng (< 0,667) |
| lane.color | 61 | 2 | 21,3% | -0,635 | [-0,779; -0,494] | không dùng (< 0,667) |
| traffic_sign.group | 54 | 2 | 66,7% | 0,470 | [0,285; 0,628] | không dùng (< 0,667) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| binh | 0 | 260 | — |
| ngoc | 0 | 199 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `043_clip_086_binh.xml` · `4c9471ed17b2a534cf1d9a5a52c5935f0b9d4572f62b36a6f32ea0c04cee97b8`
- `043_clip_086_ngoc.xml` · `c4e734ba704b8cdbd437a034bd4d5327c11699bb167a10280c5cf127b6df74ad`

## IAA v1

- File: 043_clip_086_binh.xml, 043_clip_086_ngoc.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### binh ↔ ngoc

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| lane | polyline | 61 | 16 | 49 | 0,79 | 0,55 | 0,65 | 0,9 | 1,00 |
| road_curb | polyline | 39 | 8 | 24 | 0,83 | 0,62 | 0,71 | 4,7 | 0,59 |
| traffic_light | rectangle | 0 | 0 | 6 | 0,00 | 0,00 | 0,00 | — | — |
| traffic_sign | rectangle | 57 | 25 | 24 | 0,70 | 0,70 | 0,70 | — | — |

F1 gộp (micro): **0,67**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 61 | 0,00 | cần sửa quy tắc (< 0,6) |
| lane.color | 61 | 0,00 | cần sửa quy tắc (< 0,6) |
| traffic_sign.group | 57 | 0,47 | cần sửa quy tắc (< 0,6) |

ID switch: **2** trên 157 track-frame đã khớp → **1,27 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 61 | 2 | 21,3% | -0,635 | [-0,779; -0,494] | không dùng (< 0,667) |
| lane.color | 61 | 2 | 21,3% | -0,635 | [-0,779; -0,494] | không dùng (< 0,667) |
| traffic_sign.group | 57 | 2 | 63,2% | 0,421 | [0,212; 0,611] | không dùng (< 0,667) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| binh | 0 | 260 | — |
| ngoc | 0 | 206 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `043_clip_086_binh.xml` · `4c9471ed17b2a534cf1d9a5a52c5935f0b9d4572f62b36a6f32ea0c04cee97b8`
- `043_clip_086_ngoc.xml` · `cbe05cb3abdde7a662a9a13fc1fca6f11fdc64f010da48539b11a3dba45492fc`

## Phân tích bất đồng

Ba ca dưới đây được tìm bằng cách ghép cặp hai export v0, sau đó đối chiếu trong CVAT.

| Clip / frame | Cặp track Bình / Ngọc | Bất đồng quan sát trong XML | Quy tắc đối chiếu |
|---|---|---|---|
| clip_086 / f0 | lane #7 / #0 | Cả hai gán R1 trắng đứt. Polyline của Bình có 2 điểm, của Ngọc có 7 điểm, độ lệch 0,96 px. | R-LANE-01 |
| clip_086 / f30 | lane #8 / #1 | Cùng vị trí L1, lệch 0,41 px. Bình gán solid/yellow, Ngọc gán dashed/white. | R-LANE-01, EC-07 |
| clip_086 / f35 | traffic_sign #3 / #13 | IoU 0,84. Bình gán information, Ngọc gán mandatory. | R-SIGN-01, EC-08 |

- **f0, R1 — A.** Huyền đối chiếu hai bản trong CVAT. Bản Bình có 2 điểm, dưới mức tối thiểu 3 của R-LANE-01. Team-gold giữ polyline 7 điểm từ bản Ngọc.
- **f30, L1.** Đoạn vạch nhìn rõ ở f30 và f35 có màu vàng và chạy liền. Huyền lưu `style=solid`, `color=yellow` trong team-gold. XML gold xác nhận cả hai giá trị.
- **f35, EC-08.** Box khoảng 15 × 11 px. Mặt biển vẫn mờ ở f35 và keyframe cuối sau khi phóng to. Huyền chốt giữ `group=mandatory` cho biển số 7 trong team-gold, theo bản Ngọc.
