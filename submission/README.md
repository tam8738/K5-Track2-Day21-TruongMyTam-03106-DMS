# Hồ sơ Day 21 DMS · g01

Thư mục `submission/` trên máy có manifest, 14 ZIP chỉ chứa nhãn, dữ liệu chuẩn hóa lượt after, kết quả check trước/sau và hồ sơ QC. Bản trên GitHub gồm tài liệu và tóm tắt QC dạng tổng hợp. Các lệnh dưới đây dùng bộ tệp trên máy.

Phiên bản dùng cho phần tích hợp của Tâm gồm **CVAT 2.81.0**, **dms_lab 1.1.0** và guideline **dms-lab-v1.1**.

## Chạy lại

Chạy từ gốc repo sau khi kích hoạt môi trường Python của lab.

```sh
python -m dms_lab normalize --input submission/exports/before --manifest submission/manifest --out work/submission-verify/before
python -m dms_lab check --input work/submission-verify/before --out submission/qc/before
python -m dms_lab normalize --input submission/exports/after --manifest submission/manifest --out submission/normalized
python -m dms_lab check --input submission/normalized --out submission/qc/after
python -m dms_lab normalize --input submission/exports/overlap --manifest submission/manifest --out work/submission-verify/overlap
python -m dms_lab compare --ref submission/normalized --pred work/submission-verify/overlap --intersect --out submission/qc/agreement.json
python -m dms_lab qc --before submission/qc/qc_input_before.yaml --input submission/qc/qc_input_after.yaml --out submission/qc/qc_summary.json
```

Hai đầu vào của lệnh `qc` ghi mẫu c1 đã đối chiếu và trạng thái chờ xác nhận ở cấp nhóm. Kết quả và phần cần bổ sung được giải thích trong [báo cáo nhóm](report.md).

## Đóng góp

Nhóm cần bổ sung mã thành viên được phân đầu buổi.

| Thành viên | Đóng góp |
|---|---|
| Tâm | Gán chính c1 và 4 ảnh, sửa group, xuất trước/sau, gom ZIP, chuẩn hóa và chạy check cho nhóm. |
| Ánh | Gán chính c2 và 4 ảnh, đối chiếu visibility trên ảnh LaPa, xuất landmark c2 after, gửi nhật ký review và phiếu QC. |
| Việt | Gán chính c3 và 4 ảnh, gán độc lập c1 và 3 ảnh chung, bàn giao các ZIP trước/sau và overlap. |
