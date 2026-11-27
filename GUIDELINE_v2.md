# GUIDELINE GÁN NHÃN: ẢNH ĐƯỜNG PHỐ GIAO THÔNG VIỆT NAM

- **Dữ liệu:** Ảnh đường phố giao thông Việt Nam
- **Công cụ:** CVAT (polygon + công cụ AI Segment Anything). Xuất: "CVAT for images 1.1", tick Save images.
- **Loại nhãn:** Polygon cho instance segmentation (mỗi đối tượng một mask riêng)

> **v2 (27/11):** đã sửa 6 chỗ lệch với quy ước của BTC (biển mặt sau, biển phụ, ngưỡng kích thước, đầu kéo + rơ-moóc,
> xe chở trên xe tải, biển tên đường) và bỏ ngưỡng che khuất 90%. Các chỗ sửa được đánh dấu "quy ước BTC". Xem thêm `GHI_CHU_LABEL_VA_NGUON_ANH.md`.

---

## 1. Phạm vi và nguyên tắc chung

### 1.1. Bối cảnh

Robotaxi chạy trên đường Việt Nam phải nhận diện đúng từng đối tượng xung quanh. Đó là dòng xe máy dày đặc len sát hông ô tô, xe chở hàng cồng kềnh, xích lô, xe ba gác, người đi bộ băng ngang đường, biển báo và đèn giao thông, trong cả điều kiện nắng gắt, mưa và ban đêm. Nhiều mô hình có sẵn được huấn luyện chủ yếu trên đường phố nước ngoài nên dễ bỏ sót hoặc nhầm các cảnh này. Bộ dữ liệu này được gán nhãn để khắc phục điều đó.

### 1.2. Nhiệm vụ

Với mỗi ảnh, tìm **từng đối tượng** thuộc 11 lớp ở Mục 2 và vẽ **một polygon riêng** bao quanh đối tượng đó.

### 1.3. Nguyên tắc chung

1. **Một đối tượng, một polygon.** Không gộp nhiều đối tượng vào một mask, kể cả khi chúng đứng sát nhau.
2. **Gán nhãn mọi đối tượng nhìn thấy được**, kể cả đối tượng nhỏ, xa hoặc mờ, miễn là còn xác định được lớp (xem Mục 5 về ngưỡng).
3. **Chỉ vẽ phần nhìn thấy.** Với đối tượng bị che khuất, chỉ vẽ phần thấy được, không đoán phần bị che.
4. **Bám sát biên.** Polygon ôm sát viền đối tượng, không chừa nền thừa và không cắt vào đối tượng.
5. **Nhất quán.** Cùng một tình huống phải gán cùng một lớp trong toàn bộ dữ liệu. Khi phân vân, tra Mục 4 và 5 thay vì tự quyết.
6. **Không gán nhãn** những thứ ngoài 11 lớp (đường, vỉa hè, nhà cửa, cây cối, bầu trời, v.v.).

---

## 2. Danh sách class và color map

| ID | Class | Tên tiếng Việt | Bao gồm | Color (RGB) |
|----|-------|----------------|---------|-------------|
| 0 | Car | Ô tô con | Sedan, SUV, hatchback, taxi, xe bán tải nhỏ, minivan, xe 9-15 chỗ | #2080C0 (RGB(32, 128, 192)) |
| 1 | Bus | Xe buýt / xe khách | Xe buýt, xe khách, xe limousine cỡ lớn (16 chỗ) | #204080 (RGB(32, 64, 128)) |
| 2 | Truck | Xe tải | Xe tải các cỡ, xe ben, xe bồn, xe cứu hỏa, **cabin đầu kéo** (container/rơ-moóc phía sau là lớp 3) | #906080 (RGB(144, 96, 128)) |
| 3 | Other vehicle | Phương tiện khác | Xích lô, xe ba gác, xe lam, xe lôi, xe tự chế, **rơ-moóc / container kéo sau đầu kéo**, xe công trình (xúc, ủi, cẩu, lu), máy cày, xe cơ giới khác không thuộc lớp nào ở trên | #3C708C (RGB(60, 112, 140)) |
| 4 | Motorcycle | Xe máy (không người) | Xe máy, xe tay ga đang đỗ hoặc không có người ngồi | #80A0A0 (RGB(128, 160, 160)) |
| 5 | Motorcyclist | Xe máy (có người) | Xe máy cùng toàn bộ người lái và người ngồi sau, kèm hàng hóa chở theo | #31DB31 (RGB(49, 219, 49)) |
| 6 | Bicycle | Xe đạp (không người) | Xe đạp, xe đạp điện không có người | #004040 (RGB(0, 64, 64)) |
| 7 | Cyclist | Xe đạp (có người) | Xe đạp cùng người đi, kèm hàng hóa chở theo | #40A040 (RGB(64, 160, 64)) |
| 8 | Pedestrian | Người đi bộ | Người đi bộ, người đứng, ngồi, đẩy xe hàng; kể cả trẻ em | #80E060 (RGB(128, 224, 96)) |
| 9 | Sign | Biển báo | Biển báo giao thông (mặt biển, không gồm cột) | #94A42F (RGB(148, 164, 47)) |
| 10 | Traffic light | Đèn giao thông | Hộp đèn tín hiệu (không gồm cột) | #D0A000 (RGB(208, 160, 0)) |

