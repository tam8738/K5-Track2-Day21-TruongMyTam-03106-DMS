# Checklist xuất ZIP · Day 21 DMS · Nhóm g01

Tiến độ ngày 07/12/2026. Có **13/14 ZIP nhãn** trong các thư mục làm việc. Còn thiếu **1 ZIP landmark c2 lượt after, do Ánh xuất**. Nhóm đã đo đồng thuận và đang chờ phân xử để chốt QC.

## Phiên bản before · 6/6 ZIP

Các file làm việc nằm ở `exports/before/`.

- [x] Tâm · `day21-g01-state-g01-c1.zip` · 1 track video, 480 frame.
- [x] Tâm · `day21-g01-landmark-g01-c1.zip` · 4 ảnh, 200 điểm.
- [x] Ánh · `day21-g01-state-g01-c2.zip` · 1 track video. Bản xuất ở cấp job đã được ánh xạ cục bộ vào c2 khi chạy `normalize`.
- [x] Ánh · `day21-g01-landmark-g01-c2.zip` · đúng 4 ảnh c2 và đủ 200 điểm.
- [x] Việt · `day21-g01-state-g01-c3.zip` · 1 track video, 480 frame.
- [x] Việt · `day21-g01-landmark-g01-c3.zip` · 4 ảnh, 200 điểm.

## Phiên bản after · 5/6 ZIP

Các file làm việc nằm ở `exports/after/`.

- [x] Tâm · `day21-g01-state-g01-c1.zip` · 1 track video, 480 frame.
- [x] Tâm · `day21-g01-landmark-g01-c1.zip` · 4 ảnh, 200 điểm.
- [x] Ánh · `day21-g01-state-g01-c2.zip` · bản cấp task, nhận diện theo tên task trong XML và đã đặt đúng tên ở thư mục after.
- [ ] **Ánh · `day21-g01-landmark-g01-c2.zip` · xuất từ task landmark c2 sau review. ZIP cần chứa nhãn của 4 ảnh, đủ 200 điểm.**
- [x] Việt · `day21-g01-state-g01-c3.zip` · 1 track video, 480 frame.
- [x] Việt · `day21-g01-landmark-g01-c3.zip` · 4 ảnh, 200 điểm.

## Phiên bản gán độc lập · 2/2 ZIP

Các file làm việc nằm ở `exports/overlap/`.

- [x] Việt · `day21-g01-state-g01-c1-r2.zip` · 1 track video, 480 frame.
- [x] Việt · `day21-g01-landmark-g01-c1-r2.zip` · 3 ảnh tổng hợp, 150 điểm.

## Cách xuất file còn thiếu

ZIP `day21-g01-landmark-g01-c2 (1).zip` đúng task và đủ 4 ảnh, 200 điểm. Metadata ghi bản này xuất lúc 20:07, sớm hơn bản before lúc 20:49 ngày 07/12/2026 giờ Việt Nam. Nhãn của cả bốn ảnh trùng trước đó. Bản này chưa được xếp vào after.

ZIP mới tên `day21-g01-landmark-g01-c2_after.zip` trùng từng byte với bản `(1)`. Nhóm cần xác nhận bản ảnh sau review trước khi xếp vào after.

1. Ánh lưu nhãn trên task `day21-g01-landmark-g01-c2`.
2. Từ trang task, chọn **Actions → Export task dataset → CVAT for images 1.1**. Tắt **Save images** nếu có tùy chọn.
3. Đặt tên file gửi là `day21-g01-landmark-g01-c2_after.zip` để phân biệt với các file đang có. Khi gom bài, đặt bản sao đã kiểm tra theo tên task tại `exports/after/day21-g01-landmark-g01-c2.zip`.
4. Mở `annotations.xml` trong ZIP để rà đủ 4 mục `<image>`, gồm 3 ảnh tổng hợp và 1 ảnh LaPa. Mỗi ảnh có hộp mặt và 7 skeleton với đủ 50 điểm.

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
| After hiện có | 1.440 frame và 8 ảnh. Hai lỗi group c1 đã hết. Còn 1 cờ sự kiện trong phần đã kiểm, thiếu 4 ảnh c2 để tổng kết lượt after. |
| Đồng thuận c1 | Đã so sánh 480 frame và 150 điểm trên 3 ảnh chung. Chưa có quyết định phân xử. |
| Hồ sơ Ánh gửi | Phiếu QC có 12/54 dòng đã điền. JSON ghi Hold với 0 mẫu đã kiểm ở ba tầng. Báo cáo còn là bản nháp. |
| Nộp bài | GitHub đã có phân công và nhật ký tiến độ. Chưa có bộ `submission/` hoặc tag `day21-submission`. |

- [x] Tâm · Chuẩn hóa và kiểm tra bộ before đủ 6 ZIP.
- [x] Việt · Bàn giao đủ các ZIP c3 và c1-r2.
- [x] Tâm · Sửa lỗi group c1, xuất c1 after và chạy đo đồng thuận.
- [x] Tâm · Chuẩn bị bộ gom nháp gồm 13 ZIP và manifest gốc. Đã xác minh chạy lại trên các bản ZIP không chứa ID task/job.
- [ ] Ánh · Review 4 cờ visibility của ảnh LaPa c2, lưu nhãn rồi xuất landmark c2 after.
- [ ] Tâm · Chạy lại after khi đủ 6 ZIP, xác nhận đủ **3 clip, 12 ảnh**, rồi đối chiếu cờ trước/sau.
- [ ] Ánh · Phân xử c1-r2 cùng nhóm, ghi ít nhất 3 cờ khác nhau đã xem kèm bằng chứng và quyết định vào `qc/review_log.csv`.
- [ ] Ánh · Hoàn thiện phiếu QC, mẫu số và lỗi xác nhận ở từng tầng, `qc_summary.json` trước/sau và `report.md`.
- [ ] Tâm · Gom bộ `submission/`, kiểm tra khả năng chạy lại, kiểm nội dung public trước khi commit và xác nhận tag `day21-submission` trỏ đúng commit.

[Ghi chú bàn giao review](REVIEW_G01.md)
