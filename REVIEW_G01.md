# Bàn giao review · Day 21 DMS · g01

Cùng phạm vi 1.440 frame và 12 ảnh, lượt kiểm tra before có 7 cờ và lượt after có 3 cờ. Nhật ký cục bộ `submission/qc/review_log.csv` đối chiếu theo 7 mã cờ của lượt before hiện tại.

| Cờ | Quyết định ghi trong nhật ký |
|---|---|
| `BAD_GROUP-2a90075681`, `BAD_GROUP-77b83def2d` | Đã sửa group của hai ảnh c1, xác minh qua bảng box và landmark after. |
| `VISIBILITY_MIN-a27e2b58aa`, `VISIBILITY_MIN-8e45081fbe` | Ánh đối chiếu ảnh LaPa c2. Hai cụm lông mày được chuyển sang `outside` và ghi `sunglasses`. Hai cờ đã hết. |
| `VISIBILITY_MIN-b4e10728cc`, `VISIBILITY_MIN-0fcbe79f1a` | Ánh xác nhận đủ căn cứ ước lượng vị trí mắt. Giữ `occluded` và ghi `sunglasses`. Hai cờ ngưỡng vẫn hiện và được đánh dấu `false_positive`. |
| `EVENT_DURATION-af1e991e14` | Đoạn nhắm mắt 12 frame ở cuối c1 giữ `pending`. Chờ reviewer phân xử. |

## Việc cần chốt

- [ ] Ánh cùng Tâm và Việt phân xử các bất đồng c1 với c1-r2, gồm ca sự kiện chạm biên.
- [ ] Ghi mẫu số và số lỗi đã xác nhận cho frame trạng thái, điểm landmark và sự kiện ở hai lượt. Cập nhật phiếu và quyết định QC sau phân xử.
- [ ] Nhóm bổ sung mã thành viên chính thức và xác nhận kênh bàn giao bộ ZIP chứa tọa độ landmark.

[Báo cáo và số liệu đồng thuận](submission/report.md) · [Checklist nhóm](CHECKLIST_XUAT_ZIP_G01.md)
