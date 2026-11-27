# Ghi chú cho người gán nhãn tay + yêu cầu nguồn ảnh (Đội 63 – 27/11)

Đọc trang này TRƯỚC khi vẽ. Guideline đầy đủ: `GUIDELINE_v2.md` (đã sửa theo quy ước của BTC).

## A. 6 chỗ guideline cũ của đội SAI so với BTC – sửa ngay
Bộ chấm dùng quy ước của BTC. Gán khác quy ước = model học sai = mất điểm.

| # | Guideline cũ của đội | Quy ước BTC (làm theo cái này) |
|---|---|---|
| 1 | Biển chỉ thấy **mặt sau** → không gán | **Vẫn gán** `Sign` (lưng biển). Đèn nhìn từ phía sau cũng **vẫn gán** |
| 2 | Biển phụ dính liền → **gộp** với biển chính | **Mỗi tấm biển một instance**, kể cả biển phụ gắn bên dưới |
| 3 | Ngưỡng nhỏ "60px" | Bỏ qua chỉ khi cạnh ngắn **< 1,25% cạnh dài ảnh** (≈16 px với ảnh 1280, ≈24 px với ảnh 1920). Vật lớn hơn → **phải gán** |
| 4 | Xe container, xe đầu kéo → `Truck` cả xe | Đầu kéo = `Truck`, **container / rơ-moóc = `Other vehicle`** (2 instance) |
| 5 | Xe máy chở trên thùng xe tải → nằm trong mask xe tải | Gán `Motorcycle` riêng nếu rõ; mask xe tải **không phủ** xe máy |
| 6 | Biển tên đường → không gán | Biển tên đường **là biển giao thông chính thức → gán `Sign`**. Không gán: biển quảng cáo, biển cửa hàng, băng rôn, biển số nhà |
| (+) | Che > 90% → bỏ | BTC không có ngưỡng 90%: phần nhìn thấy **vượt ngưỡng kích thước và nhận ra lớp → gán** |

## B. 10 điểm quan trọng nhất (gắn với điểm yếu model hiện tại)
Kết quả vòng 1 (AP trên val): Other vehicle **0** (không có dữ liệu), Bicycle **0.03**, Traffic light 0.17, Motorcycle 0.19,
Truck 0.22, Cyclist 0.24, Motorcyclist 0.27, Pedestrian 0.30, Car 0.37. Điểm chấm là mask mAP@[.5:.95] → **biên mask sát quyết định điểm**.

1. **Motorcyclist / Cyclist = MỘT polygon** bao xe + mọi người trên xe + hàng buộc trên xe. Không vẽ người riêng. (lỗi phổ biến nhất)
2. **Có người ngồi trên yên = 5/7**, kể cả đang dừng đèn đỏ. Đứng cạnh/dắt xe = `Pedestrian` + `Motorcycle`/`Bicycle`.
3. **Other vehicle** (model đang 0 điểm): ba gác, xe lôi, xích lô, xe lam, xe công trình, máy cày, **rơ-moóc/container**. Người đạp/ngồi gộp vào cùng mask. Gặp là vẽ.
4. **Xe máy đỗ thành hàng**: vẽ từng xe tách được (`Motorcycle`). Đây là lớp model đang yếu.
5. **Đèn giao thông**: phủ **cả hộp đèn** (khung + mọi bóng, kể cả đồng hồ đếm ngược gắn liền), không chỉ bóng đang sáng; mỗi hộp một instance.
6. **Biển báo**: chỉ mặt biển, không cột; mỗi tấm một instance; mặt sau vẫn gán.
7. **Không bỏ sót vật nhỏ** còn trên ngưỡng (người đi bộ xa, biển, đèn): bỏ sót = model học "không có gì ở đây".
8. **Không chồng mask**: vật trước giữ pixel, vật sau chỉ lấy phần lộ ra. Trong CVAT dùng z-order (vật trước ở trên).
9. **Biên sát**: dùng công cụ AI (SAM) của CVAT rồi chỉnh tay; không phủ bóng đổ, quầng đèn, phản chiếu.
10. **Không gán**: người trong ô tô, hình trên áp phích/màn hình, phản chiếu, động vật, xe đẩy tay.

## C. Ưu tiên ảnh nào để vẽ (lợi nhất cho điểm)
Thứ tự ưu tiên khi chọn ảnh để gán:
1. Ảnh có **ba gác, xe lôi, xích lô, xe công trình, xe đầu kéo + rơ-moóc** (Other vehicle).
2. **Dòng xe máy đông** ở nút giao, đèn đỏ (Motorcyclist dày) + **bãi xe máy đỗ** (Motorcycle).
3. **Xe đạp** (người đi + xe dựng) – trường học, chợ, khu dân cư.
4. **Ngã tư có đèn tín hiệu + biển báo VN** (biển tròn xanh/đỏ, tam giác vàng, biển chỉ dẫn xanh, biển phụ).
5. **Điều kiện khó**: đêm, mưa, áo mưa trùm xe, ngược sáng.

Mỗi ảnh nên có ≥ 5 đối tượng. Tránh ảnh chỉ có ô tô trên đường cao tốc vắng.

