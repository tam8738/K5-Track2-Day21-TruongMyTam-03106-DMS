# Checklist xuất ZIP · Day 21 DMS · Nhóm g01

Tiến độ ngày 07/12/2026. Đã có **14/14 ZIP nhãn** trong các thư mục làm việc. Nhóm đã kiểm tra đủ hai lượt trước/sau và đo đồng thuận. Quyết định QC và hồ sơ nộp còn chờ chốt.

## Phiên bản before · 6/6 ZIP

Các file làm việc nằm ở `exports/before/`.

- [x] Tâm · `day21-g01-state-g01-c1.zip` · 1 track video, 480 frame.
- [x] Tâm · `day21-g01-landmark-g01-c1.zip` · 4 ảnh, 200 điểm.
- [x] Ánh · `day21-g01-state-g01-c2.zip` · 1 track video. Bản xuất ở cấp job đã được ánh xạ cục bộ vào c2 khi chạy `normalize`.
- [x] Ánh · `day21-g01-landmark-g01-c2.zip` · đúng 4 ảnh c2 và đủ 200 điểm.
- [x] Việt · `day21-g01-state-g01-c3.zip` · 1 track video, 480 frame.
- [x] Việt · `day21-g01-landmark-g01-c3.zip` · 4 ảnh, 200 điểm.

## Phiên bản after · 6/6 ZIP

Các file làm việc nằm ở `exports/after/`.

- [x] Tâm · `day21-g01-state-g01-c1.zip` · 1 track video, 480 frame.
- [x] Tâm · `day21-g01-landmark-g01-c1.zip` · 4 ảnh, 200 điểm.
- [x] Ánh · `day21-g01-state-g01-c2.zip` · bản cấp task, nhận diện theo tên task trong XML và đã đặt đúng tên ở thư mục after.
- [x] Ánh · `day21-g01-landmark-g01-c2.zip` · nhận trong gói `Anh_c2_after_va_QC_for_Tam.zip`. Đủ 4 ảnh và 200 điểm.
- [x] Việt · `day21-g01-state-g01-c3.zip` · 1 track video, 480 frame.
- [x] Việt · `day21-g01-landmark-g01-c3.zip` · 4 ảnh, 200 điểm.

## Phiên bản gán độc lập · 2/2 ZIP

Các file làm việc nằm ở `exports/overlap/`.

- [x] Việt · `day21-g01-state-g01-c1-r2.zip` · 1 track video, 480 frame.
- [x] Việt · `day21-g01-landmark-g01-c1-r2.zip` · 3 ảnh tổng hợp, 150 điểm.

## Xác minh bản landmark c2 after

ZIP `day21-g01-landmark-g01-c2 (1).zip` đúng task và đủ 4 ảnh, 200 điểm. Metadata ghi bản này xuất lúc 20:07, sớm hơn bản before lúc 20:49 ngày 07/12/2026 giờ Việt Nam. Nhãn của cả bốn ảnh trùng trước đó. Bản này chưa được xếp vào after.

ZIP ở gốc tên `day21-g01-landmark-g01-c2_after.zip` trùng bản `(1)`. Bản dùng trong lượt after là ZIP bên trong gói `Anh_c2_after_va_QC_for_Tam.zip`. Bản này được xuất lúc 23:38 giờ Việt Nam, đủ 4 ảnh và có sửa 4 cụm visibility.

## Các ZIP đã kiểm tra ngoài ba thư mục nộp

| Tệp hoặc thư mục | Nội dung đã xác minh |
|---|---|
| `day21-g01-package.zip` | Gói đề có manifest, ảnh và video. Giữ trên máy. |
| `Viet_exports_for_Tam.zip` | 2 ZIP c3 trùng lượt after trong gói đầy đủ. |
| `Viet_full_package_for_Tam.zip` | Đủ 6 ZIP của Việt, đã gom đúng lượt. |
| `day21-g01-landmark-g01-c2_before.zip` | ZIP job landmark chứa đủ 4 ảnh. Đã dùng cho before. |
| `day21-g01-state-g01-c2_before.zip` | State xuất theo ảnh, thiếu track video. |
| `day21-g01-state-g01-c2_before (1).zip`, `day21-g01-state-g01-c2_before (2).zip` | Hai bản xuất video cùng nội dung. Bản job đã xác minh được dùng cho before với manifest làm việc. |
| `day21-g01-landmark-g01-c2.zip` ở gốc | XML ghi task state c2 và chứa 1 track video. Bản đã làm sạch được xếp vào state after. |
| `day21-g01-state-g01-c2.zip` ở gốc | Bản video cấp job. Bản cấp task đã dùng cho state after. |
| `work/team-intake/` | 7 ZIP lưu bản gốc hoặc bản kiểm tra trung gian. |

