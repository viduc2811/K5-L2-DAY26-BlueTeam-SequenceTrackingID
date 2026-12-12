# Ghi chú rà cuboid của Chung — frame 7–11

## Cập nhật bài nộp ngày 12/12/2026

- Chung xác nhận đã sửa xong task 46 và task 48, yêu cầu xuất và push; cho biết Hiếu đã đồng ý thay bản bài nộp của mình.
- Xuất lại bằng Backup Task chính thức của CVAT: task 46 -> `nop_bai/p1/3.json` (75 Shape, frame 7–11); task 48 -> `nop_bai/p1/5.json` (142 Shape, frame 16–24).
- Task 48 gồm bản Chung đã xóa các box thừa và 25 box bổ sung có trợ lý AI hỗ trợ đối chiếu task 46, camera và LiDAR. Khi thêm, giữ nguyên 117 Shape có trước.
- Cả hai bản không có Track, gid để trống. Giữ nguyên các bản xuất đầu tiên trong `nop_bai/p1/goc/`.
- Kiểm tra JSON backup khớp số lượng, frame và tọa độ đọc từ API; tọa độ hữu hạn, kích thước dương. Kiểm tra repo Phase 1 chỉ còn lỗi thiếu tệp ghép nhóm `nop_bai/p1/nhom.json`; lần cập nhật này chỉ thay hai bài cá nhân.
- Các mục bên dưới là lịch sử rà trước lần Chung sửa cuối; số lượng và trạng thái cũ không đại diện bản xuất hiện tại.

## Trạng thái

- Task local: `P1`, task/job `46`, http://localhost:8080/tasks/46/jobs/46.
- Đây là bản nháp có trợ lý AI hỗ trợ đo và nhập cuboid qua API CVAT, chưa được Chung và người kiểm chéo xác nhận; không phải báo cáo cá nhân hoàn chỉnh hay bản nộp cuối.
- Đã rà 65 khối ban đầu và sửa hình học/hướng của 61 khối qua API. Sau khi Chung bổ sung hai pedestrian tại frame 7, đã đối chiếu đủ cụm 5 người bên phải qua frame 8–11 và thêm 13 khối còn thiếu. Hiện có **80 khối**.
- Hai khối Chung tự vẽ tại frame 7 (ID CVAT 5035, 5036) được giữ nguyên tuyệt đối. Toàn bộ 67 khối có trước lần bổ sung cũng không bị sửa/ghi đè.
- `nop_bai/p1/3.json` là bản sau QC, lấy từ Backup Task mới. `nop_bai/p1/goc/3.json` vẫn là bản xuất đầu tiên trước QC, không ghi đè.
- Chỉ có Shape của Phase 1; không có Track và mọi `gid` đều để trống. Phase 2 chưa thực hiện.

| Frame | Số cuboid | Pedestrian |
| ---: | ---: | ---: |
| 7 | 15 | 10 |
| 8 | 16 | 10 |
| 9 | 16 | 10 |
| 10 | 17 | 11 |
| 11 | 16 | 11 |

Tổng 80 khối: 18 Car, 5 Van, 52 Pedestrian, 5 Cyclist.

## Bổ sung pedestrian theo mẫu frame 7 của Chung

- Hai người phía ngoài cụm bên phải được Chung bổ sung ở frame 7. Lần đầu trợ lý đã bỏ sót các khối này khi đối chiếu mép ảnh camera; lần bổ sung dùng trực tiếp các khối Chung xác nhận làm mẫu và đối chiếu cụm LiDAR ở từng frame.
- Thêm 2 khối ở frame 8, 3 ở frame 9, 4 ở frame 10 và 4 ở frame 11. Gồm 8 khối cho hai người Chung bổ sung và 5 khối cho hai người đã có ở đầu khúc nhưng bị thiếu ở các frame cuối.
- Không sao chép nguyên tọa độ sang frame sau: tâm từng khối được căn theo point cloud; giữ chiều rộng, chiều cao của mẫu. Chiều dài của hai mẫu mới thay đổi theo bước chân không quá 0,20 m so với frame 7. Hướng giữ theo mẫu và chuyển động; không nối Track hay cấp `gid`.
- Kiểm tra đủ Top/Side/Front của 13 khối thêm, mỗi khối có ít nhất 52 điểm thân sau khi bỏ lớp 0,10 m sát đáy. Đặt `occlusion=1` cho người phía ngoài bị thiếu điểm thân/đầu ở cuối khúc.
- PATCH `action=create` trả HTTP 200; đọc lại đủ 80 khối, cả 67 khối trước đó giữ nguyên. Không thêm khối ngoài frame 8–11, không có khối trùng gần cùng người trong một frame.

## Kiểm tra ở lần rà 65 khối ban đầu

