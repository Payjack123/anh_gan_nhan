# Tập ảnh cần thu thập và gán nhãn (Đội 63)

Mỗi thư mục là một tập. Mở `HUONG_DAN.md` trong thư mục trước khi bắt đầu.

Thứ tự ưu tiên: **00 → 01 → 02 → 04 → 05 → 03 → 06 → 07 → 08 → 09 → 10 → 11 → 12**.

| Thư mục | Tập | Số ảnh | Lớp được lợi | Người phụ trách | Đã xong |
|---|---|---|---|---|---|
| `00_val_viet_nam` | Bộ VAL Việt Nam cố định (QUAN TRỌNG NHẤT) | 90 | tất cả 11 lớp | | |
| `01_ba_gac_xe_loi` | Ba gác, xe lôi, xe tự chế | 30 | Other vehicle (3) — model đang 0 điểm | | |
| `02_xich_lo` | Xích lô | 20 | Other vehicle (3) | | |
| `03_dau_keo_ro_mooc_cong_trinh` | Đầu kéo + container/rơ-moóc, xe công trình | 20 | Truck (2) + Other vehicle (3) | | |
| `04_xe_dap_dung` | Xe đạp không người (dựng, đỗ, dắt) | 20 | Bicycle (6) — model đang 0.03 | | |
| `05_nguoi_dap_xe` | Người đi xe đạp | 20 | Cyclist (7) | | |
| `06_xe_may_do_hang` | Xe máy đỗ thành hàng | 20 | Motorcycle (4) — model đang 0.19 | | |
| `07_xe_may_day_dac` | Dòng xe máy dày đặc (đèn đỏ, giờ cao điểm) | 20 | Motorcyclist (5) | | |
| `08_den_tin_hieu` | Đèn tín hiệu giao thông | 20 | Traffic light (10) — model đang 0.17 | | |
| `09_bien_bao_vn` | Biển báo Việt Nam | 20 | Sign (9) | | |
| `10_dem` | Ban đêm | 20 | mọi lớp | | |
| `11_mua_ao_mua` | Mưa, áo mưa trùm xe | 20 | Motorcyclist, Pedestrian | | |
| `12_nguoc_sang` | Ngược sáng, nắng gắt | 10 | mọi lớp | | |

Tổng: 330 ảnh. Thiếu người thì làm xong 00, 01, 02, 04, 05 trước (khoảng 180 ảnh).

Luồng làm việc mỗi tập: `anh_goc/` (ảnh mới thu) → gán trong CVAT → xuất zip vào `xuat_cvat/` + điền `nguon_anh.csv`.
Ảnh đã gán chia vào `train/` và `val/` (5 ảnh val mỗi tập).
