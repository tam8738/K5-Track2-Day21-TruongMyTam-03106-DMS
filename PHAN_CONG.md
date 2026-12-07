# Phân công nhóm g01 · Day 21 DMS

Tài liệu lab quy định nhóm 4–6 người. Phương án dưới đây áp dụng nếu giảng viên xác nhận nhóm được làm với 3 thành viên.

## Phân công

| Thành viên | Gán nhãn trên CVAT cục bộ | Kiểm tra và chuẩn bị bài nộp |
|---|---|---|
| Tâm | Gán chính video `g01-c1` và 4 ảnh landmark của c1 (3 ảnh tổng hợp, 1 ảnh LaPa). | Gom 6 ZIP `before` và 6 ZIP `after`, chạy `normalize` và `check` cho cả nhóm. Viết README bài nộp, gom `submission/` và kiểm tra tag `day21-submission`. |
| Ánh | Gán chính video `g01-c2` và 4 ảnh landmark của c2 (3 ảnh tổng hợp, 1 ảnh LaPa). | Phân xử bất đồng c1 giữa Tâm và Việt. Tổng hợp nhật ký review, điền phiếu QC, ghi quyết định trước/sau và viết `report.md`. |
| Việt | Gán chính video `g01-c3` và 4 ảnh landmark của c3 (3 ảnh tổng hợp, 1 ảnh LaPa). Gán độc lập video c1 và 3 ảnh tổng hợp đi kèm trên hai task đuôi `-r2`. | Giao 2 ZIP overlap, chạy `compare --intersect` cùng Tâm và chuyển số liệu đồng thuận cho Ánh đưa vào báo cáo. |

## Bàn giao phần việc còn lại

Ánh phụ trách chốt QC và hoàn thiện bộ nộp. Tâm hỗ trợ quyền truy cập CVAT c1 và chuyển bộ tệp cục bộ qua kênh được nhóm xác nhận. Việt cung cấp bằng chứng đối chiếu c1-r2 khi cần. [Danh sách việc Ánh tiếp nhận](REVIEW_G01.md)

## Thứ tự bàn giao

1. **Gán độc lập.** Tâm làm bản chính c1 và Việt làm bản c1 `-r2` song song. Việt chỉ xem bản của Tâm sau khi đã lưu và xuất đủ hai ZIP overlap.
2. **Kiểm lượt đầu.** Mỗi người giao 2 ZIP chỉ chứa nhãn của clip chính. Tâm gom đủ 6 ZIP và gửi kết quả `check` cho từng người theo clip phụ trách.
3. **Review và xuất lại.** Mỗi người kiểm cờ trên CVAT của mình và sửa các lỗi đã xác nhận. Ánh tổng hợp ít nhất 3 cờ khác nhau, mỗi cờ có trạng thái, quyết định và bằng chứng. Tâm nhận đủ 6 ZIP `after` và chạy lại `normalize` và `check`.
4. **Đồng thuận và QC.** Việt và Tâm đo đồng thuận trên c1 và 3 ảnh chung. Ánh phân xử bất đồng, tổng hợp lỗi trước/sau theo mẫu số riêng cho frame trạng thái, điểm landmark và sự kiện, rồi ghi quyết định Release / Hold / Rework kèm lý do.
5. **Gom bài.** Tâm kiểm tra `submission/` theo hướng dẫn nộp, gồm đủ 14 ZIP chỉ chứa nhãn, manifest, dữ liệu chuẩn hóa, hồ sơ QC, README và báo cáo. Nhóm trưởng nộp link fork có tag `day21-submission` trên LMS.

Kiểm tra và làm sạch thông tin tài khoản trong ZIP nhãn trước khi chia sẻ hoặc chạy `normalize`. Giữ video, ảnh, gói đề và `.env` trên máy.

[Quy trình thực hành](STUDENT_LAB.md#5-quy-trình-bắt-buộc) · [Hướng dẫn nộp bài](SUBMISSION.md)
