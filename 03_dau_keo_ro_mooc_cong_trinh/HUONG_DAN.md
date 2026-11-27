# 03_dau_keo_ro_mooc_cong_trinh: Đầu kéo + container/rơ-moóc, xe công trình

- **Số ảnh cần:** 20
- **Lớp trọng tâm:** Truck (2) + Other vehicle (3)
- **Vì sao cần:** Quy ước BTC tách đôi xe đầu kéo; rất dễ gán sai thành một Truck.
- **Tìm ảnh ở đâu:** Quốc lộ, đường vào cảng/KCN, công trường. Kaggle `duongtran1909/vietnamese-vehicles-dataset` (camera giao thông HCM, CC0 – góc nhìn cao, chỉ bổ sung).

## Quy tắc riêng của tập này
- **Cabin đầu kéo = Truck**, **container/rơ-moóc/sơ-mi rơ-moóc = Other vehicle**: hai polygon tách ở khớp nối.
- Xe tải thùng liền (không tách rời được) → cả xe là Truck.
- Máy xúc, xe ủi, xe lu, xe cẩu, máy cày → Other vehicle.
- Xe bồn, xe ben, xe trộn bê tông, xe cứu hỏa → Truck.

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
- [ ] Đủ 20 ảnh, mỗi ảnh có một dòng trong `nguon_anh.csv`
- [ ] Mọi đối tượng 11 lớp trên ngưỡng đã được gán (không chỉ lớp trọng tâm)
- [ ] Không có mask chồng nhau, không có hộp chữ nhật thô
- [ ] Motorcyclist/Cyclist là một polygon gồm cả xe và người
- [ ] Đã xuất "CVAT for images 1.1" + Save images vào `xuat_cvat/`
