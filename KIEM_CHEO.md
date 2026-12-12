# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| P1 | AI (Claude) thay người 5 → người 1 | 3 | 3 khối Car/Pedestrian | thêm: người 2 thấy vật này ở frame gối, còn thiếu | Đã sửa trong `nop_bai/p1/1.json` |
| P1 | AI (Claude) thay người 5 → người 1 | 3 | 2 khối Cyclist/Pedestrian | thống nhất frame gối với người 2 (lớp/kích thước/hướng) | Đã sửa trong `nop_bai/p1/1.json` |
| P1 | AI (Claude) thay người 5 → người 1 | 0 | 1 khối Van | xóa: xa hơn 40 m | Đã sửa trong `nop_bai/p1/1.json` |
| P1 | AI (Claude) thay người 1 → người 2 | 7 | 1 khối Car | thêm: người 3 thấy vật này ở frame gối, còn thiếu | Đã sửa trong `nop_bai/p1/2.json` |
| P1 | AI (Claude) thay người 1 → người 2 | 3 | 6 khối Pedestrian | thống nhất frame gối với người 1 (lớp/kích thước/hướng) | Đã sửa trong `nop_bai/p1/2.json` |
| P1 | AI (Claude) thay người 1 → người 2 | 7 | 1 khối Pedestrian | thống nhất frame gối với người 3 (lớp/kích thước/hướng) | Đã sửa trong `nop_bai/p1/2.json` |
| P1 | AI (Claude) thay người 1 → người 2 | 6, 7 | 2 khối Pedestrian | xóa: không lộ phần nào trong ảnh camera (sau xe / ngoài khung) | Đã sửa trong `nop_bai/p1/2.json` |
| P1 | AI (Claude) thay người 1 → người 2 | 3, 4, 5, 6, 7 | 5 khối Car | đổi lớp Car -> Van: là xe van xanh đang chạy tới | Đã sửa trong `nop_bai/p1/2.json` |
| P1 | AI (Claude) thay người 2 → người 3 | 7 | 8 khối Car/Cyclist/Pedestrian | thống nhất frame gối với người 2 (lớp/kích thước/hướng) | Đã sửa trong `nop_bai/p1/3.json` |
| P1 | AI (Claude) thay người 2 → người 3 | 7, 8, 9, 10, 11 | 10 khối Pedestrian | xóa: không lộ phần nào trong ảnh camera (sau xe / ngoài khung) | Đã sửa trong `nop_bai/p1/3.json` |
| P1 | AI (Claude) thay người 3 → người 4 | 11 | 6 khối Car/Pedestrian | thêm: người 3 thấy vật này ở frame gối, còn thiếu | Đã sửa trong `nop_bai/p1/4.json` |
| P1 | AI (Claude) thay người 3 → người 4 | 16 | 1 khối Cyclist | thêm: người 5 thấy vật này ở frame gối, còn thiếu | Đã sửa trong `nop_bai/p1/4.json` |
| P1 | AI (Claude) thay người 3 → người 4 | 12, 13, 14, 15 | 4 khối Car | thêm: xe đỗ đã gán ở frame 11, còn thiếu ở frame này | Đã sửa trong `nop_bai/p1/4.json` |
| P1 | AI (Claude) thay người 3 → người 4 | 11 | 5 khối Car/Pedestrian/Van | thống nhất frame gối với người 3 (lớp/kích thước/hướng) | Đã sửa trong `nop_bai/p1/4.json` |
| P1 | AI (Claude) thay người 3 → người 4 | 16 | 2 khối Car/Pedestrian | thống nhất frame gối với người 5 (lớp/kích thước/hướng) | Đã sửa trong `nop_bai/p1/4.json` |
| P1 | AI (Claude) thay người 3 → người 4 | 11, 13, 14, 15, 16 | 7 khối Pedestrian | xóa: không có người trong điểm LiDAR (dương tính giả) | Đã sửa trong `nop_bai/p1/4.json` |
| P1 | AI (Claude) thay người 3 → người 4 | 11, 12, 13, 14, 15, 16 | 6 khối Car | xóa: không có xe trong điểm LiDAR/ảnh (dương tính giả) | Đã sửa trong `nop_bai/p1/4.json` |
| P1 | AI (Claude) thay người 3 → người 4 | 14, 15, 16 | 6 khối Car/Cyclist | xóa: không lộ phần nào trong ảnh camera (sau xe / ngoài khung) | Đã sửa trong `nop_bai/p1/4.json` |
| P1 | AI (Claude) thay người 3 → người 4 | 15 | 9 khối Car/Cyclist/Pedestrian/Van | đáy khối chìm dưới mặt đường, nâng 0.67 m | Đã sửa trong `nop_bai/p1/4.json` |
| P1 | AI (Claude) thay người 3 → người 4 | 16 | 9 khối Car/Cyclist/Pedestrian/Van | đáy khối chìm dưới mặt đường, nâng 1.12 m | Đã sửa trong `nop_bai/p1/4.json` |
| P1 | AI (Claude) thay người 3 → người 4 | 11, 12, 13, 14, 15, 16 | 6 khối Van | đổi lớp Van -> Car theo ảnh | Đã sửa trong `nop_bai/p1/4.json` |
| P1 | AI (Claude) thay người 4 → người 5 | 16 | 1 khối Van | thống nhất frame gối với người 4 (lớp/kích thước/hướng) | Đã sửa trong `nop_bai/p1/5.json` |
| P1 | AI (Claude) thay người 4 → người 5 | 21, 22 | 2 khối Car | xóa: chỉ 0 điểm LiDAR | Đã sửa trong `nop_bai/p1/5.json` |
| P1 | AI (Claude) thay người 4 → người 5 | 16, 17, 18, 19, 20, 21, 22, 23, 24 | 119 khối Car/Cyclist/Pedestrian | xóa: không lộ phần nào trong ảnh camera (sau xe / ngoài khung) | Đã sửa trong `nop_bai/p1/5.json` |
| P1 | AI (Claude) thay người 4 → người 5 | 16, 17 | 2 khối Car | đổi lớp Car -> Van theo ảnh | Đã sửa trong `nop_bai/p1/5.json` |
| P1 | AI (Claude) thay người 4 → người 5 | 18, 19, 20, 21, 22, 23 | 6 khối Car | đổi lớp Car -> Van: là xe van xanh đang chạy tới | Đã sửa trong `nop_bai/p1/5.json` |
| P1 | AI (Claude) thay người 4 → người 5 | 16–24 | 22 khối Car/Pedestrian | Còn thiếu; lấy từ bản Chung sửa (commit 37e3bbe), chỉ giữ khối lộ trong ảnh, ≤40 m, ≥10 điểm | Đã thêm vào `nop_bai/p1/5.json` |
| P1 | AI (Claude) thay người 5 → người 4 | 16 | 3 khối | Chép khối mới ở frame gối từ người 5 | Đã thêm vào `nop_bai/p1/4.json` |
| P1 | AI (Claude) thay người 2 → người 3 | 7–11 | 3.json | Bản sửa sau (commit 37e3bbe) lệch frame gối, dùng lại bản đã kiểm chéo | Đã sửa trong `nop_bai/p1/3.json` |
