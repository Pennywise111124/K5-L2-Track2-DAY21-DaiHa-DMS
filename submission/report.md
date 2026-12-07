# Báo cáo Day 21 · DMS Lab · nhóm g03

Guideline `dms-lab-v1.1`, 3 clip tổng hợp (g03-c1 fatigue, g03-c2 distraction, g03-c3 occlusion) và 3 ảnh LaPa thật (c1r, c2r, c3r). Bản gán độc lập: g03-c1 (`-r2`, video và 3 ảnh tổng hợp).

## 1. Ca khó đã gặp

| Clip / frame | Ca | Cách gán theo guideline |
|---|---|---|
| g03-c1, 18–33 | Nhắm 2 mắt đúng 16 frame | `eye=closed`, `eyes_closed_event=true` tại 18, `false` tại 34 (n = 33 − 18 + 1 = 16, vừa đủ ngưỡng) |
| g03-c1, 71–85 | Nhắm 15 frame (bằng 0,5 s) | State `closed` nhưng event `false`, vì 15 frame chưa đủ ngưỡng > 0,5 s |
| g03-c1, 126–154 | Há miệng rộng 29 frame | `mouth=yawn`, nhưng `yawn_event=false` vì thiếu 1 frame so với ngưỡng 30 |
| g03-c1, 188–193 | Mắt trái nhắm, mắt phải mở | `eye=unknown`, `review_reason=asymmetric`, bật `can_review`; không nối event qua đoạn này |
| g03-c1, 466–479 | Nhắm mắt chạm cuối clip (14 frame) | Event `true` + `partial_event`; công cụ ghi `pending`, không tính positive |
| g03-c3, 472–479 | Nhắm mắt chạm biên (8 frame) | Như trên: hợp lệ, review ghi `false_positive` cho cờ `EVENT_DURATION` |
| g03-c2, frame 52 và 97–99 | `phone_event` lệch với `gaze` | Sửa event về `false` tại 52; dời biên bắt đầu từ 97 sang 99 cho khớp `gaze=phone` |
| g03-c3 (ảnh landmark) | Kính râm và khẩu trang che kín | Điểm mắt/miệng mất căn cứ → `outside` + `visibility_reason` (sunglasses, mask); tay che mắt nhưng còn căn cứ → `occluded`, giữ vị trí ước lượng |

## 2. Số liệu QC trước và sau sửa (`qc/qc_summary.json`)

Lỗi đếm theo lỗi gốc, không theo số flag (ví dụ `EVENT_DURATION` + `EVENT_STATE_CONFLICT` tại g03-c2 frame 52 tính là 1 lỗi). Mỗi tầng có mẫu số riêng, không cộng gộp.

| Tầng | Mẫu số | Lỗi xác nhận (trước) | Tỉ lệ trước | Lỗi xác nhận (sau) | Tỉ lệ sau |
|---|---:|---:|---:|---:|---:|
| `A_state_frames` | 1429 frame | 3 | 0,21 % | 0 | 0 % |
| `A_landmark_points` | 600 điểm | 36 | 6,0 % | 0 | 0 % |
| `B_events` | 6 event | 2 | 33,3 % | 0 | 0 % |

`qc/review_log.csv`: 10 flag đã duyệt, đủ `status`, `decision`, `evidence_ref`. Trong đó 7 `fixed` và 3 `false_positive`. Các false positive đều là ca hợp lệ theo guideline: event chạm biên clip và điểm `occluded` khi tay che nhưng còn căn cứ ước lượng.

Lưu ý: `check` chỉ đưa ra đề nghị kiểm tra, `accuracy` luôn là `not_evaluated`. Các con số trên là tỉ lệ lỗi đã xác nhận qua review, không phải độ chính xác so với gold.

## 3. Đồng thuận và phân xử (g03-c1 với g03-c1-r2, `qc/agreement.json`)

Đo trên phần chung (`compare --intersect`): video c1 và 3 ảnh tổng hợp c1.

- State: Cohen's kappa = 1,0 trên `eye_left`, `eye_right`, `eye`, `mouth`, `head` (n = 480 frame; `eye` loại 6 frame `unknown` ở đoạn asymmetric, hai bản cùng ghi `unknown`).
- Event: 1 cặp `eyes_closed` 18–33, tIoU = 1,0, lệch biên 0 frame. Đoạn 466–479 ở cả hai bản là `pending` nên bị loại khỏi phép đo.
- Landmark: 150/150 điểm trong dung sai, NME = 0,0052, không có lỗi trạng thái điểm.

Trên phần chung không có bất đồng nào cần B (Thiên) phân xử.

Đồng thuận tuyệt đối có lý do: bản c1-r2 được pre-label tự động (đo độ mở mắt và miệng theo từng frame, khớp 50 điểm theo nét vẽ), sau đó D duyệt lại trên CVAT. Việc này được giảng viên cho phép. Clip tổng hợp có nét vẽ rõ và ngưỡng rõ, nên hai bản trùng nhau. Vì vậy con số này **không** phản ánh độ đồng thuận giữa hai người gán hoàn toàn độc lập (xem mục 5).

## 4. Quyết định Release / Hold / Rework

- **Trước sửa: Rework (toàn lô).** Tầng `B_events` có tỉ lệ lỗi 33,3 % > 10 %. Tầng `A_landmark_points` 6,0 % thuộc mức Rework một phần.
- **Sau sửa: Release.** Cả ba tầng ≤ 5 %, không còn lỗi nghiêm trọng chưa phân xử, `permission_ok`, `reference_ok`, `review_complete` đều đạt.

## 5. Hạn chế

- Video là nhãn trên dữ liệu mô phỏng (tài xế hoạt hình, nền tĩnh), dễ hơn dữ liệu cabin thật. Kết quả không suy rộng được cho camera NIR thật.
- Ảnh thật LaPa chỉ có 1 ảnh mỗi clip. Dữ liệu thật chưa có ca khẩu trang hay kính râm, những ca này chỉ có trong clip tổng hợp.
- Bản c1-r2 được pre-label tự động rồi người duyệt lại, nên chỉ số đồng thuận (kappa = 1,0, NME = 0,005) là "người so với pre-label đã duyệt", không phải hai annotator độc lập. Muốn đo đồng thuận thật cần một bản gán tay hoàn toàn.
- Mẫu số `B_events` nhỏ (6 event), nên một lỗi đã đổi tỉ lệ khoảng 17 điểm phần trăm.
- Schema v1.1 (`config/taxonomy.v1.1.yaml`) vẫn đang ở trạng thái chờ duyệt (BLOCKERS B2).