### 2.1. Sơ đồ quyết định nhanh

**Bước 1: Có phương tiện hai bánh không?**

- Có người ngồi trên xe máy → **5** (một mask cả người và xe).
- Có người ngồi trên xe đạp → **7** (một mask cả người và xe).
- Xe máy không ai ngồi, kể cả đang dắt → **4**. Người dắt đứng riêng → thêm một instance **8**.
- Xe đạp không ai ngồi, kể cả đang dắt → **6**. Người dắt → thêm một instance **8**.

**Bước 2: Phương tiện bốn bánh trở lên**

- Xe con, bán tải, van, 9–15 chỗ → **0**.
- Xe khách, xe buýt từ 16 chỗ → **1**.
- Xe tải, xe ben, xe bồn, xe cứu hỏa, cabin đầu kéo → **2**.
- Rơ-moóc, ba gác máy, xích lô, xe lam, xe công trình, máy cày, các phương tiện còn lại → **3**.

**Bước 3: Không phải phương tiện**

- Người không ngồi trên xe → **8**.
- Mặt biển báo giao thông → **9**.
- Hộp đèn tín hiệu → **10**.

---

## 3. Quy tắc vẽ mask và xử lý biên

### 3.1. Cách vẽ polygon

- Đặt điểm dày hơn ở chỗ biên cong hoặc phức tạp (bánh xe, gương, đầu người), thưa hơn ở đoạn thẳng.
- Đóng kín polygon. Mỗi polygon thuộc đúng một đối tượng và đúng một lớp.
- Không để các polygon của cùng một đối tượng bị hở hoặc tạo lỗ thừa.

### 3.2. Phần nào của đối tượng được tính

| Đối tượng | Quy tắc |
|-----------|---------|
| Ô tô, xe buýt, xe tải | Gồm thân xe, kính, bánh xe, gương chiếu hậu. Không gồm bóng đổ và phản chiếu dưới đất. |
| Xe máy có người (lớp 5) | **Một mask chung** cho xe + người lái + người ngồi sau + hàng hóa chở theo (mũ, túi, thùng, bao). |
| Xe đạp có người (lớp 7) | Một mask chung cho xe + người đi + hàng hóa chở theo. |
| Biển báo | Chỉ mặt biển. Không gồm cột đỡ. **Mỗi tấm biển một instance, kể cả biển phụ gắn bên dưới** (quy ước BTC). |
| Đèn giao thông | **Cả hộp đèn** (khung + mọi bóng, kể cả đồng hồ đếm ngược gắn liền), không chỉ bóng đang sáng. Không gồm cột, cần đỡ. Nhìn từ phía sau vẫn gán. |
| Người đi bộ | Cả người, kèm đồ mang trên người (balo, túi, ô). Vật đang đẩy/kéo (xe đẩy, vali) thì không gộp, trừ khi dính liền với người không tách được. |

### 3.3. Đối tượng bị che khuất (occlusion)

