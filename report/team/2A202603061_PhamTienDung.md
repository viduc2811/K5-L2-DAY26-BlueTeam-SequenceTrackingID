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
- **Phase 2 (tracking & `gid`):** Tôi thực hiện cho cả 25 frame (do các thành viên khác bận), với trợ lý AI (Claude) gộp Track và cấp `gid` qua script/API: 17 `gid`, ghi trong `SO_ID.csv`; `ghep.py --track` báo 0 chỗ cần xem.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Ghi nhận khác (nếu có): `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Đã hoàn thành khung nhóm, cuboid Phase 1 khúc 0–3, ghép Phase 1 và Phase 2 của nhóm. Phần kiểm chéo và tracking dựa nhiều vào trợ lý AI; bài học là cần thống nhất quy ước sớm và chia việc để mỗi người tự làm phần của mình.
