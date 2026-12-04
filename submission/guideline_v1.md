# Guideline v1 · Nhóm 043 (NuocFTraiK) · Road v2.0 · 05/12/2026

Chỉ gán phần tử đường, không gán xe/người. Áp dụng overlap `clip_086` và 6 clip riêng `052, 083, 157, 174, 198, 243`; 50 frame, cả hai vòng. Các CR-043-01–05 do Nam duyệt ngày 05/12/2026; chưa gửi Lab Coach. Giữ nguyên `guideline_v0.pdf` làm bản lịch sử.

## 1. Lớp

- `lane` (polyline): `position`, `style`, `color`, `kind`.
- `road_curb` (polyline).
- `traffic_sign` (rectangle): `group`.
- `traffic_light` (rectangle): `color`, `type`.
- `crosswalk` (polygon).
- Ngoài phạm vi: `stop_line`, `drivable`, `road_arrow`, `road_text`, xe và người.

## 2. Quy tắc track

1. **[R-TRK-01] ID ổn định.** Cùng phần tử vật lý thấy qua nhiều frame giữ một track ID suốt clip; không tạo ID từng đoạn sơn của vạch đứt.
2. **[R-TRK-02] Bị che.** Che ≤ 50%, hoặc > 50% trong 1–2 frame: giữ track và ước lượng. Che > 50% trong ≥ 3 frame liên tiếp: đặt *outside*; khi lộ lại dùng cùng ID.
3. **[R-TRK-03] Kết thúc.** Khi phần tử ra khỏi khung hoặc nhỏ hơn 8 px (box)/30 px dài (polyline), đặt *outside* từ frame đầu dưới ngưỡng.
4. **[R-TRK-04] Bắt đầu.** Mở track khi phần tử lần đầu đạt ngưỡng trên hoặc là phần tử vật lý khác. Đèn đạt box ≥ 8 px nhưng không đọc rõ màu vẫn gán với `color=unknown` (CR-043-02).
5. **[R-LIGHT-01] Thuộc tính theo thời gian.** Chỉ đổi màu khi trạng thái đèn thật sự đổi; màu không đọc được ghi `unknown`. Thuộc tính tĩnh lấy ở frame rõ nhất theo quy tắc lớp.

## 3. Quy tắc theo lớp

- **[R-LANE-01]** Vẽ theo tim vạch, ≥ 3 điểm. Vạch đứt là một polyline liền qua khoảng trống; vạch đôi (`kind=double`) vẽ một polyline ở giữa hai vạch. Ban đêm, dừng tại điểm cuối còn thấy sơn liên tục qua ít nhất 2 đoạn; không ngoại suy qua vùng chói (CR-043-01). Đọc `color` và `style` ở frame gần ego sáng đều nhất, không chói/bóng xe; xem ≥ 3 đoạn sơn để xác định dashed. Nếu còn mơ hồ, ghi edge case và dùng frame rõ nhất cho cả track (CR-043-04).
- **[R-LANE-02]** `position`: L1/R1 là vạch sát ego trái/phải; L2/R2 là vạch kế tiếp; còn lại `other`. Lấy theo frame đầu track, không tách track khi ego chuyển làn.
- **[R-CURB-01]** road_curb là mép có gờ hoặc mép vỉa hè/bồn cây giáp mặt đường; vẽ đường giao với mặt đường. Mép không gờ, không vạch: không gán.
- **[R-AREA-01]** Crosswalk là một polygon bao toàn bộ dải vạch; phần bị capo hoặc mép khung cắt thì dừng tại đó.
- **[R-SIGN-01]** Chỉ gán biển QCVN 41 hướng về ego, box sát mép biển, không gồm cột. Biển tốc độ trên cầu vượt là `prohibitory`. Biển tên phố/đường, số nhà, quảng cáo không gán; chỉ biển chỉ dẫn QCVN 41 nhóm I.4xx là `information` (CR-043-03). Phân nhóm theo hình/màu QCVN 41 (CR-043-05): tròn viền đỏ = `prohibitory`; tròn nền xanh = `mandatory`; tam giác viền đỏ = `warning`; chữ nhật/vuông nền xanh thuộc I.4xx = `information`; biển phụ dưới biển chính = `supplementary`; `other` khi không đọc được hình. Biển nội bộ cơ sở tư nhân (ví dụ trường học/cửa hàng) không gán.

## 4. Ca cần theo dõi

EC-01, EC-02, EC-03, EC-07, EC-08 đã được giải quyết qua CR-043-01–05. EC-04, EC-05, EC-06 còn mở; xem clip/frame và lựa chọn đang chờ trong `edge_cases.csv`.
