# Guideline v0 · Nhóm 043 (NuocFTraiK) · Road v2.0 · Ngày 04/12/2026

> Tối đa một trang. Chỉ gán phần tử đường, không gán xe, người. Áp dụng cho overlap `clip_086` và 6 clip riêng (`clip_052, 083, 157, 174, 198, 243`), cả vòng 1 và vòng 2. Frame đánh số từ 0 như CVAT (0–49).

## 1. Lớp cốt lõi (5 lớp) và lý do

| Lớp | Kiểu | Thuộc tính bắt buộc | Vì sao chọn (theo clip của nhóm) |
|---|---|---|---|
| lane | polyline | position, style, color, kind | Lớp chính của overlap `clip_086` (đêm, vạch đứt trắng); có ở `198`, `157`. Đo kappa/α trên style, color. |
| road_curb | polyline | — | Có ở 5/7 clip (`086, 052, 174, 198, 243`); là ranh giới đường rõ nhất trong ngõ phố. |
| traffic_sign | rectangle | group | Lớp chính ghi trong metadata của `083, 157, 174, 243`; đo kappa trên group. |
| traffic_light | rectangle | color, type | Lớp chính của `052`; là thuộc tính mutable duy nhất → đo flicker. |
| crosswalk | polygon | — | Thấy ở `083` f24 và `198` f0; ít track, dễ đối chiếu IoU. |

Ngoài phạm vi: stop_line, drivable, road_arrow, road_text (hiếm và tốn thời gian trên 7 clip), mọi xe và người.

## 2. Năm quy tắc quan trọng nhất cho video

1. **[R-TRK-01] ID ổn định.** Khi cùng một phần tử vật lý xuất hiện liên tục, thì phải giữ **một** track ID từ frame đầu đến frame cuối nó thấy được, đạt 0 ID switch khi tự chạy `check_tracks` (QCV-21). Dương: vạch làn đứt bên phải ego `clip_086` f0→f49 là một track. Âm: tạo track mới cho cùng vạch chỉ vì đổi đoạn vạch đứt.
2. **[R-TRK-02] Khi bị che.** Khi phần tử bị xe/người che ≤ 50 % diện tích (hoặc chiều dài), thì vẫn gán hình học ước lượng phần bị che, giữ ID; che > 50 % liên tục ≥ 3 frame thì đánh *outside* và mở lại **cùng ID** khi thấy lại, đạt lệch ≤ 5 px với polyline ở frame lộ rõ. Dương: lề đường phải `clip_174` bị xe tải che f24. Âm: xóa track rồi tạo ID mới sau khi xe đi qua.
3. **[R-TRK-03] Kết thúc track.** Khi phần tử ra khỏi khung hình, hoặc < 8 px (rectangle) / < 30 px dài (polyline), thì đặt *outside* tại frame đầu tiên không còn đạt ngưỡng, đạt chênh frame kết thúc ≤ 1 frame giữa hai annotator. Dương: biển báo cấm đỗ `clip_157` khi ra mép trái.
4. **[R-TRK-04] Bắt đầu track mới.** Khi phần tử lần đầu đạt ngưỡng kích thước ở R-TRK-03, hoặc là một phần tử vật lý **khác** (vạch làn khác, biển khác cột), thì tạo track mới tại frame đó, đạt chênh frame bắt đầu ≤ 1 frame. Âm: mở track cho đèn giao thông chỉ là chấm sáng < 8 px.
5. **[R-LIGHT-01] Thuộc tính đổi theo thời gian.** Khi đèn giao thông đổi màu thật, thì `color` đổi **đúng frame** đèn mới sáng và giữ ≥ 3 frame; khi không đọc được màu (chói, đèn quá nhỏ) ghi `unknown`, đạt flicker = 0 (không có đoạn đổi màu < 3 frame). Các thuộc tính immutable (lane.style, lane.color, sign.group) giữ nguyên suốt track. Dương: đèn xa ở `clip_052` f24.

Quy tắc theo lớp (đi kèm):
- **[R-LANE-01]** Polyline vẽ theo **tim vạch sơn**, từ điểm gần ego nhất tới điểm xa nhất còn nhìn rõ, ≥ 3 điểm; `position` L1/R1 là vạch sát ego bên trái/phải. Vạch đứt vẽ **một** polyline liền qua các khoảng trống.
- **[R-SIGN-01]** Chỉ gán biển báo QCVN 41 hướng về phía ego, box sát mép biển (không gồm cột); bảng tên phố, biển quảng cáo **không** gán.

## 3. Ca chưa rõ (để ngỏ, ghi vào edge_cases.csv)

- Vạch làn mờ dưới ánh đèn đường ban đêm ở xa (`clip_086`): vẽ tới đâu?
- Đèn giao thông rất xa, nhỏ ở `clip_052`: gán hay không, màu `unknown`?
- Biển tên phố xanh gắn tường (`clip_243`) và biển trên cầu vượt bộ hành (`clip_157` f49): traffic_sign `information` hay bỏ?
