# 01_ba_gac_xe_loi: Ba gác, xe lôi, xe tự chế

- **Số ảnh cần:** 30
- **Lớp trọng tâm:** Other vehicle (3) — model đang 0 điểm
- **Vì sao cần:** Lớp Other vehicle hầu như không có trong dữ liệu public, model hiện chưa từng thấy.
- **Tìm ảnh ở đâu:** Chợ đầu mối, khu công trình, đường nhỏ khu dân cư. Roboflow `vietnam_vehicles` (lớp xe_ba_gac, CC BY 4.0) – chỉ lấy ảnh, gán lại.

## Quy tắc riêng của tập này
- Ba gác máy, xe lôi (xe máy kéo thùng), xe tự chế → **một polygon Other vehicle** gồm xe + thùng + hàng + **người lái/ngồi trên xe**.
- Xe máy kéo thùng phía sau → cả cụm là Other vehicle, **không** vẽ Motorcyclist riêng.
- Xe đẩy tay, xe kéo tay (không động cơ) → **không gán**; người đẩy/kéo là Pedestrian.
- Hàng chất cao trên ba gác thuộc mask xe.

## Quy tắc chung (áp dụng cho mọi tập)
- Ảnh thật, đường phố Việt Nam, ưu tiên góc nhìn **từ xe trên đường** (cao 1–1,5 m). Cạnh dài ≥ 1280 px. Không watermark, không ảnh báo chí, không Google Street View.
- **Gán TẤT CẢ đối tượng của 11 lớp có trong ảnh**, không chỉ lớp trọng tâm của tập.
- Polygon sát viền (dùng công cụ AI/SAM của CVAT rồi chỉnh tay). Không phủ bóng đổ, quầng đèn, phản chiếu.
- Không chồng mask: vật phía trước giữ pixel (z-order cao hơn). Vật bị che thành nhiều mảnh: vẽ từng mảnh rồi **Group** (phím G).
- Bỏ qua vật có cạnh ngắn < 1,25% cạnh dài ảnh (≈16 px ở ảnh 1280). Lớn hơn mà nhận ra lớp → phải gán.
- Ghi nguồn từng ảnh vào `nguon_anh.csv` của tập (tên file, nguồn, link, tác giả, license, ngày, người gán).
- Đặt **5 ảnh đẹp nhất** của tập vào thư mục `val/` (không dùng để train, chỉ để đo), phần còn lại vào `train/`.
- Xuất CVAT: **"CVAT for images 1.1"**, tick **Save images**, tên file `<tên tập>_<tên người>_<MMDD>.zip`, để vào `xuat_cvat/` của tập.
- Chi tiết đầy đủ: `../GUIDELINE_v2.md`. Ghi chú nhanh: `../GHI_CHU_LABEL_VA_NGUON_ANH.md`.

## Checklist trước khi xuất
- [ ] Đủ 30 ảnh, mỗi ảnh có một dòng trong `nguon_anh.csv`
- [ ] Mọi đối tượng 11 lớp trên ngưỡng đã được gán (không chỉ lớp trọng tâm)
- [ ] Không có mask chồng nhau, không có hộp chữ nhật thô
- [ ] Motorcyclist/Cyclist là một polygon gồm cả xe và người
- [ ] Đã xuất "CVAT for images 1.1" + Save images vào `xuat_cvat/`
