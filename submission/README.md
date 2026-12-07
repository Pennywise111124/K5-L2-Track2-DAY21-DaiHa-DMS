# Day 21 · DMS Lab · nhóm g03 — bài nộp

Bài nộp gồm nhãn 3 clip và 12 ảnh landmark, báo cáo QC trước/sau, và quyết định Release/Hold/Rework (xem `report.md`).

## Phiên bản

| Thành phần | Phiên bản |
|---|---|
| CVAT Community | 2.75.0 |
| dms_lab | 1.1.0 |
| Guideline | dms-lab-v1.1 |
| Python | 3.13.18 (D, macOS) |
| Hệ điều hành | macOS (D) |

## Chạy lại từ export đến quyết định QC

Chạy ở gốc repo, venv đã kích hoạt, gói `day21-g03-package.zip` đã giải nén (thư mục `data/` không commit).

```bash
python -m dms_lab normalize --input submission/exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before
python -m dms_lab normalize --input submission/exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after
python -m dms_lab normalize --input submission/exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
```

Mã thoát của `check`: 0 là không có blocker; 2 là có blocker (report vẫn được ghi); 1 là lỗi chạy.

## Nội dung thư mục

| Đường dẫn | Nội dung |
|---|---|
| `manifest/` | `clips.csv`, `frame_map.csv` |
| `exports/before/`, `exports/after/` | Mỗi thư mục 6 ZIP annotations-only (3 state, 3 landmark), đã ẩn danh `<owner>` |
| `exports/overlap/` | 2 ZIP bản gán độc lập c1, đuôi `-r2` |
| `normalized/` | Đầu ra `normalize` từ `exports/after/` |
| `qc/before/`, `qc/after/` | `issues.csv`, `summary.json`, `report.html` |
| `qc/review_log.csv` | 10 flag đã duyệt, đủ `status`, `decision`, `evidence_ref` |
| `qc/agreement.json`, `qc/qc_form.csv`, `qc/qc_summary.json` | Đồng thuận c1, phiếu QC, quyết định trước/sau |
| `report.md` | Ca khó, số liệu, phân xử, quyết định, hạn chế |

## Thành viên | Đóng góp

| Thành viên | Đóng góp |
|---|---|
| A — Đại | Gán g03-c1 (task state + landmark, gồm ảnh LaPa c1r); nhóm trưởng, chủ fork |
| B — Thiên | Gán g03-c2; reviewer: duyệt 10 flag trong `qc/review_log.csv`; phân xử c1 với c1-r2 |
| C — Khiêm | Gán g03-c3; gom 6 ZIP before/after và 2 ZIP overlap; chạy normalize, check, compare, qc; ghi `agreement.json`, `qc_form.csv`, `qc_summary.json` |
| D — Huyền | Gán độc lập g03-c1-r2 (video 480 frame và 3 ảnh tổng hợp), có pre-label tự động rồi duyệt tay; export và ẩn danh 2 ZIP overlap; viết `report.md` và `README.md` |
