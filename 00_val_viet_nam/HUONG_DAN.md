# 00_val_viet_nam: Bộ VAL Việt Nam cố định (QUAN TRỌNG NHẤT)

- **Số ảnh cần:** 90
- **Lớp trọng tâm:** tất cả 11 lớp
- **Vì sao cần:** Thước đo duy nhất giống bộ test thật. Mọi vòng train sẽ được chấm trên bộ này để chọn bài nộp.
- **Tìm ảnh ở đâu:** Ảnh đường phố VN đa dạng: HN/HCM/tỉnh, nội đô/ngoại ô/quốc lộ, sáng/chiều/đêm, nắng/mưa. Mỗi ảnh ≥ 5 đối tượng. Không lấy ảnh cùng đoạn video với ảnh train.

## Quy tắc riêng của tập này
- Gán kỹ nhất, **người thứ 2 kiểm lại từng ảnh** trước khi xuất.
- Không bỏ sót vật nhỏ trên ngưỡng (người xa, biển, đèn): val thiếu nhãn làm điểm đo sai.
- Cả tập là val, không chia train/val (bỏ qua quy tắc 5 ảnh val ở dưới).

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
- [ ] Đủ 90 ảnh, mỗi ảnh có một dòng trong `nguon_anh.csv`
- [ ] Mọi đối tượng 11 lớp trên ngưỡng đã được gán (không chỉ lớp trọng tâm)
- [ ] Không có mask chồng nhau, không có hộp chữ nhật thô
- [ ] Motorcyclist/Cyclist là một polygon gồm cả xe và người
- [ ] Đã xuất "CVAT for images 1.1" + Save images vào `xuat_cvat/`
