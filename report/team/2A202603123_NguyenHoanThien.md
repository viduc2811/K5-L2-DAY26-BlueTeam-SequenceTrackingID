# Báo cáo cá nhân — Nguyễn Hoàn Thiện-2A202603123

## 1. Thông tin thành viên

- Họ tên: Nguyễn Hoàn Thiện
- MSSV: 2A202603123
- Email: 26ai.thiennh@vinuni.edu.vn
- STT trong nhóm (khớp `4.json`): 4
- Khúc phụ trách (frame): 11–16
- Vai trò trong nhóm: QC (`KIEM_CHEO.md`)

## 2. Phần việc phụ trách

Là thành viên thứ 4 (STT 4) của nhóm BlueTeam (L2, 5 người), tôi phụ trách:

- Gán cuboid Phase 1 và thực hiện tracking + gán `gid` Phase 2 cho khúc frame `11–16`.
- Giữ vai trò **QC (`KIEM_CHEO.md`)**: kiểm chéo khúc `16–24` của Người 5 (theo quy tắc `k` kiểm `k+1`), rà soát điều kiện hiển thị trong ảnh camera, ngưỡng khoảng cách `≤ 40 m`, tối thiểu `10` điểm LiDAR và tính nhất quán tại các frame gối nhau (`11` với Người 3, `16` với Người 5).
- Tổng hợp và rà soát biên bản kiểm chéo để nhóm ghép `nop_bai/p1/nhom.json` và `nop_bai/p2/nhom.json`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Thống nhất áp dụng các quy tắc đã chốt trong `QUYET_DINH.md` (không gán xe bus lớn ngoài 5 lớp `Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`; chỉ gán vật thấy trong ảnh camera, cách xe ghi hình `≤ 40 m`, có `≥ 10` điểm LiDAR; không gán xe đạp dựng không người).
- **Phase 1 (cuboid):**
  - Chạy pre-label PointPillars ở ngưỡng `score_thr = 0.6` trên khúc `11–16` (model phát hiện `1` Pedestrian ở frame 13 do khác biệt domain dữ liệu giữa VinFast và tập `.pcd` Day 26).
  - Rà soát và gán bổ sung thủ công trên LiDAR BEV kết hợp đối chiếu ảnh camera `rgb.jpg` cho toàn bộ 6 frame (`11–16`), tạo bản gốc tại `nop_bai/p1/goc/4.json` gồm **`53` khối** (`12 Car`, `12 Van`, `4 Cyclist`, `25 Pedestrian`; phân bổ theo frame: `11: 9`, `12: 7`, `13: 9`, `14: 10`, `15: 9`, `16: 9`).
- **Kiểm chéo & sửa lỗi:**
  - Tiếp nhận góp ý kiểm chéo từ Người 3 và đồng bộ frame gối `11` (với Người 3) và `16` (với Người 5), cập nhật `nop_bai/p1/4.json` còn **`48` khối** (`15 Car`, `6 Van`, `2 Cyclist`, `25 Pedestrian`; theo frame: `11: 13`, `12: 7`, `13: 7`, `14: 6`, `15: 6`, `16: 9`) — sửa độ cao đáy ở frame 15–16, xóa các khối dương tính giả/không lộ trong ảnh và chuẩn hóa lớp `Car`/`Van`.
  - Tham gia kiểm chéo Phase 1 cho khúc `16–24` của Người 5 (`nop_bai/p1/5.json`): ghi nhận loại bỏ `119` khối không lộ trong ảnh camera, xóa `2` khối `0` điểm, đổi `8` khối `Car → Van`, thống nhất frame gối `16` và bổ sung `22` khối còn thiếu đủ điều kiện (`KIEM_CHEO.md`).
- **Phase 2 (tracking & `gid`):** Hoàn tất gộp Track và gán `gid` cho khúc `11–16` trên cơ sở bản ghép `nop_bai/p1/nhom.json`, xuất tại `nop_bai/p2/goc/4.json` và `nop_bai/p2/4.json` gồm **`11` Track** (`CUBOID TRACK`) và **`3` Shape** đơn lẻ (`CUBOID SHAPE` 1 frame) với các mã `gid` (`5`, `7`, `10`) kế thừa nhất quán từ `SO_ID.csv` qua frame gối `11` và bàn giao sang frame gối `16` để ghép `nop_bai/p2/nhom.json`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác: `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`, `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`

## 5. Tự đánh giá và bài học rút ra

- Đã hoàn thành đầy đủ cả hai chặng Phase 1 (`goc/4.json`, `4.json`) và Phase 2 (`goc/4.json`, `4.json`), đồng thời phối hợp kiểm chéo khớp với cả hai đầu frame gối (`11` và `16`), giúp bản ghép nhóm `nop_bai/p1/nhom.json` và `nop_bai/p2/nhom.json` đều đạt `0 lỗi, 0 cảnh báo` qua `tools/kiem_tra.py`.
- Bài học rút ra khi làm QC là luôn phải đối chiếu song song **cả cụm điểm LiDAR lẫn ảnh camera**: nếu chỉ nhìn LiDAR rất dễ gán nhầm các vật khuất hoàn toàn sau xe hoặc ngoài khung hình camera, đồng thời cần chuẩn hóa cùng một mặt phẳng đáy `ground_z` trước khi chuyển sang Phase 2.
