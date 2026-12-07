# Bàn giao review · Day 21 DMS · g01

Lượt `before` đủ 1.440 frame và 12 ảnh. Bảng dưới đây ghi quan sát từ lượt kiểm tra. Reviewer ghi quyết định và bằng chứng vào `qc/review_log.csv` sau khi đối chiếu trên CVAT.

## Các cờ cần ghi nhận

| Cờ | Quan sát | Việc cần xác nhận |
|---|---|---|
| `BAD_GROUP-2a90075681` | Một ảnh tổng hợp c1 từng để 7 cụm ở group 0. Cờ đã hết trong lượt after. | Đối chiếu hộp và 7 cụm cùng group, rồi ghi quyết định đã sửa. |
| `BAD_GROUP-77b83def2d` | Ảnh LaPa c1 từng thiếu group. Lượt after đã có group chung và `face_uid=g01-c1r-drv`. | Ghi bằng chứng sửa cấu trúc vào nhật ký. |
| `EVENT_DURATION-af1e991e14` | Đoạn nhắm mắt cuối c1 dài 12 frame và chạm biên clip. | Xem đoạn cuối clip và ghi quyết định cho trạng thái `pending`. |
| `VISIBILITY_MIN-a27e2b58aa`, `VISIBILITY_MIN-8e45081fbe` | Hai cụm lông mày của ảnh LaPa c2 đều có 0 điểm `visible` ở lượt before. | Rà từng cụm và ghi bằng chứng cho trạng thái đã chọn. |
| `VISIBILITY_MIN-b4e10728cc`, `VISIBILITY_MIN-0fcbe79f1a` | Hai cụm mắt của ảnh LaPa c2 đều có 0 điểm `visible` ở lượt before. | Rà từng cụm và ghi bằng chứng cho trạng thái đã chọn. |

## Đồng thuận c1

Đã đối chiếu `c1` với `c1-r2` trên 480 frame và 150 điểm của 3 ảnh chung.

- `eye` đồng thuận 77,1% trên 471 frame có nhãn tham chiếu quan sát được.
- Theo ngưỡng so khớp của công cụ, chưa có cặp sự kiện nào khớp.
- Landmark có 89/150 điểm trong dung sai. NME là 2,16%.

Đây là số liệu đồng thuận giữa hai bản gán. Nhóm cần phân xử trước khi xác nhận lỗi và tính tỷ lệ theo từng tầng QC.

## Việc cần chốt

- [ ] Xác nhận ZIP landmark c2 dành cho lượt after sau khi review. ZIP mới có đúng 4 ảnh nhưng trùng từng byte với bản đã nhận trước đó. Nếu giữ nguyên nhãn sau review, ghi căn cứ đã xem và quyết định giữ.
- [ ] Ghi ít nhất ba cờ đã xem trong `qc/review_log.csv`, mỗi cờ có quyết định và bằng chứng.
- [ ] Hoàn thiện `qc_form.csv`, `qc_summary.json` trước/sau và `report.md` theo số mẫu đã kiểm và lỗi đã xác nhận.
- [ ] Chạy lại lượt after trên đủ 3 clip, 12 ảnh rồi gom hồ sơ nộp.

[Checklist và số ZIP đang có](CHECKLIST_XUAT_ZIP_G01.md)
