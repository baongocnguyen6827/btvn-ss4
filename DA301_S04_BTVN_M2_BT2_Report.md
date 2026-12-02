# BÁO CÁO PHÂN TÍCH HIỆU SUẤT KÊNH BÁN HÀNG & TÁC ĐỘNG CHIẾT KHẤU (COMMERCIAL CHANNEL PERFORMANCE REPORT)
## Chuỗi Cà phê và Trà Phúc Long (Phúc Long Coffee & Tea)

- **Vai trò thực hiện:** Chuyên viên Phân tích Thương mại (Commercial Data Analyst)
- **Học phần / Bài tập:** DA301 – Session 04 (BTVN M2 – BT2)
- **Dữ liệu đầu vào:** `phuclong_pos_orders.csv`, `phuclong_menu_items.csv`, `DATA_DICTIONARY.md` *(thực thi 100% tiền kiểm định, tính toán và đối soát bằng Python `pandas` 3.1.1 & `numpy` 2.4.6)*
- **Tệp dữ liệu xuất kèm:** `phuclong_channel_performance.csv`

---

## 1. Tiền kiểm định dữ liệu (Data Profiling)

### 1.1. Quy tắc nghiệp vụ đối chiếu từ `DATA_DICTIONARY.md`
- **Công thức doanh thu thương mại:**
  - `Gross_Revenue = Quantity * Unit_Price` (Doanh thu gộp trước chiết khấu, VNĐ)
  - `Net_Amount = Gross_Revenue - Discount_Amount` (Doanh thu thuần thực thu, VNĐ) $\Leftrightarrow$ `Gross_Revenue == Net_Amount + Discount_Amount`
- **Bộ chỉ số đối soát chuẩn (Control Totals):**
  - Tổng số bản ghi POS = **460**
  - Tổng doanh thu thuần `SUM(Net_Amount)` = **31,823,000 VNĐ**
  - Tổng sản lượng bán `SUM(Quantity)` = **683 sản phẩm**
  - Tỷ lệ đơn giao hàng qua ứng dụng (`GrabFood` + `ShopeeFood`) = **47.4%**

### 1.2. Bảng tóm tắt kết quả tiền kiểm định hai tệp CSV

#### A. Tổng quan chất lượng cấp tệp

| Tệp dữ liệu | Số dòng | Số cột | Khóa chính (PK) | Số ô Null (% Null) | Dòng trùng lặp hoàn toàn | Trùng lặp PK | Trạng thái tiền kiểm định |
| :--- | :---: | :---: | :--- | :---: | :---: | :---: | :--- |
| `phuclong_pos_orders.csv` | **460** | **12** | `Order_Code` (`460/460` duy nhất) | **0** (`0.00%`) | **0** | **0** | Đạt chuẩn phân tích thương mại |
| `phuclong_menu_items.csv` | **35** | **6** | `SKU` (`35/35` duy nhất) | **0** (`0.00%`) | **0** | **0** | Đạt chuẩn tham chiếu giá & biên LN |

#### B. Kiểm tra lược đồ (Schema) & Kiểu dữ liệu
- **`phuclong_pos_orders.csv` (12 cột):** `Order_Code` (`str`), `Store_Code` (`str`), `Store_Format` (`str`), `Order_Channel` (`str` — 4 kênh: `Dine_In`, `Take_Away`, `GrabFood`, `ShopeeFood`), `Order_Date` (`str`), `Hour_Of_Day` (`int64`), `SKU` (`str`), `Quantity` (`int64`), `Unit_Price` (`int64`), `Discount_Amount` (`int64`), `Net_Amount` (`int64`), `Payment_Type` (`str`).
- **`phuclong_menu_items.csv` (6 cột):** `SKU` (`str`), `Item_Name` (`str`), `Category` (`str`), `Base_Cost` (`int64`), `Selling_Price` (`int64`), `Margin_Pct` (`float64`).

#### C. Bảng kiểm tra tính hợp lệ & giá trị bất thường ban đầu