- Chỉ vẽ phần nhìn thấy. Đối tượng bị che thành nhiều mảnh rời thì dùng nhiều polygon cùng một ID đối tượng, hoặc theo hỗ trợ của công cụ.
- Phần nhìn thấy **vượt ngưỡng kích thước ở 3.5 và nhận ra được lớp** → gán, dù bị che nhiều. Phần thấy quá nhỏ hoặc không nhận ra lớp → bỏ qua. (Bỏ ngưỡng 90% cũ: BTC không dùng ngưỡng này.)
- Khi hai đối tượng chồng nhau, biên chung chạy theo ranh giới thật. Vật phía trước giữ phần của nó, vật phía sau chỉ lấy phần còn lại. Không để hai mask đè lên nhau.

### 3.4. Đối tượng bị cắt ở mép ảnh

- Vẫn gán nhãn nếu nhận ra được lớp. Polygon dừng sát mép ảnh.

### 3.5. Đối tượng nhỏ và xa

- **Ngưỡng BTC:** bỏ qua nếu **cạnh ngắn của hộp bao phần nhìn thấy < 1,25% cạnh dài của ảnh** (≈16 px với ảnh 1280 px, ≈24 px với ảnh 1920 px). Ở sát ngưỡng mà phải đoán lớp → bỏ qua.
- Lớn hơn ngưỡng và nhận ra lớp → **phải gán** (đặc biệt người đi bộ xa, biển báo, đèn: bỏ sót các vật này làm model học sai).

### 3.6. Điều kiện ảnh khó

**Nguyên tắc chung cho mọi ảnh khó:**

1. Gán nhãn theo những gì **nhìn thấy được**, không theo những gì "chắc là có" hoặc suy từ ảnh trước/sau.
2. Phép thử: *"Nếu chỉ nhìn ảnh này, không phóng to quá 200%, người khác có nhận ra lớp của đối tượng không?"* Có → gán. Không → bỏ qua.
3. Có thể chỉnh độ sáng/tương phản trong công cụ để nhìn rõ hơn, nhưng **không** gán nhãn cho thứ chỉ thấy được sau khi chỉnh cực đoan.
4. Vẽ theo biên thật nhìn thấy. Không "làm đẹp" biên bằng hình dạng giả định của loại xe.
5. Đối tượng bị bỏ qua vì điều kiện ảnh không phải là lỗi. Gán nhãn cho thứ không thấy rõ mới là lỗi.

#### 3.6.1. Ánh sáng

| Tình huống | Cách xử lý |
|------------|-----------|
| **Ban đêm, thiếu sáng chung** | Gán nhãn đối tượng nhận ra được nhờ đèn đường, đèn xe, đèn cửa hàng. Vùng tối hoàn toàn (không thấy viền) thì không vẽ và không suy đoán. |
| **Đối tượng chỉ lộ một phần trong bóng tối** | Chỉ vẽ phần được chiếu sáng nếu từ phần đó nhận ra được lớp. Không kéo polygon vào vùng tối để "đủ hình xe". |
| **Chỉ thấy đèn xe, không thấy thân xe** | Có hai đèn pha/đèn hậu cùng nằm trên một thân xe còn nhìn thấy mờ → gán, vẽ theo phần thân thấy được. Chỉ có đốm sáng, không thấy thân → bỏ qua. |
| **Chói đèn pha, lóa (glare, flare)** | Vẽ biên theo phần ngoài vùng lóa. Vùng lóa che mất đối tượng thì áp dụng ngưỡng che khuất ở 3.3. Quầng sáng quanh đèn **không** thuộc đối tượng. |
| **Ngược sáng, bóng đen (silhouette)** | Vẫn gán nếu nhận ra hình dáng (người, xe máy, ô tô). Biên lấy theo đường viền sáng/tối, không mở rộng ra quầng sáng ở nền. |
| **Nắng gắt, vùng cháy sáng (overexposed)** | Vùng trắng cháy không còn chi tiết thì không vẽ qua. Đối tượng vẫn nhận ra được một phần thì chỉ vẽ phần đó. |
| **Bóng đổ mạnh, tương phản gắt (dưới tán cây, gầm cầu)** | Bóng đổ trên đường và trên thân xe: phần thân xe nằm trong bóng vẫn thuộc xe. Bóng đổ **trên mặt đường** thì không thuộc xe. |
| **Hoàng hôn, trời nhá nhem** | Xử lý như đêm nếu đã mất chi tiết, như ngày nếu còn thấy rõ viền. Nhất quán trong cùng một ảnh. |

