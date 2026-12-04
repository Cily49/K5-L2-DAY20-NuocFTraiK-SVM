# Changelog guideline v0 → v1

Năm CR dưới đây được Nam (Guideline owner/Data lead) duyệt ngày 05/12/2026; chưa gửi Lab Coach theo phân công. `guideline_v0.pdf` được giữ làm bản lịch sử.

| CR | Rule | Thay đổi đã duyệt | Bằng chứng |
|---|---|---|---|
| CR-043-01 | R-LANE-01 | Chốt điểm cuối lane ban đêm: còn thấy sơn liên tục ≥ 2 đoạn; không ngoại suy qua vùng chói. | EC-01, clip_086 f24. |
| CR-043-02 | R-TRK-04 | Đèn đạt box ≥ 8 px vẫn được gán khi màu không đọc được; đặt `color=unknown`. | EC-02, clip_052 f24; IAA v0 traffic_light F1 0,00. |
| CR-043-03 | R-SIGN-01 | Loại biển tên phố/đường, số nhà và quảng cáo; chỉ nhóm biển chỉ dẫn QCVN 41 I.4xx là `information`. | EC-03, clip_243 f0. |
| CR-043-04 | R-LANE-01 | Chọn frame đêm sáng đều, không chói/bóng xe; kiểm tra ≥ 3 đoạn sơn; nếu còn mơ hồ ghi edge case và dùng frame rõ nhất cho track. | EC-07, clip_086 f0–f49; α lane.color/style −0,635; CI color [−0,779; −0,494]; đồng thuận thô 21,3% trên 61 cặp. |
| CR-043-05 | R-SIGN-01 | Thêm tiêu chí nhận diện group theo hình/màu QCVN 41; loại biển nội bộ cơ sở tư nhân. | EC-08, clip_086 f29–f49; κ group 0,51; α 0,470, CI [0,285; 0,628], trên 54 cặp. |

EC-01, EC-02, EC-03, EC-07 và EC-08 được đánh dấu đã duyệt trong `edge_cases.csv`. EC-04–06 vẫn mở. Việc duyệt CR là quyết định nội bộ của Nam, không phải phản hồi của Lab Coach.
