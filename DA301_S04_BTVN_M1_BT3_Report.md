# BÁO CÁO PHÂN TÍCH CƠ CẤU DANH MỤC SẢN PHẨM (CATEGORY PERFORMANCE REPORT)
## Chuỗi Cà phê và Trà Phúc Long (Phúc Long Coffee & Tea)

- **Vai trò thực hiện:** Chuyên viên Phân tích Danh mục Sản phẩm (Category Analyst)
- **Học phần / Bài tập:** DA301 – Session 04 (BTVN M1 – BT3)
- **Dữ liệu đầu vào:** `phuclong_pos_orders.csv`, `phuclong_menu_items.csv`, `DATA_DICTIONARY.md` *(thực thi 100% tiền kiểm định, nối bảng và tính toán bằng Python `pandas` 3.1.1 / `numpy` 2.4.6)*
- **Tệp dữ liệu xuất kèm:** `phuclong_category_summary.csv`

---

## 1. Tiền kiểm định dữ liệu (Data Profiling)

### 1.1. Quy tắc nghiệp vụ đối chiếu từ `DATA_DICTIONARY.md`
- `phuclong_pos_orders.csv` lưu dữ liệu giao dịch POS (`460` dòng × `12` cột), khóa chính `Order_Code` (`PL_ORD_10001`–`PL_ORD_10460`), khóa ngoại `SKU` liên kết với `phuclong_menu_items.csv`. Công thức nghiệp vụ chuẩn: `Net_Amount = Quantity * Unit_Price - Discount_Amount`.
- `phuclong_menu_items.csv` lưu danh mục thực đơn (`35` dòng × `6` cột), khóa chính `SKU` (`SKU_PL_01`–`SKU_PL_35`), kèm `Base_Cost`, `Selling_Price`, `Margin_Pct`.
- **Bộ chỉ số đối soát chuẩn (Control Totals):**
  - Tổng số bản ghi POS = **460**
  - Tổng doanh thu thuần `SUM(Net_Amount)` = **31,823,000 VNĐ**
  - Tổng sản lượng bán `SUM(Quantity)` = **683 sản phẩm**

### 1.2. Bảng tóm tắt cấu trúc & chất lượng hai tệp CSV

#### A. Tổng quan chất lượng cấp tệp

| Tệp dữ liệu | Số dòng | Số cột | Khóa chính (PK) | Số ô Null (% Null) | Dòng trùng lặp hoàn toàn | Trùng lặp PK | Trạng thái tiền kiểm định |
| :--- | :---: | :---: | :--- | :---: | :---: | :---: | :--- |
| `phuclong_pos_orders.csv` | **460** | **12** | `Order_Code` (`460/460` duy nhất) | **0** (`0.00%`) | **0** | **0** | Sạch về cấu trúc, đạt chuẩn nối bảng |
| `phuclong_menu_items.csv` | **35** | **6** | `SKU` (`35/35` duy nhất) | **0** (`0.00%`) | **0** | **0** | Sạch về cấu trúc, khớp 100% công thức biên LN |

#### B. Chi tiết từng cột của `phuclong_pos_orders.csv` (460 dòng × 12 cột)

| Tên cột | Kiểu dữ liệu (`dtype`) | Số Null | % Null | Số giá trị duy nhất | Miền giá trị / Mẫu ghi nhận |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `Order_Code` | `str` | 0 | 0.00% | 460 | `PL_ORD_10001` đến `PL_ORD_10460` |
| `Store_Code` | `str` | 0 | 0.00% | 15 | `PL_STR_01` đến `PL_STR_15` |
| `Store_Format` | `str` | 0 | 0.00% | 3 | `Flagship_Mall`, `Street_Front`, `Kiosk_Express` |
| `Order_Channel` | `str` | 0 | 0.00% | 4 | `Dine_In`, `Take_Away`, `GrabFood`, `ShopeeFood` |
| `Order_Date` | `str` (Date) | 0 | 0.00% | 31 | `2024-10-01` đến `2024-10-31` |
| `Hour_Of_Day` | `int64` | 0 | 0.00% | 14 | `8` đến `21` |
| `SKU` | `str` (FK) | 0 | 0.00% | 35 | `SKU_PL_01` đến `SKU_PL_35` |
| `Quantity` | `int64` | 0 | 0.00% | 4 | `1` đến `4` |
| `Unit_Price` | `int64` | 0 | 0.00% | 13 | `10,000` đến `60,000` (VNĐ) |
| `Discount_Amount` | `int64` | 0 | 0.00% | 3 | `0`, `5,000`, `10,000` (VNĐ) |
| `Net_Amount` | `int64` | 0 | 0.00% | 52 | `10,000` đến `208,000` (VNĐ) |
| `Payment_Type` | `str` | 0 | 0.00% | 4 | `Cash`, `Card`, `Momo`, `VNPay` |

