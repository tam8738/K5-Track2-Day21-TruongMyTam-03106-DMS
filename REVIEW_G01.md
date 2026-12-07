# Bàn giao phần việc còn lại cho Việt và Ánh · Day 21 DMS · g01

**Ánh phụ trách chốt QC và hoàn thiện bộ nộp.** Bộ cục bộ đã có đủ 14 ZIP. State c1 đã sửa, đã xuất lại và đã chạy kiểm tra. Codex đã xác nhận kết quả c1. Việt phụ trách sửa state c3 và xuất lại ZIP after. Ánh phụ trách kiểm tra lại sau khi nhận ZIP mới, chốt QC và bàn giao bộ nộp.

## Việt sửa và xuất lại state c3

- [ ] Mở task state c3 trên CVAT, đối chiếu [các đoạn cần sửa](submission/report.md#kiểm-tra-chéo-video-c2-và-c3-ngày-08122026). Đoạn ngáp đúng là 282–311, còn 315–344 miệng đã khép. Rà cả đoạn nhắm mắt, khẩu trang, tay che và kính râm theo các mốc trong bảng.
- [ ] Xuất ZIP `day21-g01-state-g01-c3.zip` chỉ chứa nhãn và bàn giao làm bản after cho Ánh cùng Tâm. Giữ bản before và c1-r2 để đối chiếu.

## Ánh chạy lại và chốt QC

- [x] **Xác nhận phân xử c1 và c1-r2.** Codex đối chiếu nhãn đang lưu trên CVAT với bản xuất after và xác nhận các ca trong [bảng phân xử](submission/qc/adjudication_c1.md). Giữ hai sự kiện nhắm mắt 18–33 và 278–293. Đoạn 468–479 giữ `pending`.
- [x] **Cập nhật state c1 after.** Đã sửa frame 110, 140–147 và 277, đọc lại đủ 480 frame trên CVAT và xuất ZIP chỉ chứa nhãn. Bản mới đã đặt vào bộ `submission/` cục bộ.
- [ ] **Chạy lại và chốt QC.** Sau khi nhận ZIP state c3 after của Việt, dùng [README](submission/README.md) để chạy `normalize`, `check` và `compare --intersect`. Kiểm đủ 1.440 frame và 12 ảnh. Xác nhận mẫu và lỗi trước/sau riêng cho frame trạng thái, điểm landmark và sự kiện. Cập nhật [phiếu QC](submission/qc/qc_form.csv), hai tệp đầu vào QC, [quyết định QC](submission/qc/qc_summary.json) và [báo cáo](submission/report.md).
- [ ] **Hoàn tất bàn giao nộp bài.** Bổ sung mã thành viên, xác nhận với nhóm hoặc coach kênh được phép nhận ZIP chứa tọa độ landmark. Bàn giao bộ cục bộ đã kiểm tra và quyết định QC cho người có quyền nộp LMS. Chỉ chốt tag `day21-submission` sau khi xác nhận bộ hồ sơ và cách nộp.

## Trạng thái khi bàn giao

Lượt check hiện tại có 7 cờ before và 3 cờ after trên cùng phạm vi. Nhật ký có 4 cờ đã sửa và 3 cờ đã đối chiếu, quyết định giữ nhãn. Mẫu state c1 trong phạm vi năm trường đã kiểm giảm từ 10/480 lỗi before xuống 0/480 lỗi after. Sáu ZIP before, sáu ZIP after và hai ZIP overlap đã có trên máy Tâm. Quyết định QC nhóm đang ở **Hold**. Phiếu QC ghi 4 mục chưa đạt ở c3 sau khi đối chiếu video nguồn.

[Checklist nhóm](CHECKLIST_XUAT_ZIP_G01.md) · [Hướng dẫn nộp](SUBMISSION.md)
