# Báo cáo cá nhân — Vi Thanh Đức-2A202603051

## 1. Thông tin thành viên

- Họ tên: Vi Thanh Đức
- MSSV: 2A202603051
- Email: 26ai.ducvt2@vinuni.edu.vn
- STT trong nhóm: 2
- Khúc phụ trách (frame): 3–7
- Vai trò trong nhóm: Giữ guideline

## 2. Phần việc phụ trách

Là người giữ guideline (STT 2) của nhóm BlueTeam (L2, 5 người), tôi phụ trách:

- Giữ sổ `QUYET_DINH.md`: ghi các ca khó và cách nhóm chốt khi hiệu chỉnh frame 0 và 12, và các ca phát sinh sau đó.
- Gán cuboid Phase 1 cho khúc frame 3–7 (gồm hai frame gối 3 và 7).
- Kiểm chéo khúc của người 3 (frame 7–11).
- Phase 2: gộp Track và gán `gid` trong khúc 3–7.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 và 12 bằng chế độ Shape, cùng nhóm đối chiếu và ghi quyết định vào `QUYET_DINH.md`. Ca đã ghi: xe bus lớn không có lớp tương ứng trong 5 lớp nên nhóm chốt không gán, áp dụng cho mọi frame.
- **Phase 1 (cuboid):** Gán cuboid chế độ Shape cho frame 3–7: 75 khối (frame 3: 16, frame 4: 15, frame 5: 15, frame 6: 15, frame 7: 14), gồm 53 Pedestrian, 17 Car, 5 Cyclist; chưa có Track. Xuất `annotations.json` bằng Backup Task, nộp tại `nop_bai/p1/2.json` kèm bản gốc `nop_bai/p1/goc/2.json`. 
- **Kiểm chéo & sửa lỗi:** 
    + Đã kiểm chéo (liệt kê trong KIEM_CHEO.md)
- **Phase 2 (tracking & `gid`):** Phụ trách khúc frame 3–7, gộp các khối Shape của cùng một vật thành Track và gán gid thống nhất với cả nhóm (nhận gid ở frame gối từ người 1, cấp số mới và ghi vào SO_ID.csv). Với vai giữ guideline, tôi ghi các ca chưa rõ phát sinh vào QUYET_DINH.md

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Tôi đã làm tốt khi phân biệt đúng các vật thể ở các frame được giao, tuy nhiên việc xác định tâm và kích cỡ của vật thể còn kém do các điểm point cloud còn ít hoặc tập trung quá nhiều tại 1 chỗ. Xác định đáy cách tâm đôi chút còn lệch, lơ lửng hoặc chìm vào đất vì đường có chỗ cao chỗ thấp.
Bài học rút ra: Khi vật thể nằm ngoài class trong guideline thì không gán, họp lại với nhóm hoặc hỏi lại labcoach.