#### C. Chi tiết từng cột của `phuclong_menu_items.csv` (35 dòng × 6 cột)

| Tên cột | Kiểu dữ liệu (`dtype`) | Số Null | % Null | Số giá trị duy nhất | Miền giá trị / Mẫu ghi nhận |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `SKU` | `str` (PK) | 0 | 0.00% | 35 | `SKU_PL_01` đến `SKU_PL_35` |
| `Item_Name` | `str` | 0 | 0.00% | 35 | `Tra Sua Phuc Long` ... `Do uong dac biet PL 35` |
| `Category` | `str` | 0 | 0.00% | 8 | `Specialty`, `Da Xay & Latte`, `Tra Trai Cay`, `Ca Phe`, `Bakery`, `Tra Sua`, `Tra Nguyen Ban`, `Topping` |
| `Base_Cost` | `int64` | 0 | 0.00% | 15 | `2,000` đến `20,000` (VNĐ) |
| `Selling_Price` | `int64` | 0 | 0.00% | 13 | `10,000` đến `60,000` (VNĐ) |
| `Margin_Pct` | `float64` | 0 | 0.00% | 15 | `52.38%` đến `80.00%` |

### 1.3. Kiểm tra giá trị bất thường ban đầu (Initial Anomaly Audit)
- **Tính hợp lệ logic & số học:** `0` bản ghi có `Quantity <= 0`, `Unit_Price <= 0`, `Discount_Amount < 0`, `Net_Amount <= 0`, `Base_Cost <= 0`, hay `Selling_Price <= Base_Cost`. Toàn bộ `460/460` dòng POS thỏa mãn tuyệt đối `Net_Amount == Quantity * Unit_Price - Discount_Amount`, và toàn bộ `35/35` dòng thực đơn khớp công thức `Margin_Pct == (Selling_Price - Base_Cost) / Selling_Price * 100`.
- **Điểm cần lưu ý về nghiệp vụ & cấu trúc:**
  1. **14 đơn hàng giá trị cao vượt ngưỡng Tukey (`> 162,000 VNĐ`):** Đều là đơn nhóm 3–4 ly hợp lệ, khớp 100% đơn giá niêm yết.
  2. **2 đơn `Topping` có tỷ lệ chiết khấu `50%`:** Giao dịch mua 2 phần Topping (`20,000 VNĐ`) áp mã giảm cố định `10,000 VNĐ`.
  3. **Cấu trúc nhóm `Specialty`:** Có tới `20/35` SKU (`SKU_PL_16`–`SKU_PL_35`) mang tên mã hóa chung (`Do uong dac biet PL 16`–`35`) và đồng nhất hoàn toàn mức giá (`Base_Cost = 14,000 VNĐ`, `Selling_Price = 52,000 VNĐ`, `Margin_Pct = 73.08%`).

---

## 2. Phân tích cơ cấu danh mục & Đối soát Control Totals

### 2.1. Kiểm định phép nối `LEFT JOIN`
- **Khóa nối tự động phát hiện:** Cột `SKU` tồn tại đồng nhất ở cả `phuclong_pos_orders.csv` và `phuclong_menu_items.csv`.
- **Kết quả phép nối:** `460` dòng sau nối (`LEFT JOIN`), **`0` đơn hàng mất khớp (`Unmatched SKU = 0`)**, **`0` sai lệch đơn giá (`Unit_Price != Selling_Price = 0`)**. Toàn bộ `35/35` mã SKU trong thực đơn đều phát sinh giao dịch trong kỳ.

### 2.2. Bảng cơ cấu danh mục theo nhóm sản phẩm (`Category`)
*(Sắp xếp theo Tổng doanh thu thuần `SUM(Net_Amount)` giảm dần; đã xuất ra tệp `phuclong_category_summary.csv`.)*

