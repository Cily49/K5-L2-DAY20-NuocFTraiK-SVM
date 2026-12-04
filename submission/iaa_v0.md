# Báo cáo đồng thuận (IAA)

- File: 043_clip_086_binh.xml, 043_clip_086_ngoc.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

## binh ↔ ngoc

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

## Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 61 | 2 | 21,3% | -0,635 | [-0,779; -0,494] | không dùng (< 0,667) |
| lane.color | 61 | 2 | 21,3% | -0,635 | [-0,779; -0,494] | không dùng (< 0,667) |
| traffic_sign.group | 54 | 2 | 66,7% | 0,470 | [0,285; 0,628] | không dùng (< 0,667) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

## Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| binh | 0 | 260 | — |
| ngoc | 0 | 199 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.