#### 3.6.2. Thời tiết và môi trường

| Tình huống | Cách xử lý |
|------------|-----------|
| **Mưa nhẹ** | Gán nhãn bình thường. |
| **Mưa lớn, màn mưa dày** | Chỉ gán đối tượng còn nhận ra được lớp. Đối tượng xa bị màn mưa che mờ thì bỏ qua. |
| **Người mặc áo mưa, che ô, trùm áo mưa phủ cả xe** | Vẫn là Motorcyclist/Cyclist/Pedestrian nếu thấy rõ có người trên xe hoặc dáng người. Áo mưa, ô, tấm phủ **thuộc về** mask của đối tượng. |
| **Sương mù, khói, bụi, khói xe** | Đối tượng mờ dần theo khoảng cách: gán đến mức còn nhận ra lớp, phần xa hơn bỏ qua. Khói không thuộc đối tượng. |
| **Nước bắn, vũng nước, đường ngập** | Chỉ vẽ phần xe/người nhô trên mặt nước. Phần chìm hoặc phản chiếu dưới nước không vẽ. Nước bắn tung tóe quanh bánh xe không thuộc xe. |
| **Bụi, bùn bám trên xe** | Vẫn thuộc xe. |
| **Hơi nước, sương trên kính** | Xem 3.6.3 (kính bị mờ). |
| **Nắng chiếu tạo vệt sáng, lóa trên mặt đường ướt** | Không vẽ vệt sáng. |

#### 3.6.3. Chất lượng ảnh và thiết bị thu

| Tình huống | Cách xử lý |
|------------|-----------|
| **Nhòe chuyển động (motion blur)** | Gán nếu nhận ra lớp. Vẽ theo biên **đậm nhất** của vùng nhòe (lõi đối tượng), không vẽ ra toàn bộ vệt nhòe. |
| **Mất nét (out of focus)** | Gán nếu nhận ra lớp. Biên mờ thì vẽ theo đường giữa vùng chuyển tiếp. |
| **Nhiễu hạt, nén JPEG nặng, ảnh độ phân giải thấp** | Gán nếu nhận ra lớp. Không dùng chi tiết "đoán" để vẽ biên. |
| **Vệt nước, giọt mưa, bụi bẩn trên ống kính/kính chắn gió** | Vẽ xuyên qua vết nếu vết nhỏ và đối tượng vẫn liền mạch. Vết lớn che đối tượng thì xử lý như che khuất. |
| **Ảnh qua kính chắn gió (dashcam)** | Bỏ qua phần ảnh bị che bởi gạt mưa, nắp capô, đồ vật trong xe, phản chiếu bảng điều khiển. Đối tượng thật bên ngoài thì vẫn gán. |
| **Nắp capô / phần xe chủ** | Không gán (không phải đối tượng của bài toán). |
| **Biến dạng ống kính (fisheye, góc rộng), méo ở rìa ảnh** | Gán theo hình dạng méo thực tế trong ảnh. Không "nắn thẳng". |
| **Ảnh nghiêng, ảnh xoay** | Gán như bình thường. Không sửa ảnh. |
| **Ảnh đen trắng, ảnh hồng ngoại** | Gán nếu nhận ra lớp. Ảnh không còn nhận ra gì → đánh dấu lỗi ảnh (3.6.7). |
| **Rung hình, ảnh chụp lẹm, ảnh bị cắt xấu** | Gán như bình thường theo phần còn lại. |

#### 3.6.4. Che khuất do vật cản môi trường

| Tình huống | Cách xử lý |
|------------|-----------|
| **Cây, cành lá, tán cây** | Che một phần: vẽ phần thấy. Lá nhỏ rải rác che vụn trên đối tượng: vẽ liền qua lá. Cành lớn cắt đôi đối tượng thành hai mảnh: vẽ hai mảnh. |
| **Dây điện, dây cáp, cột mảnh** | Vẽ xuyên qua, coi như không có vật cản. |
| **Cột điện, cột đèn, trụ cầu dày** | Chừa phần bị che. Nếu cột che giữa đối tượng, vẽ hai mảnh cùng một đối tượng. |
| **Hàng rào, lưới, song sắt** | Nếu khe thưa, đối tượng vẫn nhận ra rõ → vẽ liền qua. Khe dày, che gần hết → xử lý như che khuất. |
| **Biển quảng cáo, bạt che, mái che, lều bán hàng** | Chừa phần bị che. |
| **Đối tượng bị che bởi kính** | Phần thấy được qua kính vẫn tính nếu rõ. Phản chiếu trên kính thì không. |
| **Xe lớn che xe nhỏ** | Vẽ phần xe nhỏ lộ ra. Nếu chỉ lộ một góc nhỏ không nhận ra lớp, bỏ qua. |