| Hạng mục kiểm tra nghiệp vụ | Số bản ghi vi phạm | Kết quả |
| :--- | :---: | :--- |
| Giá trị âm hoặc bằng 0 (`Quantity <= 0`, `Unit_Price <= 0`, `Net_Amount <= 0`) | **0** | Hợp lệ 100% |
| Chiết khấu âm (`Discount_Amount < 0`) | **0** | Hợp lệ 100% |
| Chiết khấu vượt doanh thu gộp (`Discount_Amount > Gross_Revenue`) | **0** | Hợp lệ 100% |
| Sai lệch công thức `Gross_Revenue != Net_Amount + Discount_Amount` | **0** | Khớp tuyệt đối 460/460 đơn |
| Sai lệch đơn giá (`Unit_Price != Selling_Price`) hoặc `SKU` mất khớp | **0** | Khớp tuyệt đối 460/460 đơn |
| Giá vốn bất thường trong thực đơn (`Base_Cost <= 0` hoặc `Selling_Price <= Base_Cost`) | **0** | Hợp lệ 100% |
| **Điểm bất thường thương mại cần lưu ý:** Đơn có tỷ lệ chiết khấu $\ge 20\%$ | **2** | `PL_ORD_10104` (`Dine_In`) và `PL_ORD_10120` (`GrabFood`): mua 2 phần `Topping` (`20,000 VNĐ`), áp giảm `10,000 VNĐ` $\rightarrow$ **chiết khấu 50%** |

---

## 2. Phân tích hiệu suất theo kênh bán hàng (`Order_Channel`) & Đối soát Control Totals

### 2.1. Bảng hiệu suất theo từng kênh bán hàng
*(Sắp xếp theo Tổng doanh thu thuần `SUM(Net_Amount)` giảm dần; xuất đầy đủ tại tệp `phuclong_channel_performance.csv`.)*

| Hạng | Kênh bán hàng (`Order_Channel`) | Số đơn (`Order_Count`) | % Tỷ trọng đơn hàng | Sản lượng (`SUM(Quantity)`) | Tổng doanh thu gộp (`Gross_Revenue`, VNĐ) | Tổng chiết khấu (`Discount_Amount`, VNĐ) | Tổng doanh thu thuần (`Net_Amount`, VNĐ) | % Tỷ trọng DT thuần | Tỷ lệ chiết khấu (`Discount_Rate_%`) | AOV (`VNĐ/đơn`) | Biên LN gộp thực thu* |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | **`Dine_In`** | **120** | **26.09%** | 183 | 8,579,000 | 120,000 | **8,459,000** | **26.58%** | **1.40%** | **70,491.67** | **73.05%** |
| 2 | **`Take_Away`** | **122** | **26.52%** | 176 | 8,276,000 | 105,000 | **8,171,000** | **25.68%** | **1.27%** | **66,975.41** | **72.30%** |
| 3 | **`ShopeeFood`** | **118** | **25.65%** | 164 | 7,884,000 | 65,000 | **7,819,000** | **24.57%** | **0.82%** | **66,262.71** | **72.19%** |
| 4 | **`GrabFood`** | **100** | **21.74%** | 160 | 7,549,000 | 175,000 | **7,374,000** | **23.17%** | **2.32%** | **73,740.00** | **71.41%** |
| — | **Tổng cộng (Total)** | **460** | **100.00%** | **683** | **32,288,000** | **465,000** | **31,823,000** | **100.00%** | **1.44%** | **69,180.43** | **72.27%** |

*\*Biên LN gộp thực thu bổ trợ = `(SUM(Net_Amount) - SUM(Quantity * Base_Cost)) / SUM(Net_Amount)` khi nối thêm giá vốn từ `phuclong_menu_items.csv` (chưa trừ phí hoa hồng nền tảng đối với kênh giao đồ ăn).*

### 2.2. Bảng so sánh tổng hợp: Kênh Giao hàng qua App vs. Kênh Tại quầy

