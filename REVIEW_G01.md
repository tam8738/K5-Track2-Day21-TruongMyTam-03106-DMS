# Bàn giao phần việc còn lại cho Ánh · Day 21 DMS · g01

**Ánh phụ trách chốt QC và hoàn thiện bộ nộp.** Bộ cục bộ đã có đủ 14 ZIP. Việc còn lại gồm xác nhận phân xử c1, cập nhật nhãn state c1, chạy lại kiểm tra và chốt quyết định QC của nhóm.

## Việc Ánh tiếp nhận

- [ ] **Xác nhận phân xử c1 và c1-r2.** Đọc [bảng phân xử](submission/qc/adjudication_c1.md), đối chiếu các ca cần thiết trên video và ba ảnh chung, rồi ghi quyết định, bằng chứng và tên reviewer vào [nhật ký](submission/qc/review_log.csv). Giữ hai sự kiện nhắm mắt 18–33 và 278–293 nếu xác nhận bằng chứng. Đoạn 468–479 giữ `pending` theo quy tắc chạm biên.
- [ ] **Cập nhật state c1 after.** Sau khi xác nhận, sửa frame 110, 140–147 và 277 theo bảng phân xử. Nhờ Tâm cấp quyền hoặc phối hợp thao tác nếu task c1 ở trên CVAT local của Tâm. Xuất lại ZIP state c1 chỉ chứa nhãn, thay đúng bản sao dùng cho lượt after. Giữ bản before và hai ZIP c1-r2 để đối chiếu.
- [ ] **Chạy lại và chốt QC.** Dùng [README](submission/README.md) để chạy `normalize`, `check` và `compare --intersect`. Kiểm đủ 1.440 frame và 12 ảnh. Xác nhận mẫu và lỗi trước/sau riêng cho frame trạng thái, điểm landmark và sự kiện. Cập nhật [phiếu QC](submission/qc/qc_form.csv), hai tệp đầu vào QC, [quyết định QC](submission/qc/qc_summary.json) và [báo cáo](submission/report.md).
- [ ] **Hoàn tất bàn giao nộp bài.** Bổ sung mã thành viên, xác nhận với nhóm hoặc coach kênh được phép nhận ZIP chứa tọa độ landmark. Bàn giao bộ cục bộ đã kiểm tra và quyết định QC cho người có quyền nộp LMS. Chỉ chốt tag `day21-submission` sau khi xác nhận bộ hồ sơ và cách nộp.

## Trạng thái khi bàn giao

Lượt check hiện tại có 7 cờ before và 3 cờ after trên cùng phạm vi. Nhật ký có 4 cờ đã sửa và 3 cờ đã đối chiếu, quyết định giữ nhãn. Bản state c1 after hiện tại còn 10/480 frame cần sửa trong phạm vi năm trường đã kiểm. Sáu ZIP before, sáu ZIP after và hai ZIP overlap đã có trên máy Tâm. Quyết định QC nhóm đang ở **Hold**.

[Checklist nhóm](CHECKLIST_XUAT_ZIP_G01.md) · [Hướng dẫn nộp](SUBMISSION.md)
