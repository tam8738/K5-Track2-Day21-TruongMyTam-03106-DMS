# Phân xử c1 và c1-r2 · g01

Codex đối chiếu 480 frame của video nguồn `g01-c1.mp4` với hai bản gán, rồi chồng nhãn lên cùng ba ảnh nguồn ở frame 24, 143 và 292. SHA-256 video khớp manifest. Kết quả dưới đây dùng cho c1 và ba ảnh chung. Ngày 08/12/2026, Codex xác nhận nhãn trên CVAT trùng bản xuất c1 after, kiểm tra lại đủ 480 frame và đối chiếu các giá trị sửa ở 10 frame.

## Sự kiện

| Frame | Căn cứ từ video | Quyết định |
|---|---|---|
| 18–33 | Hai mắt nhắm liên tục 16 frame. Frame 17 và 34 vẫn hé. | Giữ `eyes_closed` của Tâm. Bản r2 bỏ sót khoảng này. |
| 90–119 | Miệng mở rồi khép lặp lại đến 109, khép từ 110. | Bỏ `yawn` của Việt. Đây là đoạn nói, sau đó miệng khép. |
| 240–269 | Cả hai mắt chỉ hé đến 248, rồi mở từ 249. | Bỏ `eyes_closed` của Việt. |
| 278–293 | Hai mắt nhắm liên tục 16 frame. Frame 277 và 294 vẫn hé. | Giữ `eyes_closed` của Tâm. Bản r2 bỏ sót khoảng này. |
| 468–479 | Hai mắt đang mở ở 467, nhắm từ 468 đến hết clip. | Giữ `partial_event` và `pending` của Tâm. Ca chạm biên đủ căn cứ để chốt nhãn pending, loại khỏi số event dương tính. |

Kiểm thêm hai đoạn dễ nhầm. Hai mắt nhắm 193–195 có 3 frame nên không tính sự kiện. Miệng mở rộng liên tục 331–359 có 29 frame, giữ `mouth=yawn` nhưng `yawn_event=false` vì thiếu một frame so với ngưỡng.

## Sửa trạng thái bản chính c1

Đã áp dụng trên CVAT và xuất lại ZIP state c1 after ngày 08/12/2026.

| Frame | Giá trị đã áp dụng | Căn cứ |
|---|---|---|
| 110 | `mouth=closed` | Môi đã khép. `mouth=talk` kết thúc ở 109. |
| 140–147 | `eye_left=closed`, `eye_right=open`, `eye=unknown`, `head=front`, `review_reason=asymmetric`, `can_review=true` | Mắt ở bên trái ảnh nhắm, mắt bên phải mở. Đầu vẫn hướng thẳng. Bản chính còn thiếu nhãn mắt trái ở 140–143 và hướng đầu ở 140–147. |
| 277 | `eye_left=half`, `eye_right=half`, `eye=half` | Cả hai mắt đang hé. Frame 278 mới nhắm hẳn. |

Giữ `gaze=unknown` khi video tổng hợp chỉ cho thấy mắt nhìn về phía trước và thiếu căn cứ xác nhận đích nhìn là mặt đường. Phạm vi đếm lỗi state gồm `eye_left`, `eye_right`, `eye`, `mouth` và `head`. Mỗi frame sai ít nhất một trong năm trường được tính một lần.

## Landmark

| Ảnh chung | Kết luận khi đối chiếu đường nét ảnh nguồn |
|---|---|
| 24 và 292 | Cả hai mắt nhắm. Giữ đường mí theo bản c1. Bản r2 đặt một số điểm mí trên vào vùng da phía trên đường mí nhắm. |
| 143 | Mắt trái ảnh nhắm, mắt phải ảnh mở. Giữ đường mí trái của c1. Góc ngoài mắt phải `p26` của r2 nằm lệch về phía da; bản c1 sát góc mắt hơn. |
| Cả ba ảnh | Viền môi của c1 bám ảnh nguồn hơn. Ở cả ba ảnh, tâm viền môi trong phía trên `p44` của r2 thấp hơn mép thấy được. Vị trí các điểm trung gian còn lại trên cung lông mày và đường cong không có kết luận lỗi riêng khi chưa đủ căn cứ định vị. |

Chấm dung sai ±5 px theo từng trục trên **8 điểm được chọn từ các ca bất đồng rõ**, gồm 5 tâm mí nhắm `p16/p24` và 3 điểm `p44`. Việc chồng nhãn đã bao quát ba ảnh. Mẫu 8 điểm không dùng để suy rộng tỷ lệ lỗi cho 150 điểm.

## Số liệu theo phạm vi đã phân xử

| Mẫu c1 | Lỗi bản chính before | Lỗi bản chính after hiện tại | Lỗi của r2 |
|---|---:|---:|---:|
| 480 frame, năm trường state nêu trên | 10 | 0 | 195 |
| 8 điểm landmark được chọn | 0 | 0 | 8 |
| 4 ứng viên event từ hai bản, bỏ ca chạm biên | 0 | 0 | 4 |

Kết quả state after đã tính lại từ bản xuất CVAT mới. Mẫu landmark và ứng viên event có cùng kết quả trước/sau. Giữ `c1-r2` làm bản gán độc lập đã bàn giao.

Chi tiết từng frame, điểm mẫu và event lưu cục bộ trong `work/submission-verify/adjudication/` ở ba tệp `state_decisions.csv`, `landmark_sample.csv` và `event_decisions.csv`. Mẫu c1 đã được xác nhận. Quyết định QC nhóm vẫn Hold vì phần kiểm chất lượng nhãn cho cả nhóm còn dang dở. Bộ `submission/` cục bộ đã dùng ZIP state c1 after mới.