| Nhóm kênh bán hàng | Số đơn | % Tỷ trọng đơn | Doanh thu gộp (VNĐ) | Tổng chiết khấu (VNĐ) | % Quỹ chiết khấu | Doanh thu thuần (VNĐ) | % DT thuần | `Discount_Rate_%` | AOV (VNĐ) | Biên LN gộp thực thu |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Tại quầy (`Dine_In` + `Take_Away`)** | **242** | **52.61%** | 16,855,000 | 225,000 | **48.39%** | **16,630,000** | **52.26%** | **1.33%** | 68,719.01 | **72.68%** |
| **App giao hàng (`GrabFood` + `ShopeeFood`)** | **218** | **47.39%** | 15,433,000 | 240,000 | **51.61%** | **15,193,000** | **47.74%** | **1.56%** | 69,692.66 | **71.81%** |
| **Tổng cộng** | **460** | **100.00%** | **32,288,000** | **465,000** | **100.00%** | **31,823,000** | **100.00%** | **1.44%** | **69,180.43** | **72.27%** |

### 2.3. Đánh giá định lượng: Kênh nào có chất lượng doanh thu tốt nhất?
Xét đồng thời 3 trụ cột chất lượng doanh thu (**quy mô `Net_Amount`**, **giá trị `AOV`** và **mức độ kiểm soát `Discount_Rate_%`**), **`Dine_In` là kênh có chất lượng doanh thu tốt nhất toàn chuỗi Phúc Long**:
1. **Quy mô doanh thu thuần dẫn đầu (`#1/4`):** Đạt **8,459,000 VNĐ** (`26.58%` tổng doanh thu thuần) và sản lượng cao nhất (`183` sản phẩm).
2. **AOV cao thứ 2 toàn chuỗi (`#2/4`):** Đạt **70,491.67 VNĐ/đơn** — vượt trung bình toàn chuỗi (`69,180.43 VNĐ`), cao hơn `Take_Away` `+3,516 VNĐ` và cao hơn `ShopeeFood` `+4,229 VNĐ`.
3. **Chiết khấu kiểm soát tốt & biên lợi nhuận thực thu số 1:** `Discount_Rate_% = 1.40%` (thấp hơn trung bình toàn chuỗi `1.44%` và thấp hơn `GrabFood` `-0.92` điểm phần trăm), đạt **biên lợi nhuận gộp thực thu cao nhất chuỗi (`73.05%`)** và **không phải chi trả phí hoa hồng sàn giao hàng**.