Lượt kiểm kê đầu đã mở **29 ZIP trong workspace** và **8 ZIP con** trong hai gói của Việt. ZIP landmark c2 `(1)` được kiểm tra riêng sau đó. Danh mục chi tiết lưu trong workspace tại `work/team-intake/zip-inventory.json`. [Yêu cầu nộp bài](SUBMISSION.md#tệp-cần-nộp)

## Checklist QC và nộp bài của nhóm

| Hạng mục | Trạng thái hiện tại |
|---|---|
| Before cả nhóm | 1.440 frame, 12 ảnh, 600 điểm. Có 2 lỗi group c1, 5 cờ review và 0 blocker. |
| After cả nhóm | 1.440 frame, 12 ảnh, 600 điểm. Check tự động có 0 blocker, 0 cờ mức lỗi và 3 cờ review. Đối chiếu video phát hiện lỗi ở c3. |
| Đồng thuận c1 | Đã so sánh 480 frame và 150 điểm trên 3 ảnh chung. Đã có bảng phân xử dựa trên video và ba ảnh chung. Codex đã xác nhận bản CVAT trùng ZIP after. |
| Hồ sơ Ánh gửi | Nhật ký dùng đúng 7 mã cờ của lượt before. Phiếu QC có 23/54 dòng đã điền. Đối chiếu video phát hiện lỗi state và biên ngáp c3. JSON ghi Hold và số liệu mẫu c1 ở ba tầng. |
| Nộp bài | Bộ `submission/` cục bộ đã gom đủ 14 ZIP, manifest và kết quả QC hiện có. Chưa gắn tag `day21-submission`. |

- [x] Tâm · Chuẩn hóa và kiểm tra bộ before đủ 6 ZIP.
- [x] Việt · Bàn giao đủ các ZIP c3 và c1-r2.
- [x] Tâm · Sửa lỗi group c1, xuất c1 after và chạy đo đồng thuận.
- [x] Tâm · Gom 14 ZIP và manifest gốc vào `submission/`. Đã xác minh chạy lại trên các bản ZIP không chứa ID task/job.
- [x] Ánh · Review 4 cờ visibility của ảnh LaPa c2, lưu nhãn rồi xuất landmark c2 after.
- [x] Tâm · Chạy lại after đủ **3 clip, 12 ảnh**. Cùng phạm vi thì số cờ giảm từ 7 xuống 3.
- [x] Tâm · Đối chiếu nhật ký với 7 cờ của lượt before. Có 4 cờ đã sửa và 3 cờ đã đối chiếu, quyết định giữ nhãn.
- [x] Đối chiếu c1 với c1-r2 và ghi kết quả phân xử theo dữ liệu nguồn.
- [x] Tâm · Cập nhật 10 frame state c1 trên CVAT, đọc lại đủ 480 frame và xuất ZIP after mới.
- [x] Codex · Xác nhận kết quả phân xử c1 với bộ after mới.
- [ ] Việt · Sửa nhãn c3 theo kết quả đối chiếu video, rồi xuất lại ZIP state after. [Chi tiết lỗi c3](submission/report.md#kiểm-tra-chéo-video-c2-và-c3-ngày-08122026)
- [ ] Ánh · Hoàn thiện phiếu QC, mẫu số và lỗi xác nhận ở từng tầng, `qc_summary.json` trước/sau và `report.md`.
- [x] Tâm · Tái lập normalize, check và compare từ bộ `submission/`.
- [ ] Ánh · Bổ sung mã thành viên, xác nhận kênh bàn giao bộ ZIP có tọa độ theo quy định của repo và chuyển hồ sơ cho người có quyền nộp LMS.

[Ghi chú bàn giao review](REVIEW_G01.md)