| Hạng | Nhóm sản phẩm (`Category`) | Số SKU | Số đơn hàng | Tổng sản lượng (`SUM(Quantity)`) | % Tỷ trọng sản lượng | Tổng doanh thu thuần (`SUM(Net_Amount)`, VNĐ) | % Tỷ trọng doanh thu | Biên LN gộp BQ (`MEAN(Margin_Pct)`) | Lợi nhuận gộp thực tế (VNĐ)* |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | **`Specialty`** | 20 | 286 | **421** | **61.64%** | **21,587,000** | **67.83%** | **73.08%** | 15,693,000 |
| 2 | **`Da Xay & Latte`** | 3 | 37 | **51** | **7.47%** | **2,892,000** | **9.09%** | **73.14%** | 2,100,000 |
| 3 | **`Tra Trai Cay`** | 2 | 24 | **40** | **5.86%** | **1,970,000** | **6.19%** | **77.58%** | 1,520,000 |
| 4 | **`Ca Phe`** | 2 | 30 | **47** | **6.88%** | **1,780,000** | **5.59%** | **75.47%** | 1,343,000 |
| 5 | **`Bakery`** | 3 | 27 | **44** | **6.44%** | **1,553,000** | **4.88%** | **54.23%** | 823,000 |
| 6 | **`Tra Sua`** | 2 | 20 | **25** | **3.66%** | **1,151,000** | **3.62%** | **73.15%** | 839,000 |
| 7 | **`Tra Nguyen Ban`** | 1 | 10 | **15** | **2.20%** | **515,000** | **1.62%** | **77.14%** | 395,000 |
| 8 | **`Topping`** | 2 | 26 | **40** | **5.86%** | **375,000** | **1.18%** | **77.12%** | 285,000 |
| — | **Tổng cộng (Total)** | **35** | **460** | **683** | **100.00%** | **31,823,000** | **100.00%** | **72.69%** | **22,998,000** |

> *Ghi chú phương pháp tính:*
> - `MEAN(Margin_Pct)` được tính trực tiếp trên bảng giao dịch sau `LEFT JOIN` (phản ánh bình quân biên lợi nhuận niêm yết theo tần suất đơn bán ra). Để đối chiếu thêm, trung bình không trọng số trên 35 SKU danh mục là `72.20%`, và **biên lợi nhuận gộp thực thu sau chiết khấu** toàn chuỗi tính theo `(SUM(Net_Amount) - SUM(Quantity * Base_Cost)) / SUM(Net_Amount)` đạt **`72.27%`** (`22,998,000 / 31,823,000 VNĐ`).

### 2.3. Bảng đối soát bắt buộc với Control Totals chuẩn

| Chỉ tiêu đối soát | Chuẩn `DATA_DICTIONARY.md` | Tổng bảng chi tiết POS sau `LEFT JOIN` | Tổng bảng tổng hợp theo `Category` | Kết quả đối soát |
| :--- | :---: | :---: | :---: | :---: |
| **Tổng số bản ghi POS** | **460** | **460** | **460** | **Khớp 100%** |
| **Tổng doanh thu thuần (`SUM(Net_Amount)`)** | **31,823,000 VNĐ** | **31,823,000 VNĐ** | **31,823,000 VNĐ** | **Khớp 100%** |
| **Tổng sản lượng bán (`SUM(Quantity)`)** | **683 sản phẩm** | **683 sản phẩm** | **683 sản phẩm** | **Khớp 100%** |
| **Tổng tỷ trọng sản lượng / doanh thu** | 100.00% | 100.00% | 100.00% / 100.00% | **Khớp 100%** |

> *Ghi nhận kiểm chứng bổ sung:* Trong khi 3 chỉ số Control Totals khớp tuyệt đối 100%, kiểm tra doanh thu thực tế cấp SKU cho thấy top doanh thu toàn chuỗi đang thuộc về nhóm `Specialty` (`SKU_PL_23`: `1,644,000 VNĐ`, `SKU_PL_21`: `1,639,000 VNĐ`), còn trong nhóm 10 món chủ lực thì `SKU_PL_09` (`Tra Xanh Da Xay`: `1,165,000 VNĐ`) và `SKU_PL_07` (`Ca Phe Sua Da`: `1,115,000 VNĐ`) đứng trên `SKU_PL_02` (`Tra Dao Cam Sa`: `980,000 VNĐ`) và `SKU_PL_01` (`Tra Sua Phuc Long`: `580,000 VNĐ`) — khác với ghi chú mô tả chung ở mục 3 của `DATA_DICTIONARY.md`. Báo cáo bám sát 100% số liệu tính toán thực tế từ tệp CSV.