*(So sánh các kênh còn lại: `Take_Away` đứng #2 về chất lượng tổng thể nhờ lượng đơn cao nhất `122` đơn và chiết khấu thấp `1.27%`, nhưng AOV chỉ `66,975 VNĐ`; `ShopeeFood` có chiết khấu trực tiếp thấp nhất `0.82%` nhưng AOV thấp nhất `66,263 VNĐ` và chịu phí sàn ngoài POS; `GrabFood` có AOV cao nhất `73,740 VNĐ` nhưng quy mô doanh thu thuần nhỏ nhất `7,374,000 VNĐ` và bị bào mòn chiết khấu nặng nhất `2.32%`.)*

### 2.4. Xác nhận đối soát bắt buộc với Control Totals chuẩn

| Chỉ tiêu đối soát | Chuẩn `DATA_DICTIONARY.md` | Tổng bảng chi tiết POS | Tổng bảng theo `Order_Channel` | Trạng thái |
| :--- | :---: | :---: | :---: | :---: |
| **Tổng số bản ghi POS** | **460** | **460** | **460** (`120+122+118+100`) | **Khớp 100%** |
| **`SUM(Net_Amount)`** | **31,823,000 VNĐ** | **31,823,000 VNĐ** | **31,823,000 VNĐ** | **Khớp 100%** |
| **`SUM(Quantity)`** | **683 sản phẩm** | **683 sản phẩm** | **683 sản phẩm** | **Khớp 100%** |
| **Tỷ lệ đơn App (`GrabFood + ShopeeFood`)** | **47.4%** | **47.39%** (`218/460` $\approx$ **47.4%**) | **47.39%** (`21.74% + 25.65%` $\approx$ **47.4%**) | **Khớp 100%** |

---

## 3. Nhận định kinh doanh & Khuyến nghị hành động

### 3.1. Các phát hiện định lượng trọng yếu (Key Quantitative Findings)

1. **Phát hiện 1 — Khối App giao hàng bào mòn doanh thu thuần nặng hơn khối Tại quầy, với tâm điểm chi phí khuyến mãi dồn vào `GrabFood`:**
   - Khối giao hàng qua ứng dụng (`GrabFood` + `ShopeeFood`) tạo ra **47.74% doanh thu thuần (`15,193,000 VNĐ`)** nhưng tiêu tốn tới **51.61% tổng quỹ chiết khấu toàn chuỗi (`240,000 / 465,000 VNĐ`)**, đẩy **`Discount_Rate_%` lên `1.56%`** — cao hơn khối Tại quầy (`1.33%`) `+0.23` điểm phần trăm và làm biên lợi nhuận gộp thực thu giảm còn **`71.81%`** (so với **`72.68%`** tại quầy, chưa kể phí hoa hồng nền tảng).
   - Xét riêng từng sàn, **`GrabFood`** là điểm nóng lớn nhất: chỉ đóng góp **21.74% số đơn (`100` đơn)** và **23.17% doanh thu thuần (`7,374,000 VNĐ`)**, nhưng chiếm tới **37.63% tổng tiền chiết khấu toàn hệ thống (`175,000 VNĐ`)**. Tỷ lệ chiết khấu thực tế trên `GrabFood` đạt **`2.32%`** — cao gấp **`1.66` lần `Dine_In` (`1.40%`)**, gấp **`1.83` lần `Take_Away` (`1.27%`)** và gấp **`2.83` lần `ShopeeFood` (`0.82%`)**. Có tới **22.00% số đơn `GrabFood`** áp mã giảm giá (bình quân `7,955 VNĐ`/đơn khuyến mãi), đặc biệt cao tại `GrabFood × Flagship_Mall` (`2.53%`) và `GrabFood × Kiosk_Express` (`2.30%`), kéo biên lợi nhuận gộp thực thu xuống mức thấp nhất chuỗi (**`71.41%`**).

2. **Phát hiện 2 — Sự phân cực chiến lược giữa hai sàn giao hàng (`GrabFood` vs. `ShopeeFood`) và dư địa tăng trưởng AOV tại `Take_Away`:**
   - **`GrabFood`** đạt **AOV cao nhất chuỗi (`73,740.00 VNĐ`, riêng `Street_Front` đạt `86,343.75 VNĐ`)**, nhưng phải trả giá bằng mức chiết khấu cao nhất (`2.32%`) trong khi lượng đơn thấp nhất (`100` đơn), khiến tổng doanh thu thuần đứng cuối bảng (`7,374,000 VNĐ`).
   - Ngược lại, **`ShopeeFood`** có kỷ luật chiết khấu trực tiếp tốt nhất toàn chuỗi (**`0.82%`**, chỉ `65,000 VNĐ` trên `9` đơn khuyến mãi = `7.63%` tỷ lệ áp mã; riêng `Kiosk_Express` chỉ `0.17%`), nhưng **AOV lại thấp nhất (`66,262.71 VNĐ`)** — thấp hơn `GrabFood` `-7,477 VNĐ/đơn` (`-10.1%`).
   - Tại khối trực tiếp, **`Take_Away`** có lượng khách lớn nhất chuỗi (`122` đơn = `26.52%`) và tỷ lệ chiết khấu thấp (`1.27%`), nhưng AOV (`66,975.41 VNĐ`) vẫn thấp hơn `Dine_In` (`70,491.67 VNĐ`) `-3,516 VNĐ/đơn` — cho thấy dư địa lớn để tăng giá trị giỏ hàng mang đi mà không cần giảm giá.

3. **Phát hiện 3 — Rò rỉ chiết khấu trên đơn giá trị nhỏ (lỗ hổng điều kiện voucher):**
   - Kiểm định phát hiện 2 đơn mua lẻ 2 phần `Topping` (`20,000 VNĐ` trên `Dine_In` và `GrabFood`) bị áp mức giảm cố định `10,000 VNĐ` (**chiết khấu thực tế `50%`**), cho thấy hệ thống POS/khuyến mãi chưa thiết lập điều kiện sàn giá trị hóa đơn tối thiểu (Minimum Order Value) chặt chẽ.

---

### 3.2. Khuyến nghị hành động cụ thể cho Ban quản lý Phúc Long

1. **Tái thiết kế cơ chế khuyến mãi có điều kiện (Tiered MOV) trên `GrabFood` nhằm kéo `Discount_Rate_%` từ `2.32%` về `<= 1.50%`:**
   - Thay thế các mã giảm cố định dễ kích hoạt trên `GrabFood` (hiện `22%` đơn được giảm giá, cao nhất tại `Flagship_Mall` `2.53%` và `Kiosk_Express` `2.30%`) bằng **ưu đãi bậc thang gắn chặt ngưỡng hóa đơn tối thiểu**: chỉ giảm `5,000 VNĐ` cho đơn từ `95,000 VNĐ` trở lên và giảm `10,000 VNĐ` cho đơn từ `150,000 VNĐ` trở lên; đồng thời **khóa tuyệt đối việc áp mã cho đơn dưới `50,000 VNĐ` hoặc đơn chỉ gồm `Topping`** trên cả POS lẫn app giao hàng.
   - Chuyển dịch ngân sách đồng tài trợ giảm giá trực tiếp trên `GrabFood` sang **Combo giá trị (Đồ uống + Bánh/Topping)** giúp duy trì AOV `> 73,000 VNĐ` nhưng hạn chế xói mòn biên lợi nhuận ròng sau phí hoa hồng sàn.

2. **Nâng AOV trên `ShopeeFood` (từ `66,263 VNĐ` lên `>= 72,000 VNĐ`) & triển khai chiến dịch chuyển đổi khách hàng App sang Kênh trực tiếp (Own-Channel Migration):**
   - Duy trì kỷ luật chiết khấu `< 1.0%` trên `ShopeeFood` (hiện `0.82%`), tập trung tăng AOV bằng **gợi ý mua thêm Topping (`+10,000 VNĐ`) và gói Combo nhóm 2 ly** — ưu tiên thí điểm tại `ShopeeFood × Kiosk_Express` (`45` đơn nhưng AOV mới `64,956 VNĐ`).
   - Tận dụng `218` đơn giao hàng/tháng (`47.4%` lưu lượng đơn) làm phễu thu hút: in **QR Code nhận ưu đãi độc quyền `5,000 VNĐ` cho đơn đặt trực tiếp qua Phúc Long Member App hoặc `Take_Away`** trên tem ly/hóa đơn giao hàng. Chuyển dịch thành công 15–20% đơn từ sàn giao đồ ăn về kênh trực tiếp giúp Phúc Long tiết kiệm trọn vẹn chi phí hoa hồng nền tảng và nâng biên lợi nhuận ròng thực tế.

3. **Tối ưu hóa giá trị giỏ hàng khối Tại quầy (`Dine_In` & `Take_Away` — chiếm `52.26%` doanh thu thuần):**
   - Với **`Take_Away`** (`122` đơn — kênh đông khách nhất, chiết khấu thấp `1.27%`): triển khai kịch bản nhân viên thu ngân gợi ý upsell combo mang đi (Đồ uống + Croissant/Topping) để kéo AOV từ `66,975 VNĐ` tiệm cận mốc `70,500 VNĐ` của `Dine_In` mà không phải tăng chiết khấu.
   - Với **`Dine_In`** (kênh chất lượng doanh thu #1): rà soát riêng cụm **`Dine_In × Flagship_Mall`** đang có tỷ lệ chiết khấu `1.98%` (cao hơn hẳn `Street_Front` `1.27%` và `Kiosk_Express` `1.16%`) để chuẩn hóa chương trình khuyến mãi tại trung tâm thương mại theo đúng chuẩn toàn chuỗi (`<= 1.40%`).