#### 3.6.5. Cảnh đông đúc và phức tạp (đặc thù Việt Nam)

| Tình huống | Cách xử lý |
|------------|-----------|
| **Dòng xe máy dày đặc, chồng lấn nhau** | Mỗi xe một polygon. Xe phía trước giữ phần của nó, xe phía sau lấy phần còn lại. Xe nào lộ phần nhận ra được (đầu người, bánh xe, đèn, một phần thân) thì gán. |
| **Xe máy đỗ san sát thành hàng (vỉa hè, bãi xe)** | Gán từng xe nhìn thấy rõ. Xe ở sâu bên trong, chỉ lộ tay lái/yên không rõ → bỏ qua. Không gán cả hàng thành một mask. |
| **Người ngồi sau lưng người lái, che nhau** | Cùng một mask Motorcyclist (đã gộp). |
| **Xe máy chở 3-4 người, trẻ em kẹp giữa** | Một mask chung cho toàn bộ xe và mọi người trên đó. |
| **Xe máy chở hàng cồng kềnh (cọc, ống, lồng gà, xốp, bình gas, thang)** | Hàng hóa dính vào xe là một phần của mask Motorcyclist. Hàng nhô ra rất xa khỏi xe (trên khoảng 1 thân xe) vẫn gộp nếu chắc chắn thuộc xe. |
| **Xe máy chở người nhưng người không ngồi (đứng, đi bộ cạnh, đang dắt)** | Người là Pedestrian, xe là Motorcycle. |
| **Xe tải/ô tô chở hàng chồng cao, phủ bạt** | Hàng và bạt thuộc mask xe. |
| **Xe đẩy hàng rong, quán vỉa hè, hàng rong dắt xe** | Người là Pedestrian. Xe đẩy không phải lớp nào (không gán), trừ khi là xích lô/ba gác theo định nghĩa lớp 3. |
| **Đám đông người đi bộ chen nhau (chợ, lễ hội)** | Từng người một polygon. Người nào chỉ lộ đầu/vai quá nhỏ, không thể tách khỏi người bên cạnh → bỏ qua. |
| **Người đứng sát nhau, chồng nhau** | Tách theo ranh giới thân người. Không gộp. |
| **Người ngồi/đứng trên xe đang đỗ, người ngồi ghế nhựa ven đường** | Người ngồi ghế → Pedestrian. Người ngồi trên xe máy đỗ → vẫn Motorcyclist (lớp 5) vì có người trên xe. |
| **Xe buýt/xe khách đông, người thò đầu ra cửa sổ, bám cửa** | Người nằm trong thân xe thì thuộc mask xe. Người đứng hẳn ngoài xe → Pedestrian. |
| **Xích lô có khách, ba gác chất hàng** | Gộp xe, hàng và khách ngồi thành một mask Other vehicle. |

#### 3.6.6. Biển báo và đèn giao thông trong ảnh khó

