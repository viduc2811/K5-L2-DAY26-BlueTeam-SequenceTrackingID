# Báo cáo cá nhân — Nguyễn Minh Hiếu (cập nhật sau Phase 1)

## 1. Thông tin thành viên

- Họ tên: Nguyễn Minh Hiếu
- MSSV: 2A202603091
- Email: 26ai.hieunm11@vinuni.edu.vn
- STT trong nhóm (khớp `5.json`): 5
- Khúc phụ trách (frame): 16–24
- Vai trò trong nhóm: Kiểm hướng và kích thước, viết báo cáo nhóm

## 2. Phần việc phụ trách

Phụ trách gán cuboid ở chín frame từ 16 đến 24. Frame 16 là frame chung với Nguyễn Hoàn Thiện. Vai trò được phân công gồm rà hướng, kích thước ở các frame gối và tổng hợp báo cáo nhóm.

## 3. Đóng góp và tiến độ

- **Phase 1.** Đã nộp bản gốc của khúc 16–24 tại commit 493e21a. Bản gốc có 162 cuboid, mỗi frame có 18 cuboid. Nhóm đã cập nhật bản sau kiểm chéo.
- **Đối chiếu frame 16.** Tôi đã trực tiếp đối chiếu các cuboid trong phần của mình với bản của Nguyễn Hoàn Thiện tại frame gối 16. Trong hai bản sau kiểm chéo, mỗi bên có 5 Pedestrian, 2 Car, 1 Van và 1 Cyclist. Đối chiếu tự động hai tệp cho kết quả 7/9 cuboid trùng lớp và tọa độ. Hai cuboid còn chênh đều thuộc lớp Pedestrian. So với kích thước trong bản của Thiện, mức chênh lớn nhất theo từng chiều là 14,81%, góc hướng chênh khoảng 0,17°. Đây là kết quả đối chiếu dữ liệu đã lưu. Biên bản nhóm ghi phần kiểm chéo trước đó do AI thực hiện.
- **Hiệu chỉnh frame 0 và 12.** Chưa có ghi nhận cá nhân trong báo cáo này.
- **Phase 2.** Sổ ID của nhóm đã đủ trong file SO_ID.csv. Bước tiếp theo là nhận danh sách vật và gid ở frame 16 từ Thiện để nối các vật qua khúc 16–24.

## 4. Bằng chứng

- [Bản gốc cá nhân](../../nop_bai/p1/goc/5.json) và [bản sau kiểm chéo](../../nop_bai/p1/5.json).
- [Bản của Thiện dùng đối chiếu frame 16](../../nop_bai/p1/4.json) và [biên bản kiểm chéo nhóm](../../KIEM_CHEO.md).

## 5. Tự đánh giá

Với tôi, trường hợp khó nhất trong khúc 16–24 là nhóm năm người đi hàng ngang.
