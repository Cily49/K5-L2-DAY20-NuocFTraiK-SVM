# Báo cáo pre-label

- Model: SAM3 text prompt (AutoLabel local, ghép track IoU)
- Pre-label: 043_clip_052_model.xml (87 track)
- Đã sửa: 043_clip_052_review.xml (51 track)
- Đã review: 10/87 track pre-label

| Accept | Edit | Delete | Missed |
|---|---|---|---|
| 5 (50%) | 1 (10%) | 4 (40%) | 2 |

Tỉ lệ accept / edit / delete tính trên số track pre-label đã review.
Missed là số track chỉ có trong bản đã sửa. Số này phản ánh các track bỏ sót mà nhóm đã bổ sung.

## Model bỏ sót (dài nhất trước, chọn tối đa 3 điểm cho báo cáo)

| Track | Lớp | Frame | Số frame |
|---|---|---|---|
| #4 | traffic_light | f24–f49 | 26 |
| #50 | traffic_light | f25–f43 | 19 |

## Chi tiết theo track

| Trạng thái | Track model | Track đã sửa | Lớp | Lý do sửa |
|---|---|---|---|---|
| edit | 1 | 0 | traffic_light | vòng đời |
| accept | 3 | 1 | traffic_sign | — |
| accept | 4 | 2 | traffic_sign | — |
| accept | 5 | 3 | traffic_sign | — |
| accept | 7 | 5 | traffic_light | — |
| accept | 9 | 6 | traffic_light | — |
| delete | 0 | — | traffic_sign | — |
| delete | 2 | — | traffic_sign | — |
| delete | 6 | — | traffic_light | — |
| delete | 8 | — | traffic_light | — |
