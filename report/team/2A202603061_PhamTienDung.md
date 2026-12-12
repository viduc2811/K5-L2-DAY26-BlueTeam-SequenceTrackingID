# Báo cáo cá nhân — Phạm Tiến Dũng-2A202603061

## 1. Thông tin thành viên

- Họ tên: Phạm Tiến Dũng
- MSSV: 2A202603061
- Email: 26ai.dungpt3@vinuni.edu.vn
- STT trong nhóm (khớp `1.json`): 1
- Khúc phụ trách (frame): 0–3
- Vai trò trong nhóm: Trưởng nhóm

## 2. Phần việc phụ trách

Là trưởng nhóm (STT 1) của nhóm BlueTeam (L2, 5 người), tôi phụ trách:

- Dựng khung nhóm: điền `TEAM.md`, chép `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md` từ `mau/` ra thư mục gốc, quản lý repo nhóm.
- Gán cuboid Phase 1 cho khúc frame 0–3 của mình.
- Ghép tệp của cả nhóm bằng `tools/ghep.py`, xử lý `khac_biet_p1.csv` / `khac_biet_p2.csv`, nộp form Phase 1 và push mốc `Phase 1`.
- Ở Phase 2, cấp `gid` trước cho khúc 0–3 và ghi vào `SO_ID.csv`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Chưa ghi nhận, sẽ bổ sung sau khi nhóm đối chiếu và chốt trong `QUYET_DINH.md`.
- **Phase 1 (cuboid):** Tạo task `P1` từ `cvat/d26_nhom_backup.zip` trên CVAT chạy local, gán cuboid chế độ Shape cho frame 0–3: 52 khối (13 khối mỗi frame): 36 Pedestrian, 8 Car, 4 Van, 4 Cyclist; chưa có Track. Sau khi rà lại, tôi đổi một vật (4 khối ở frame 0–3) từ Pedestrian sang Cyclist vì người đó đang ngồi trên xe đạp, rồi xuất lại `annotations.json` trước khi kiểm chéo. Xuất `annotations.json` bằng Backup Task và nộp tại `nop_bai/p1/1.json`, kèm bản gốc `nop_bai/p1/goc/1.json`.
- **Kiểm chéo & sửa lỗi:** Vòng kiểm chéo Phase 1 do trợ lý AI (Claude) thực hiện theo yêu cầu của tôi, đối chiếu point cloud và ảnh camera; chi tiết từng lỗi trong `KIEM_CHEO.md`. Bản gốc trong `goc/` được giữ nguyên.
- **Phase 2 (tracking & `gid`):** Chưa thực hiện tại thời điểm viết; sẽ bổ sung sau khi gộp Track và cấp `gid`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Ghi nhận khác (nếu có): `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Tại thời điểm viết, tôi đã hoàn thành khung nhóm và phần cuboid Phase 1 của khúc 0–3. Các phần hiệu chỉnh, kiểm chéo và Phase 2 chưa làm xong; tôi sẽ cập nhật mục này sau khi hoàn thành.