---

## 3. Nhận định kinh doanh & Khuyến nghị hành động

### 3.1. Các phát hiện định lượng trọng yếu (Key Quantitative Findings)

1. **Phát hiện 1 — Mất cân đối cơ cấu & Rủi ro phụ thuộc cao vào nhóm `Specialty`:**
   - Nhóm **`Specialty`** (`20/35` SKU, chiếm `57.1%` số lượng mã thực đơn) đang gánh tới **61.64% tổng sản lượng (`421/683` sản phẩm)**, **67.83% tổng doanh thu thuần (`21,587,000 VNĐ`)** và **68.24% tổng lợi nhuận gộp thực tế (`15,693,000 VNĐ`)**, với biên lợi nhuận bình quân **73.08%** (doanh thu trung bình đạt `1,079,350 VNĐ/SKU`).
   - Ngược lại, toàn bộ **5 nhóm đồ uống đặc trưng định vị thương hiệu Phúc Long** (`Da Xay & Latte`, `Tra Trai Cay`, `Ca Phe`, `Tra Sua`, `Tra Nguyen Ban` — tổng cộng 10 SKU) chỉ đóng góp **26.06% sản lượng (`178` sản phẩm)** và **26.11% doanh thu (`8,308,000 VNĐ`)**. Đặc biệt, nhóm biểu tượng **`Tra Sua`** chỉ đạt **3.62% doanh thu (`1,151,000 VNĐ`, `25` sản phẩm)** — thấp hơn cả nhóm `Bakery`.

2. **Phát hiện 2 — "Mỏ vàng biên lợi nhuận" (`Tra Trai Cay`, `Tra Nguyen Ban`, `Ca Phe`, `Topping`) đang bị khai thác dưới tiềm năng:**
   - Các nhóm sản phẩm có **biên lợi nhuận gộp bình quân cao nhất hệ thống** lần lượt là **`Tra Trai Cay` (`77.58%`)**, **`Tra Nguyen Ban` (`77.14%`)**, **`Topping` (`77.12%`)** và **`Ca Phe` (`75.47%`)** — đều vượt nhóm chủ lực `Specialty` (`73.08%`) từ **+2.39 đến +4.50 điểm phần trăm**.
   - Tuy nhiên, tổng tỷ trọng doanh thu của 3 nhóm đồ uống biên cao nhất (`Tra Trai Cay` + `Ca Phe` + `Tra Nguyen Ban`) mới đạt **13.40% (`4,265,000 VNĐ`, `102` sản phẩm)**, trong đó `Tra Nguyen Ban` chỉ có vỏn vẹn **1 SKU** (`1.62%` doanh thu, `15` sản phẩm). Tương tự, `Topping` có biên lợi nhuận cao thứ 3 toàn chuỗi (`77.12%`) nhưng chỉ tạo ra **1.18% doanh thu (`375,000 VNĐ`, `40` sản phẩm)**.

3. **Phát hiện 3 — `Bakery` là điểm trũng biên lợi nhuận kéo giảm hiệu suất sinh lời toàn danh mục:**
   - Nhóm **`Bakery`** (`3` SKU) chiếm **6.44% sản lượng (`44` sản phẩm)** và **4.88% doanh thu (`1,553,000 VNĐ`)**, nhưng chỉ đạt biên lợi nhuận gộp bình quân **`54.23%`** (biên thực thu sau chiết khấu chỉ **`52.99%`**) — thấp hơn tới **18.46 điểm phần trăm** so với trung bình toàn chuỗi (`72.69%`). Do đó, nhóm này chỉ đóng góp **3.58% tổng lợi nhuận gộp (`823,000 VNĐ`)**.

---

### 3.2. Khuyến nghị hành động cụ thể cho Phòng R&D và Ban quản lý Phúc Long

