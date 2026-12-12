# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: BlueTeam
- Số thành viên: 5
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Nhóm chia khúc theo `PHOI_HOP.md` (người 1: frame 0–3, người 2: 3–7, người 3: 7–11, người 4: 11–16, người 5: 16–24). Quy ước đã chốt trong `QUYET_DINH.md`: không gán xe bus lớn vì không có lớp tương ứng. Nhóm không ghi lại số điểm bất đồng riêng của buổi hiệu chỉnh frame 0 và 12.

Cách thực hiện:

- **Phase 1:** năm thành viên nộp tệp cho khúc của mình. Một số tệp được tạo với hỗ trợ của AI hoặc mô hình dự đoán (người 3 dùng trợ lý AI, người 4 dùng PointPillars rồi chỉnh tay).
- **Kiểm chéo và ghép Phase 1:** trợ lý AI (Claude) thực hiện theo yêu cầu của trưởng nhóm; chi tiết trong `KIEM_CHEO.md`. Bản gốc từng người giữ ở `nop_bai/p1/goc/`.
- **Phase 2:** do các thành viên khác bận, trưởng nhóm Phạm Tiến Dũng thực hiện cho cả 25 frame với trợ lý AI. Các tệp `nop_bai/p2/1.json`–`5.json` và `goc/` được cắt theo khúc từ kết quả này, không phải bản làm riêng của từng thành viên.

## 3. Số liệu bất đồng trước và sau xử lý

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 61 | 0 | Chỉ một người gán (28), kích thước lệch quá 15% (24) |
| Phase 2 (`khac_biet_p2.csv`) | 0 | 0 | Không có (Track được tạo thống nhất cho cả chuỗi) |

## 4. Ba ca khó nhất

1. **Ba người đi xa bên phải (`gid` 6, 8, 9; frame 12–15).** Cụm LiDAR cho thấy ba người, nhưng ở Phase 1 có một khối nằm lệch giữa hai cụm và một người bị thiếu. Ở Phase 2, khối được đặt lại theo cụm điểm để giữ đúng ba Track.
2. **Xe van xanh đang chạy tới (`gid` 13; frame 1–23).** Các thành viên gán lẫn `Car` và `Van`. Đối chiếu ảnh camera, chốt là `Van` cho cả Track. Vì xe đang chạy nên không được xử lý như xe đỗ.
3. **Hai người đi cạnh toà nhà bên trái (`gid` 15, 16; frame 12–15).** Hai người đi sát nhau và thiếu khối trong bốn frame nên dễ bị đổi ID. Giữ thứ tự bên trong/bên ngoài như trước đoạn trống và nội suy bốn frame đó.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- Ghi rõ rằng point cloud đã được bù chuyển động: xe ghi hình không nằm ở gốc toạ độ ở các frame sau, nên khoảng cách 40 m và "phía sau xe" phải tính từ vị trí xe của từng frame.
- Quy định cụ thể cho vật nằm một phần hoặc hoàn toàn ngoài mép ảnh.
- Chốt cách gán xe bus và xe van ngay ở buổi hiệu chỉnh, kèm frame ví dụ.
- Kiểm chéo cần soát cả vật bị thiếu trong khúc, không chỉ các frame gối.
