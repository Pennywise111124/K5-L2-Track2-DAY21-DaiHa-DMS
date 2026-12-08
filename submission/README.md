# Day 21 · DMS Lab — Nhóm DaiHa (lớp L2, gói g03)

Bài nộp gán nhãn và kiểm tra chất lượng cho Driver Monitoring System: 3 clip video (state và event), 12 ảnh landmark (9 ảnh tổng hợp và 3 ảnh LaPa), QC trước và sau, đồng thuận trên c1. Kết luận và số liệu nằm trong [`report.md`](report.md).

## Phiên bản

| Thành phần | Phiên bản |
|---|---|
| CVAT Community | 2.81.0 (chạy cục bộ bằng Docker; bản đã kiểm thử của toolkit là 2.75.0) |
| Toolkit `dms_lab` | 1.1.0 |
| Guideline | dms-lab-v1.1 |
| Python | 3.12.10 |
| FFmpeg / ffprobe | 9.1 (bản full build) |
| Gói đề | `day21-g03-package.zip`, `driver_id=drv-g03`, `face_uid=<clip_id>-drv` |

## Cấu trúc `submission/`

| Đường dẫn | Nội dung |
|---|---|
| `manifest/` | `clips.csv`, `frame_map.csv` từ gói g03 |
| `exports/before/`, `exports/after/` | Mỗi thư mục 6 ZIP annotations-only (3 state và 3 landmark) |
| `exports/overlap/` | 2 ZIP gán độc lập c1, đuôi `-r2` |
| `normalized/` | Đầu ra của `normalize` chạy từ `exports/after/` |
| `qc/before/`, `qc/after/` | `issues.csv`, `summary.json`, `report.html` của từng lượt |
| `qc/review_log.csv` | 10 flag đã xem (7 `fixed`, 3 `false_positive`), có quyết định và bằng chứng |
| `qc/agreement.json` | Đồng thuận c1 so với c1-r2 (`compare --intersect`) |
| `qc/qc_form.csv`, `qc/qc_summary.json` | Phiếu QC và quyết định trước/sau theo từng tầng |
| `report.md` | Ca khó, số liệu trước/sau, cách phân xử, hạn chế |

Ảnh, video, `.env`, `tasks.json` và gói đề không có trong repo. Các ZIP đã bỏ email và tên tài khoản trong `<owner>` và `<assignee>` trước khi chạy `normalize`.

## Chạy lại

Chạy từ gốc repo, sau khi giải nén `day21-g03-package.zip` ở gốc repo và đặt `CVAT_HOST`, `CVAT_TOKEN` trong `.env`.

```powershell
# Chuẩn bị và kiểm tra môi trường
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on

# Tạo task (dry-run, rồi --apply). Mỗi người làm clip của mình: c1, c2 hoặc c3
python -m dms_lab create-tasks --clips c1
python -m dms_lab create-tasks --clips c1 --apply
python -m dms_lab create-tasks --clips c1 --replica 2 --apply   # người gán độc lập c1

# Lượt 1: export, chuẩn hóa, kiểm
python -m dms_lab export --out exports/before
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before

# Sau review và sửa trên CVAT: export vào thư mục mới
python -m dms_lab export --out exports/after
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after

# Overlap và đồng thuận (chỉ c1 và các ảnh chung)
python -m dms_lab export --replica 2 --out exports/overlap
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json

# QC: phiếu và quyết định trước/sau
python -m dms_lab qc --form-template qc/qc_form.csv
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
```

Mỗi người chỉ export các task của mình (`exports/*/` trên máy người đó). Người phụ trách QC gom 6 ZIP vào một thư mục rồi mới chạy `normalize`, `check`, `compare`, `qc`. Mỗi lượt export dùng thư mục mới, không ghi đè `exports/before`.

## Đóng góp

| Thành viên | Vai | Đóng góp |
|---|---|---|
| Nguyễn Văn Đại | Gán nhãn c1, gom bài | Tạo task state và landmark c1 trên CVAT cục bộ; gán video c1 (track `face_state`, event `eyes_closed`, `unknown` + `asymmetric` ở frame 188–193, đoạn `partial_event` ở 466–479) và 4 ảnh landmark c1, gồm ảnh LaPa quay nghiêng; export lượt 1 và làm sạch email trong ZIP; gom `submission/`, kiểm `git diff --cached`, commit, push và gắn tag `day21-submission`. |
| Hoàng Thuận Thiên | Gán nhãn c2, reviewer và adjudicator | Gán video c2 và 4 ảnh landmark c2; mở `reports/before/report.html`, tạo `qc/review_log.csv`, duyệt 10 flag với `status`, `decision`, `evidence_ref`; điền phiếu `qc/qc_form.csv`; phân xử bất đồng giữa c1 và c1-r2; chốt `reference_ok`. |
| Hoàng Sỹ Khiêm | Gán nhãn c3, data engineer và QC | Gán video c3 và 4 ảnh landmark c3 (tay, kính râm, khẩu trang); sửa 36 điểm landmark từ `occluded` sang `outside` ở các cụm bị kính râm và khẩu trang che kín; gom 6 ZIP, chạy `normalize`, `check`, `compare --intersect`, viết `qc_input_before.yaml` và `qc_input_after.yaml`, chạy `qc`. |
| Đỗ Thị Huyền | Gán độc lập c1, báo cáo | Gán độc lập task c1-r2 (video và 3 ảnh tổng hợp) mà không xem bản của A; export overlap và làm sạch ZIP; viết `report.md` và README này. |

Vai có thể được đổi trong lúc làm; bảng trên là phân vai đã dùng.