- Đối chiếu ảnh camera 7–11, xem đủ 65 khối trên ba hình chiếu và tách lát điểm hẹp để tránh nhầm hai người đứng cạnh nhau. Xem thêm frame 0/12/16/24 làm tham khảo cho các xe bị che; những frame này không được sửa.
- Dùng tọa độ cố định cho hai xe đỗ gần; xe van và các vật di chuyển có tọa độ riêng từng frame.
- Cùng một vật giữ kích thước nhất quán trong khúc. Hướng xe đạp và các xe đối diện về phía đầu xe; hướng người đi bộ ước lượng theo chuyển động.
- PATCH API trả HTTP 200; đọc lại đúng 61 khối sửa, tổng 65 khối. ID nội bộ, lớp, thuộc tính và frame được giữ nguyên; chỉ thay `points`. Không sửa ngoài frame 7–11.
- Mỗi khối có 16 giá trị tọa độ hữu hạn, kích thước dương; toàn bộ có ít nhất 12 điểm bên trong sau khi bỏ lớp 0,15 m sát đáy. Các khối được sửa có ít nhất 18 điểm. Đây là kiểm tra hình học, không chứng minh mọi phần bị khuất đã đúng tuyệt đối.
- Kích thước giữ nguyên giữa các frame của cùng vật. Hướng các vật di chuyển lệch dưới 5° so với hướng dịch chuyển trong khúc; hướng đầu các xe đỗ được đối chiếu ảnh camera.
- Bản backup QC đã xuất thành công và JSON trong đó khớp toàn bộ 65 khối đọc lại từ API. SHA256 `goc/3.json` không đổi: `da3bb900dbc714f4e95729eb757603f215ba3e29da0833053e0607b0b24f2150`.
- Chrome debug bị lỗi kết nối ở lần kiểm tra cuối sau QC. Việc xác minh sau lưu dùng API đọc lại, bản backup chính thức và các hình chiếu dựng từ tọa độ đã lưu; không ghi nhận là đã kiểm tra lại giao diện Chrome sau QC.

## Các chỉnh sửa chính

| Nhóm vật | Số khối sửa | Nội dung |
| --- | ---: | --- |
| Xe đỗ gần | 5 | Căn lại nóc/đáy, mở đủ mép thân, hướng 180,23° |
| Xe đỗ giữa | 5 | Căn mũi và mép thân, hướng 182,01°, giữ kích thước qua 5 frame |
| Xe van đang tới | 5 | Căn lại tâm từng frame, mép trước, nóc/đáy; hướng 179,71° |
| Xe sau cây | 4 | Căn mặt trước và vị trí ngang; giữ `uncertain=có` cho phần bị che |
| Xe đạp và người lái | 5 | Bao cả hai bánh và người, hạ đáy sát đường; hướng 181,72° |
| Hai người bên trái | 10 | Căn đáy theo vỉa hè, chỉnh khoảng bao chân và hướng theo chuyển động |
| Ba người ở xa bên phải | 15 | Căn chiều cao/đáy và khoảng bao chân, chỉnh hướng theo chuyển động |
| Nhóm người gần mép phải | 10 | Hạ đáy 5–15 cm, bao đủ bước chân, chỉnh góc hướng nhỏ theo chuyển động |
| Người áo trắng phía sau cây | 2 | Giảm khoảng dư phía trên, căn đáy và hướng 8,02° |

Tổng 61 khối được chỉnh; 4 khối xe xa chỉ rà và giữ ước lượng.

## Cần Chung và nhóm xử lý trước khi nộp

1. **Xe buýt không gán:** theo quyết định số 1 trong `QUYET_DINH.md` vừa đồng bộ từ repo nhóm, không gán xe bus vì ngoài danh sách lớp; áp dụng mọi frame. Không bổ sung Bus dưới lớp Truck/Van.
2. **Xe bị che nhiều:** bốn khối Car xa frame 7–10 và phần khuất của xe sau cây vẫn là ước lượng, giữ `occlusion=2`, `uncertain=có`. Không thể xác nhận độ khít của phần không có điểm. Xe xa ở frame 11 không được gán vì không đủ 10 điểm trong vùng thân đã quan sát.
3. **Người ở mép ảnh và sau cây:** đã bổ sung theo cụm LiDAR và mẫu frame 7 Chung xác nhận. Cần người kiểm chéo xác nhận mức che khuất và `truncated`, nhất là các vật ngoài mép ảnh. Không dùng tổng số khối làm bằng chứng duy nhất rằng đã đủ mọi vật.
4. **Frame gối:** chưa đối chiếu với Đức ở frame 7 và Thiện ở frame 11. Các khối và hướng hiện tại chưa phải đồng thuận nhóm.
5. **Phase 2:** chờ `gid` Đức bàn giao ở frame 7; chưa tự cấp ID hay nối Track. `SO_ID.csv` hiện chỉ có tiêu đề.

Sau khi sửa trong CVAT, xuất lại `nop_bai/p1/3.json`; giữ nguyên tệp `goc/3.json` đã lưu.