| Tình huống | Cách xử lý |
|------------|-----------|
| **Biển báo nhỏ, ở xa** | Gán nếu kích thước đạt ngưỡng ở 3.5 và vẫn nhận ra là biển giao thông. Không cần đọc được nội dung biển. |
| **Biển báo nghiêng, lệch góc, nhìn từ cạnh** | Gán. Polygon vẽ theo hình thực tế trong ảnh (có thể thành hình thang/hình dẹt). |
| **Biển báo chỉ thấy mặt sau** | **Vẫn gán `Sign`** (quy ước BTC: lưng biển vẫn gán). Vẽ theo mặt sau tấm biển, không gồm cột. |
| **Biển báo bị che một phần bởi cành cây, xe, dây điện** | Vẽ phần thấy được theo quy tắc che khuất. Che trên 90% thì bỏ qua. |
| **Biển báo bẩn, phai màu, rỉ sét, bị bóp méo** | Vẫn gán nếu nhận ra là biển giao thông. |
| **Biển báo phản quang ban đêm, chói đèn pha** | Vẽ theo mặt biển, không vẽ quầng sáng. |
| **Biển báo điện tử, biển LED thay đổi nội dung** | Gán nếu là biển báo giao thông. Quảng cáo LED thì không. |
| **Cụm nhiều biển gắn chung một cột** | **Mỗi tấm biển một polygon riêng, kể cả biển phụ** gắn sát bên dưới. |
| **Biển trên giá long môn, cổng chào, cầu vượt** | Gán nếu là biển giao thông, vẽ mặt biển. |
| **Đèn giao thông tắt, hỏng, không sáng** | Vẫn gán nếu còn nhận ra hộp đèn. |
| **Đèn giao thông sáng, chói, quầng sáng ban đêm** | Vẽ theo hộp đèn, không vẽ quầng sáng. Chỉ thấy đốm sáng đơn mà không thấy hộp → gán nếu chắc chắn là đèn tín hiệu và kích thước đạt ngưỡng, ngược lại bỏ qua. |
| **Đèn có đồng hồ đếm ngược** | Đồng hồ gắn liền hộp đèn thì gộp. Đồng hồ tách riêng thì bỏ qua. |
| **Đèn cho người đi bộ, đèn xe đạp** | Vẫn là Traffic light. |
| **Đèn giao thông quay ngang, treo dây, đặt trên cột thấp** | Gán như thường. |
| **Đèn nhấp nháy vàng (cảnh báo)** | Gán nếu là hộp đèn giao thông. |

#### 3.6.7. Phản chiếu, ảnh giả và nội dung không hợp lệ

| Tình huống | Cách xử lý |
|------------|-----------|
| **Phản chiếu trên kính cửa hàng, kính ô tô, vũng nước, thân xe bóng, gương cầu lồi** | Không gán cho hình phản chiếu. Đối tượng thật vẫn gán. |
| **Hình xe, người, biển trên áp phích, tranh tường, biển quảng cáo, màn hình LED** | Không gán. |
| **Xe/người mô hình, tượng, ma-nơ-canh, xe đồ chơi** | Không gán. |
| **Xe đang chở trên xe tải chuyên dụng (xe cứu hộ, xe chở xe)** | Xe được chở nhìn rõ → **instance riêng** theo lớp của nó; mask xe tải **không phủ** xe được chở (quy ước BTC). Bị che gần hết → bỏ qua. |
| **Ảnh bị lỗi (đen, trắng toàn bộ, hỏng, nhòe hoàn toàn, mất dữ liệu)** | Không gán nhãn. Đánh dấu "ảnh lỗi" theo quy trình của dự án. |
| **Ảnh trùng, gần giống nhau liên tiếp** | Gán độc lập từng ảnh, nhất quán với nhau. Báo cho reviewer nếu phát hiện trùng. |

#### 3.6.8. Bảng quyết định nhanh

| Mức nhìn thấy | Hành động |
|---------------|-----------|
| Nhìn rõ lớp và biên | Gán, vẽ chính xác. |
| Nhận ra lớp nhưng biên mờ, nhòe | Gán, vẽ theo biên hợp lý nhất (xem 5.2). |
| Chỉ thấy một phần, nhưng phần đó đủ để biết lớp | Gán phần thấy được. |
| Chỉ thấy một phần, không đủ biết lớp | Bỏ qua. |
| Chỉ thấy đèn, bóng, quầng sáng, phản chiếu | Bỏ qua. |
| Không chắc lớp, tin trên khoảng 70% | Gán lớp phù hợp nhất (xem 5.1). |
| Không chắc lớp, tin dưới ngưỡng đó | Bỏ qua và đánh dấu để hỏi reviewer. |

> Các ngưỡng cụ thể (ví dụ "trên 1 thân xe", "200%", "90%") là gợi ý ban đầu. Hãy chốt lại sau vài vòng gán nhãn thử với ảnh thật.

### 3.7. Đám đông xe máy

