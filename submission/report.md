# Báo cáo Day 21 DMS · g01

## Kết quả trước và sau

| Phạm vi và kết quả | Before | After |
|---|---:|---:|
| ZIP state và landmark | 6 | 6 |
| Frame trạng thái trong bảng chuẩn hóa | 1.440 | 1.440 |
| Ảnh landmark | 12 | 12 |
| Điểm landmark | 600 | 600 |
| Khoảng sự kiện được ghi | 4 | 4 |
| Dòng trong bảng unknown | 16 | 16 |
| Blocker | 0 | 0 |
| Cờ mức lỗi cấu trúc | 2 | 0 |
| Cờ cần review | 5 | 3 |
| Tổng cờ tự động | 7 | 3 |

Hai lượt dùng cùng phạm vi đầu vào, gồm ba clip và 12 ảnh. Các con số đếm cờ của công cụ. Tỷ lệ lỗi QC cần mẫu đã đối chiếu và lỗi được xác nhận trên chính mẫu đó.

## Các ca đã review

- **Group c1.** Hai ảnh từng có cụm landmark nằm ngoài group của box mặt. Bản sau có box và 7 cụm cùng group, đủ 50 điểm. Box của ảnh LaPa có `face_uid`, và hai cờ group đã hết.
- **Kính râm c2.** Ánh đối chiếu ảnh LaPa. Hai cụm lông mày thiếu căn cứ ước lượng, nên mỗi cụm chuyển 5 điểm sang `outside`. Hai cụm mắt giữ 8 điểm `occluded` mỗi cụm vì Ánh xác nhận vẫn ước lượng được. Cả bốn cụm ghi `visibility_reason=sunglasses`. Hai cờ ngưỡng của cụm mắt vẫn xuất hiện vì không có điểm `visible`, và Ánh ghi quyết định giữ nhãn.
- **Sự kiện chạm biên c1.** Đoạn `eyes_closed` từ frame 468 đến 479 có 12 frame và kết thúc ở biên clip. Đối chiếu video xác nhận nhãn `pending` đúng vì clip kết thúc khi cả hai mắt đang nhắm, và đoạn quan sát được ngắn hơn ngưỡng 16 frame ở 30 fps.

Nhật ký đối chiếu khớp cả 7 mã cờ của bản before, với 4 dòng `fixed` và 3 dòng `false_positive`. Phiếu QC có 19 trong 54 dòng đã điền, gồm 17 `pass`, 1 `fail` và 1 `n/a`.

## Đồng thuận c1 và bản gán độc lập

Đã so sánh 480 frame và 150 điểm trên 3 ảnh chung. Thuộc tính `eye` đồng thuận 77,1% trên 471 frame có nhãn quan sát được ở bản dùng để đối chiếu. Landmark có 89/150 điểm trong dung sai, với NME 2,16%. Công cụ ghi nhận 0 cặp sự kiện khớp theo ngưỡng so sánh và 2 sự kiện chưa ghép ở mỗi bản.

Đối chiếu clip nguồn xác nhận hai khoảng nhắm mắt của bản chính và bác bỏ hai sự kiện do bản r2 gán. Đã ghi các thay đổi state cho 10 frame và kết quả đối chiếu ba ảnh chung. Ánh chưa xác nhận lượt phân xử này. [Quyết định theo từng ca](qc/adjudication_c1.md)

## Quyết định QC · Hold

| Tầng QC | Mẫu số và lỗi đã xác nhận before | Mẫu số và lỗi đã xác nhận after |
|---|---|---|
| Frame trạng thái c1, 5 trường | 10 lỗi / 480 frame | 10 lỗi / 480 frame |
| Điểm landmark trên ba ảnh c1 | 0 lỗi / 8 điểm mẫu | 0 lỗi / 8 điểm mẫu |
| Ứng viên event c1 | 0 lỗi / 4 ứng viên | 0 lỗi / 4 ứng viên |

Tệp JSON ghi số liệu của mẫu c1 đã đối chiếu. Giữ Hold ở cả hai lượt trong khi Ánh xác nhận và nhóm hoàn tất phạm vi QC. Các thay đổi state đã ghi chưa được áp dụng vào bản xuất after. [Tóm tắt QC](qc/qc_summary.json)
