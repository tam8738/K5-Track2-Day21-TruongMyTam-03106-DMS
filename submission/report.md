# Báo cáo Day 21 DMS · g01

## Kết quả trước và sau

| Phạm vi và kết quả | Before | After |
|---|---:|---:|
| ZIP state và landmark | 6 | 6 |
| Frame trạng thái | 1.440 | 1.440 |
| Ảnh landmark / điểm | 12 / 600 | 12 / 600 |
| Khoảng sự kiện, gồm cả pending | 4 | 4 |
| Dòng trong bảng unknown | 16 | 11 |
| Blocker / cờ mức lỗi / cờ review | 0 / 2 / 5 | 0 / 0 / 3 |

Đã chuẩn hóa thêm hai ZIP overlap của c1. Nhật ký xử lý cả 7 cờ before, gồm 4 dòng `fixed` và 3 dòng `false_positive` đã có quyết định. Phiếu QC có 40 mục đạt, 5 mục không áp dụng và 9 mục ngoài phạm vi mẫu.

## Ca khó và cách phân xử

- **c1.** Hai ảnh đã sửa group để box và 7 cụm cùng group. Qua đối chiếu video, đã sửa 10 frame state và giữ hai khoảng nhắm mắt 18–33, 278–293. Đoạn 468–479 kết thúc tại biên clip, giữ `pending` theo guideline. [Bảng phân xử c1](qc/adjudication_c1.md)
- **c2.** Hai lượt cùng đánh dấu đúng 8 frame outside (118–125). Trên ảnh c2r, Ánh xác nhận hai cụm lông mày thiếu căn cứ ước lượng nên chuyển 10 điểm sang `outside`. Hai cụm mắt giữ 16 điểm `occluded`. Cả 26 điểm đã có lý do `sunglasses`. Hai cờ ngưỡng visibility còn lại đã có quyết định giữ nhãn.
- **c3.** Đã sửa hai mắt nhắm ở 15–29 (15 frame, dưới ngưỡng sự kiện), hai đoạn khẩu trang 70–99 và 349–381, tay che mắt trái ảnh 164–177 và kính râm che hai mắt 217–246. Sự kiện ngáp chuyển từ 315–344 về 282–311 (30 frame). Đọc lại đủ 480 frame từ ZIP CVAT, xác nhận 188 frame đổi nhãn và giữ nguyên các hộp. Trên bản đóng gói landmark after, đã sửa mã mặt của ảnh c3r thành `g01-c3r-drv` và giữ nguyên các điểm.

## Đồng thuận độc lập c1

`compare --intersect` kiểm 480 frame và 150 điểm trên ba ảnh chung. Trường `eye` đồng thuận 76,9% trên 472 frame có nhãn tham chiếu quan sát được. Landmark có 89/150 điểm trong dung sai, NME 2,16%. Hai bản không có cặp sự kiện khớp. Đối chiếu nguồn giữ hai sự kiện của c1 và bác hai sự kiện của c1-r2. Ca chạm biên được phân xử riêng.

## Quyết định QC trên mẫu đã kiểm

| Tầng | Before | After | Phạm vi mẫu |
|---|---:|---:|---|
| Frame trạng thái | 198/676 (29,3%) | 0/676 (0%) | 480 frame c1 trên 5 trường, 8 frame outside c2 và 188 frame c3 ở các khoảng chênh lệch đã đối chiếu. Mỗi frame sai tính một lần. |
| Điểm landmark | 26/34 (76,5%) | 0/34 (0%) | 8 điểm c1 kiểm vị trí và 26 điểm c2r kiểm visibility, lý do che khuất. |
| Ứng viên sự kiện | 2/6 (33,3%) | 0/6 (0%) | Bốn ứng viên c1 và hai khoảng ngáp c3. Lỗi before là bỏ sót một khoảng và gán thừa một khoảng. Ca pending được ghi riêng. |

**Before: Rework (batch). After: Release trên mẫu đã phân xử.** Các tỷ lệ phản ánh mẫu chọn ưu tiên ca khó. Vị trí những điểm ngoài mẫu, trong đó có vị trí điểm c3r, chưa được kiểm riêng. [Quyết định QC](qc/qc_summary.json)