Cảnh xe máy sát nhau là trường hợp thường gặp ở Việt Nam. Vẫn tách từng xe thành một polygon riêng. Nếu hai xe dính nhau và không có ranh giới nhìn thấy, chia theo vị trí bánh xe và người ngồi.

---

## 4. Các cặp class dễ nhầm

| Cặp | Cách phân biệt |
|-----|----------------|
| **Motorcycle (4) vs Motorcyclist (5)** | Có người ngồi trên xe (kể cả đang dừng đèn đỏ) → lớp 5. Xe đỗ hoặc dựng, không ai ngồi → lớp 4. Người đang dắt xe đi bộ bên cạnh: người là Pedestrian (8), xe là Motorcycle (4). |
| **Bicycle (6) vs Cyclist (7)** | Giống cặp trên: có người ngồi trên xe → 7, không có → 6. |
| **Motorcyclist (5) vs Pedestrian (8)** | Người ngồi trên xe máy thì thuộc mask của Motorcyclist, **không** vẽ thêm Pedestrian riêng cho người đó. |
| **Car (0) vs Truck (2)** | Xe bán tải (pickup) cỡ nhỏ → Car. Xe có thùng hàng lớn, chuyên chở hàng, cỡ lớn → Truck. |
| **Bus (1) vs Truck (2)** | Chở người, có nhiều cửa sổ dọc thân → Bus. Chở hàng → Truck. |
| **Other vehicle (3) vs Truck (2)** | Xe ba gác, xe lam, xe lôi, xe ba bánh chở hàng cỡ nhỏ → Other vehicle. Xe tải bốn bánh trở lên → Truck. |
| **Other vehicle (3) vs Motorcyclist (5)** | Xe máy kéo thùng/rơ-moóc (xe lôi, xe ba gác gắn máy) → Other vehicle, vẽ gộp cả xe và thùng. |
| **Sign (9) vs vật giống biển** | Biển báo giao thông chính thống, **kể cả biển tên đường chính thức** và biển tạm công trường → gán. Bảng quảng cáo, biển hiệu cửa hàng, băng rôn, bảng giá, biển số nhà → không gán. |
| **Traffic light (10) vs đèn khác** | Chỉ đèn tín hiệu giao thông. Đèn xe, đèn đường, đèn trang trí → không gán. |
| **Cyclist (7) vs Motorcyclist (5)** | Xe đạp điện: nếu dáng và cách đi giống xe đạp thường → 7. Nếu dáng xe máy (yên dài, thân xe lớn, có chân gác kiểu xe máy) → 5. |

---

## 5. Quy tắc khi class hoặc boundary không rõ

### 5.1. Khi không chắc về class

1. Đối chiếu bảng ở Mục 4.
2. Vẫn không xác định được: chọn lớp **phù hợp nhất theo hình dáng và chức năng** nếu mức chắc chắn trên khoảng 70%.
3. Dưới ngưỡng đó, hoặc đối tượng quá mờ: **bỏ qua**, không đoán bừa. Nhãn sai gây hại cho mô hình hơn nhãn thiếu.
4. Phương tiện cơ giới lạ không thuộc lớp nào: dùng **Other vehicle (3)**.
5. Ghi lại các ca khó vào danh sách để hỏi trưởng nhóm / reviewer, không tự suy diễn.

### 5.2. Khi biên không rõ

- **Biên mờ** (nhòe, ngược sáng, đêm): vẽ theo đường biên hợp lý nhất nhìn thấy được, lệch tối đa vài pixel.
- **Hai đối tượng cùng lớp dính nhau:** tách theo đường phân chia hợp lý (bánh xe, khe hở, hướng thân người). Không gộp thành một.
- **Biên bị che bởi vật cản mỏng** (cột, dây điện, cành cây): vẽ qua vật cản nếu nó rất mảnh. Vật cản dày thì vẽ chừa phần bị che.
- **Đối tượng quá nhỏ không thể vẽ chính xác:** bỏ qua theo ngưỡng ở Mục 3.5.

### 5.3. Quy trình xử lý ca khó

1. Áp dụng quy tắc trong tài liệu này.
2. Nếu quyết định mới có thể lặp lại, bổ sung vào guideline để cả nhóm áp dụng giống nhau.