## D. Yêu cầu nguồn ảnh
**Bắt buộc**
- Ảnh **thật**, đường phố **Việt Nam**, góc nhìn **từ xe trên đường** (camera trên ô tô/xe máy, cao 1–1,5 m, hướng về phía trước): giống camera robotaxi.
- Độ phân giải **≥ 1280 px** cạnh dài, JPG; không filter, không chèn chữ/logo, không ảnh chụp màn hình.
- Với video: **trích 1 khung hình mỗi 2–3 giây** (hoặc khi cảnh thay đổi), bỏ khung gần trùng. Không lấy 10 khung liên tiếp của cùng một cảnh.
- Đa dạng: Hà Nội / TP.HCM / tỉnh; nội đô / ngoại ô / quốc lộ; sáng / trưa / chiều / **đêm**; nắng / **mưa**.
- Ghi lại nguồn của **từng ảnh** (file `nguon_anh.csv`: tên file, nguồn, link, tác giả, license, ngày) → cần cho slide.

**Nguồn nên dùng (từ an toàn nhất)**
1. **Tự quay/chụp**: điện thoại gắn kính lái ô tô hoặc ghi đông xe máy, chạy quanh khu đông xe (chợ, trường, ngã tư lớn), quay 5–10 phút rồi trích khung. An toàn license nhất.
2. **Mapillary** (ảnh đường phố do cộng đồng chụp, có nhiều ảnh ở VN, license CC BY-SA 4.0): tải ảnh khu vực HN/HCM qua mapillary.com hoặc API (cần tạo tài khoản).
3. Ảnh từ **bộ dữ liệu public có ảnh VN** (Roboflow Universe, license CC BY 4.0): chỉ lấy **ảnh**, gán lại nhãn theo 11 lớp của mình.
4. Video dashcam VN trên YouTube: chỉ dùng video có license **Creative Commons** (bộ lọc YouTube), ghi rõ link + tác giả. Không dùng video bản quyền thường.

**Không dùng**: ảnh Google Street View / Google Maps (điều khoản cấm), ảnh báo chí, ảnh có watermark, ảnh từ bộ test/val của BTC.

## D2. Bộ ảnh edge case (mỗi mục một thư mục, ưu tiên từ trên xuống)
Quy tắc: ảnh **trong bối cảnh đường phố** (không ảnh sản phẩm nền trắng, không cận cảnh chiếm cả khung);
**gán TẤT CẢ đối tượng trong ảnh**, không chỉ lớp trọng tâm; mỗi mục để riêng 5 ảnh cho val VN.

| Mục | Số ảnh | Lớp được lợi | Tìm ở đâu |
|---|---|---|---|
| Ba gác, xe lôi, xe tự chế | 30 | Other vehicle (đang 0 điểm) | chợ đầu mối, công trình; Roboflow `vietnam_vehicles` (lớp xe_ba_gac, CC BY 4.0) |
| Xích lô | 20 | Other vehicle | phố cổ HN, Q1 HCM, Huế; Roboflow `vietnam_vehicles` (xe_xich_lo) |
| Đầu kéo + container / rơ-moóc, xe công trình | 20 | Truck + Other vehicle | quốc lộ, cảng; Kaggle `duongtran1909/vietnamese-vehicles-dataset` (camera giao thông HCM, CC0) |
| Xe đạp dựng + người đạp xe | 20 + 20 | Bicycle (0.03), Cyclist | cổng trường giờ tan học, công viên, chợ |
| Xe máy đỗ thành hàng | 20 | Motorcycle (0.19) | vỉa hè, bãi xe chợ/bệnh viện |
| Dòng xe máy dày đặc ở đèn đỏ | 20 | Motorcyclist | ngã tư lớn giờ cao điểm |
| Đèn tín hiệu (có đồng hồ đếm ngược) | 20 | Traffic light (0.17) | ngã tư, chụp từ làn đường |
| Cụm biển báo VN + biển phụ | 20 | Sign | ngã tư, cầu vượt |
| Đêm / mưa, áo mưa trùm xe / ngược sáng | 20 / 20 / 10 | mọi lớp | tự quay buổi tối hoặc ngày mưa |

Lưu ý nguồn: `duongtran1909` là camera giao thông đặt cao (góc nhìn khác camera trên xe), dùng bổ sung, không thay ảnh tự quay.
Kaggle `jaydenguyenx/vietnamese-traffic-signs-detection-and-recognition` có ảnh đường phố HCM rất hợp (biển VN) nhưng **license không rõ** → chỉ dùng nếu BTC cho phép, ghi rõ nguồn.

## E. Quy trình & định mức (đến tối 27/11)
- **80–100 ảnh đầu tiên → bộ VAL VIỆT NAM cố định** (gán kỹ nhất, có người thứ 2 kiểm). Đây là thước đo duy nhất giống bộ test thật.
- Ảnh sau → train vòng 3.
- Định mức thực tế với SAM: **6–10 phút/ảnh đông** → mỗi người ~6–8 ảnh/giờ.
- Khi có model vòng 2 (khoảng 17h), mình có thể **gán nháp tự động** cho ảnh mới (nhập vào CVAT), người chỉ cần sửa → nhanh gấp 2–3 lần.
- Xuất CVAT: **"CVAT for images 1.1"**, tick **Save images**, đặt tên `vn_<ten>_<MMDD>.zip`.
