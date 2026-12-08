# Bàn giao hồ sơ QC · Day 21 DMS · g01

Đã gom bộ nộp cục bộ trong `work/g01-qc-final/day21-g01-submission.zip`, gồm 14 ZIP nhãn, manifest, đầu ra chuẩn hóa, hồ sơ QC và bảng đóng góp có đủ ba mã thành viên. Mở hồ sơ trong `work/g01-qc-final/submission/` để xem số liệu và chạy lại theo README.

## Sửa và xuất lại state c3

- [x] Đã sửa state c3 trên CVAT máy Việt. Đoạn ngáp đúng là 282–311. Đã kiểm lại các đoạn nhắm mắt, khẩu trang, tay che và kính râm.
- [x] Đã đưa bản xuất c3 after chỉ chứa nhãn vào bộ cục bộ và xác minh đủ 480 frame. Bộ nộp vẫn có before và c1-r2 để đối chiếu.

## Chốt QC và bàn giao

- [x] **Xác nhận phân xử c1 và c1-r2.** Codex đối chiếu nhãn đang lưu trên CVAT với bản xuất after và xác nhận các ca trong [bảng phân xử](submission/qc/adjudication_c1.md). Giữ hai sự kiện nhắm mắt 18–33 và 278–293. Đoạn 468–479 giữ `pending`.
- [x] **Cập nhật state c1 after.** Đã sửa frame 110, 140–147 và 277, đọc lại đủ 480 frame trên CVAT và xuất ZIP chỉ chứa nhãn. Bản mới đã đặt vào bộ `submission/` cục bộ.
- [x] **Chạy lại và chốt QC.** Chuẩn hóa đủ 1.440 frame và 12 ảnh mỗi lượt, đo lại đồng thuận c1 trên 480 frame và ba ảnh chung, ghi tỷ lệ lỗi từng tầng trong phiếu và báo cáo của bộ nộp.
- [x] **Gom hồ sơ.** Đã điền mã thành viên và kiểm nội dung 14 ZIP trong gói bàn giao.
- [ ] **Nộp bài.** Xác nhận với nhóm hoặc coach kênh được phép nhận bộ ZIP chứa tọa độ landmark trước khi chốt tag `day21-submission` và nộp LMS.

## Trạng thái khi bàn giao

Lượt check có 7 cờ before và 3 cờ after, cả hai lượt có 0 blocker. Nhật ký có 4 cờ đã sửa và 3 cờ đã đối chiếu, quyết định giữ nhãn. QC trên mẫu phân xử chuyển từ **Rework (batch)** sang **Release**, với 198 → 0 lỗi trên 676 frame state, 26 → 0 lỗi trên 34 điểm mẫu và 2 → 0 lỗi trên 6 ứng viên sự kiện.

[Checklist nhóm](CHECKLIST_XUAT_ZIP_G01.md) · [Hướng dẫn nộp](SUBMISSION.md)
