# Guideline v0 · Nhóm 043 (NuocFTraiK) · Road v2.0 · 04/12/2026

> Một trang. Chỉ gán phần tử đường, không gán xe, người. Áp dụng cho overlap `clip_086` và 6 clip riêng (`052, 083, 157, 174, 198, 243`), cả hai vòng. Frame 0–49 như CVAT. Mọi quy tắc: phiên bản v0, nguồn Road v2.0 (mục của lớp tương ứng).

## 1. Lớp cốt lõi (5 lớp) và lý do

| Lớp | Kiểu | Thuộc tính | Vì sao chọn |
|---|---|---|---|
| lane | polyline | position, style, color, kind | Lớp chính của overlap `086` (đêm, vạch trắng đứt + vạch vàng); có ở `157`, `198`. Đo kappa/α trên style, color. |
| road_curb | polyline | — | Có ở 5/7 clip (`086, 052, 174, 198, 243`); ranh giới đường duy nhất trong ngõ. |
| traffic_sign | rectangle | group | Lớp chính của `083, 157, 174, 243`; đo kappa trên group. |
| traffic_light | rectangle | color, type | Lớp chính của `052`; color là thuộc tính mutable duy nhất → đo flicker. |
| crosswalk | polygon | — | Có ở `083` f24, `198` f0; ít track, dễ đối chiếu IoU. |

Ngoài phạm vi: stop_line, drivable, road_arrow, road_text, xe, người.

## 2. Năm quy tắc video

1. **[R-TRK-01] ID ổn định.** Khi cùng một phần tử vật lý thấy được qua nhiều frame, thì giữ **một** track ID suốt clip, đạt 0 ID switch (QCV-21). Dương: vạch vàng bên trái ego `086` f24→f49 là một track. Âm: mở track mới cho cùng vạch đứt ở mỗi đoạn sơn.
2. **[R-TRK-02] Bị che.** Khi bị che ≤ 50 % hoặc > 50 % trong 1–2 frame, thì giữ track và ước lượng hình học; che > 50 % từ 3 frame liên tiếp thì đặt *outside*, khi lộ lại mở **cùng ID**, đạt lệch polyline ≤ 5 px ở frame lộ rõ. Dương: lề phải `174` sau xe tải đỗ f24. Âm: xoá track rồi tạo ID mới khi xe đi qua.
3. **[R-TRK-03] Kết thúc.** Khi phần tử ra khỏi khung hoặc nhỏ hơn 8 px (box) / 30 px dài (polyline), thì đặt *outside* tại frame đầu tiên dưới ngưỡng, đạt chênh frame kết thúc ≤ 1 giữa hai người. Dương: biển cấm đỗ mép phải `157` f0 ra khỏi khung trước f25. Âm: kéo box dính mép khung thêm vài frame sau khi biển đã ra ngoài.
4. **[R-TRK-04] Bắt đầu.** Khi phần tử lần đầu đạt ngưỡng R-TRK-03, hoặc là phần tử vật lý **khác** (vạch khác, biển khác cột), thì mở track mới tại frame đó, đạt chênh frame bắt đầu ≤ 1. Dương: biển 40 trên cầu vượt `157` mở khi box ≥ 8 px (khoảng f25). Âm: mở track cho đèn chỉ là chấm sáng < 8 px.
5. **[R-LIGHT-01] Thuộc tính theo thời gian.** Khi đèn đổi màu thật, thì `color` đổi đúng frame đèn mới sáng; không đọc được màu thì ghi `unknown`, đạt flicker = 0 (không đoạn màu nào < 3 frame). Thuộc tính immutable (lane.position/style/color/kind, sign.group) lấy theo frame đầu của track. Dương: đèn xa `052` f24 nếu ≥ 8 px. Âm: đổi red→green→red trong 2 frame vì chói.

## 3. Quy tắc theo lớp

- **[R-LANE-01]** Vẽ theo **tim vạch sơn**, từ điểm gần ego tới điểm xa nhất còn thấy rõ, ≥ 3 điểm. Vạch đứt vẽ **một** polyline liền qua khoảng trống. Vạch đôi (`kind=double`) vẽ một polyline ở giữa hai vạch.
- **[R-LANE-02]** `position`: L1/R1 = vạch sát ego trái/phải, L2/R2 = vạch kế tiếp, còn lại `other`; lấy theo frame đầu của track, **không tách track** khi ego chuyển làn.
- **[R-CURB-01]** road_curb là mép đường có gờ hoặc mép vỉa hè/bồn cây giáp mặt đường; vẽ theo **đường giao với mặt đường**. Mép đường không gờ, không vạch: không gán.
- **[R-AREA-01]** crosswalk: **một** polygon bao toàn bộ dải vạch qua đường (không vẽ từng vạch); phần bị capo hoặc mép khung cắt thì dừng tại đó.
- **[R-SIGN-01]** Chỉ gán biển QCVN 41 hướng về ego, box sát mép biển, không gồm cột. Biển giới hạn tốc độ trên cầu vượt **là** `prohibitory`. Biển tên đường, số nhà, bảng quảng cáo: không gán.

## 4. Ca chưa rõ (edge_cases.csv)

- `086` f0→f24: vạch trắng đứt bên phải mờ dần, mất hẳn ở f24 — outside hay kéo dài?
- `052` f24: đèn xa sát ngưỡng 8 px — gán `unknown` hay bỏ?
- `243` f0: biển tên đường xanh trên cột — xác nhận không gán.