1. **Phòng R&D — Mở rộng chiều sâu nhóm đồ uống "Biên cao – Bản sắc thương hiệu" (`Tra Trai Cay`, `Tra Nguyen Ban`, `Tra Sua`) & Tinh gọn danh mục `Specialty`:**
   - **Mở rộng SKU biên > 75%:** Phát triển thêm **2–3 SKU mới** cho nhóm `Tra Nguyen Ban` (hiện mới có 1 SKU, biên `77.14%`) và `Tra Trai Cay` (hiện có 2 SKU, biên cao nhất `77.58%`), tận dụng thế mạnh cốt lõi về cốt trà của Phúc Long (ví dụ: dòng trà trái cây nhiệt đới theo mùa, trà Ô Long nguyên bản ít đường). Mục tiêu nâng tỷ trọng doanh thu 3 nhóm `Tra Trai Cay` + `Ca Phe` + `Tra Nguyen Ban` từ **13.40%** lên **22–25%**, qua đó kéo tăng biên lợi nhuận gộp bình quân toàn chuỗi thêm `+0.8` đến `+1.2` điểm phần trăm.
   - **Rà soát & chuẩn hóa 20 SKU `Specialty`:** Thực hiện đánh giá hiệu suất từng SKU trong nhóm `Specialty` (hiện chiếm 57% số mã thực đơn nhưng đồng nhất giá vốn `14,000đ`/giá bán `52,000đ` và chưa có tên định vị rõ), cắt giảm 20–30% các SKU có tốc độ quay vòng thấp nhất để giảm hao hụt nguyên liệu và giảm áp lực pha chế giờ cao điểm.

2. **Phòng R&D & Ban quản lý Thương mại — Tái thiết kế bài toán lợi nhuận cho `Bakery` (từ `54.23%` lên `> 60%`):**
   - **Tối ưu giá vốn (`Base_Cost`) cấp R&D/Thu mua:** Rà soát công thức và đàm phán nhà cung cấp/bếp trung tâm cho 2 mã có giá vốn cao nhất là `Banh Tiramisu` (`Base_Cost = 20,000đ`, biên `52.38%`) và `Banh Trung Muoi Chay` (`Base_Cost = 18,000đ`, biên `52.63%`), đặt mục tiêu giảm `10–15%` giá vốn đầu vào để nâng biên nhóm `Bakery` tiệm cận ngưỡng `60%`.
   - **Chuyển từ bán lẻ sang bán kèm Combo với nhóm đồ uống biên cao:** Thiết kế các gói Combo kết hợp đồ uống biên `75%–78%` với bánh ngọt (ví dụ: `Ca Phe Sua Da + Banh Croissant Bo` giá `59,000 VNĐ` đạt biên gộp combo **`63.56%`**; `Tra Dao Cam Sa + Banh Trung Muoi Chay` giá `75,000 VNĐ` đạt biên gộp **`61.33%`**). Cách làm này vừa bảo vệ biên lợi nhuận tổng thể trên `61%`, vừa cộng thêm **`+7,000 VNĐ` lợi nhuận gộp tuyệt đối** trên mỗi đơn hàng so với bán 1 ly đồ uống lẻ.

3. **Ban quản lý Vận hành & POS — Kích hoạt đòn bẩy lợi nhuận từ `Topping` (`77.12%`) và chuẩn hóa quy tắc khuyến mãi:**
   - **Đẩy mạnh tỷ lệ gắn kèm `Topping` (Add-on Upsell):** Tích hợp kịch bản gợi ý thêm `Topping` (`10,000 VNĐ/phần`, lợi nhuận gộp `7,500–8,000 VNĐ/phần`) trên màn hình đặt món tại quầy và app giao hàng (GrabFood/ShopeeFood) cho các nhóm `Specialty`, `Tra Sua` và `Tra Trai Cay`. Chỉ cần nâng tỷ lệ thêm topping lên 25% số đơn đồ uống sẽ bổ sung trực tiếp nguồn lợi nhuận biên siêu cao (`> 77%`) mà hầu như không làm tăng thời gian pha chế.
   - **Siết quy tắc áp dụng mã giảm giá & nâng cấp POS:** Khóa điều kiện không cho áp voucher giảm cố định `5,000–10,000 VNĐ` lên các đơn chỉ mua lẻ `Topping` (loại bỏ triệt để hiện tượng giảm giá `50%` gây xói mòn biên lợi nhuận).
