# BÁO CÁO ĐIỀU HÀNH: PHÂN TÍCH LỢI NHUẬN GỘP THỰC TẾ SAU CHIẾT KHẤU THEO SKU & KIỂM SOÁT TRẦN GIẢM GIÁ
## Chuỗi Cà phê và Trà Phúc Long (Phúc Long Coffee & Tea)

- **Người thực hiện:** Chuyên viên Phân tích Kinh doanh (Senior Business Analyst)
- **Học phần / Bài tập:** DA301 – Session 04 (BTVN M3 – BT2)
- **Dữ liệu nguồn:** `phuclong_pos_orders.csv`, `phuclong_menu_items.csv`, `DATA_DICTIONARY.md` *(100% kiểm định, nối bảng, tính toán và đối soát chéo thực thi trong Python `pandas` 3.1.1 / `numpy` 2.4.6 — 0% sai số số học)*
- **Bảng dữ liệu xuất kèm:** `phuclong_sku_actual_profit.csv` (35 SKU + dòng Tổng cộng toàn chuỗi)

---

## 1. Executive Summary (Kết luận trọng tâm cho Ban lãnh đạo)

1. **Hiệu suất sinh lời thực tế toàn chuỗi đạt chuẩn cao nhưng tập trung mạnh vào Top 5 SKU:** Trên toàn bộ **460 đơn hàng** (`683` sản phẩm, doanh thu gộp `32,288,000 VNĐ`, chiết khấu `465,000 VNĐ`, doanh thu thuần **`31,823,000 VNĐ`**), tổng giá vốn (`Total_COGS`) là **`8,825,000 VNĐ`**, tạo ra **Lợi nhuận gộp thực tế (`Actual_Gross_Profit`) = `22,998,000 VNĐ`** (biên lãi thực **`72.27%`**, mức bào mòn do chiết khấu toàn chuỗi là **`0.40%`** so với biên danh nghĩa gia quyền `72.67%`). Riêng **Top 5 SKU** (đều thuộc nhóm `Specialty`) đóng góp **`5,347,000 VNĐ`**, tương đương **23.25% tổng lợi nhuận gộp toàn hệ thống**.
2. **Phản biện giả thuyết bằng dữ liệu — Nguyên nhân chính khiến Top 3 SKU biên lãi thấp là `Base_Cost` cấu trúc, KHÔNG phải chiết khấu trên App giao hàng:**
   - Top 3 SKU có biên lãi thực (`Actual_Margin_%`) thấp nhất toàn chuỗi đều thuộc nhóm **`Bakery`**: `SKU_PL_11` (`Banh Trung Muoi Chay`: **`51.35%`**), `SKU_PL_13` (`Banh Tiramisu`: **`51.56%`**) và `SKU_PL_12` (`Banh Croissant Bo`: **`57.14%`**).
   - Khi phân tách theo kênh, nhóm `Bakery` trên **App giao hàng** có tỷ lệ chiết khấu chỉ **`0.98%`** (biên thực `53.17%`, bào mòn `0.46%`), thậm chí **ít bị bào mòn hơn kênh Tại quầy** (`Discount_Rate_% = 2.68%`, biên thực `52.66%`, bào mòn `1.27%`). Điều này chứng minh **hơn 94% nguyên nhân biên lãi thấp của `Bakery` xuất phát từ giá vốn gốc cao (`42.9%–47.6%` giá bán)**, chứ không phải do chiết khấu trực tiếp trên POS của App *(tuy nhiên, khi cộng thêm phí hoa hồng sàn 20–25% ngoài dữ liệu POS, lợi nhuận ròng của `Bakery` trên App sẽ bị nén nghiêm trọng)*.
3. **Bất khả thi toán học khi đặt mục tiêu biên `60%–65%` bằng giảm giá cho `Bakery` — Cần chuyển sang trần giảm giá phân tầng & tối ưu giá vốn:**
   - Vì biên danh nghĩa của cả 3 mã `Bakery` (`52.38%–57.14%`) vốn đã thấp hơn `60%`, công thức toán học cho ra **`Max_Discount_Cap_%` mang giá trị âm (`-7.14%` đến `-36.05%`)** tại mục tiêu biên `60%` và `65%`. Do đó, **trần giảm giá bán lẻ đối với `Bakery` phải khóa ở mức `0%`** (hoặc tối đa **`4.76%–5.26%`** cho Tiramisu/Trứng Muối Chảy và **`14.29%`** cho Croissant nếu áp sàn bảo vệ khẩn cấp `50%`). Muốn đưa `Bakery` lên ngưỡng biên `60%` bắt buộc phải **giảm `Base_Cost` từ `6.7%–16.0%`** hoặc **bán kèm Combo với đồ uống biên `75%–78%`**.
4. **Điểm rò rỉ biên lợi nhuận cần chặn ngay:** `SKU_PL_14` (`Topping Tran Chau Trang`) có mức bào mòn biên lớn nhất toàn hệ thống (**`Margin_Erosion_% = 2.78%`**, `Discount_Rate_% = 10.00%`) do 2 đơn mua lẻ bị giảm tới `50%`.
5. **Tác động kỳ vọng từ Kế hoạch hành động (P1–P3):** Triển khai đồng bộ 3 sáng kiến ưu tiên có thể bổ sung ước tính **`+991,268 VNĐ` lợi nhuận gộp/tháng** (tương đương **+4.31%** trên tổng `Actual_Gross_Profit` hiện hành) ngay trên cùng quy mô vận hành.

---

## 2. Tiền kiểm định toàn vẹn dữ liệu & Baseline Control Totals (Nhiệm vụ 1)

### 2.1. Kiểm định cấu trúc & toàn vẹn hai tệp CSV

| Tệp dữ liệu | Quy mô (Dòng × Cột) | Kiểu dữ liệu (`dtypes`) | Null (% Null) | Dòng trùng lặp / PK trùng | Kiểm tra nghiệp vụ & bất thường |
| :--- | :---: | :--- | :---: | :---: | :--- |
| `phuclong_pos_orders.csv` | **460 × 12** | 7 `str`, 5 `int64` | **0** (`0.00%`) | **0** / **0** (`Order_Code` duy nhất) | `0` giá trị âm/bằng 0; `0` dòng `Discount_Amount > Gross_Revenue`; `0` dòng `Gross_Revenue != Net_Amount + Discount_Amount`; `0` dòng `Unit_Price != Selling_Price` |
| `phuclong_menu_items.csv` | **35 × 6** | 3 `str`, 2 `int64`, 1 `float64` | **0** (`0.00%`) | **0** / **0** (`SKU` duy nhất) | `0` dòng `Base_Cost <= 0` hoặc `Selling_Price <= Base_Cost`; `0` sai lệch công thức `Margin_Pct`; khớp `35/35` SKU khi nối bảng (`Unmatched SKU = 0`) |

### 2.2. Xác nhận Baseline Control Totals chuẩn (khớp 100%)

| Chỉ tiêu chuẩn (`DATA_DICTIONARY.md`) | Giá trị chuẩn | Kết quả tính trong Python Sandbox | Trạng thái |
| :--- | :---: | :---: | :---: |
| **Tổng số đơn hàng POS** | **460** | **460** | **Khớp 100%** |
| **`SUM(Net_Amount)`** | **31,823,000 VNĐ** | **31,823,000 VNĐ** (`Gross 32,288,000 - Disc 465,000`) | **Khớp 100%** |
| **`SUM(Quantity)`** | **683 sản phẩm** | **683 sản phẩm** | **Khớp 100%** |
| **Tỷ lệ đơn qua App giao hàng (`GrabFood + ShopeeFood`)** | **47.4%** | **47.39%** (`218 / 460`, làm tròn 1 chữ số thập phân = **47.4%**) | **Khớp 100%** |

---

## 3. Phân tích Lợi nhuận gộp thực tế sau chiết khấu theo SKU & Công thức Trần giảm giá (Nhiệm vụ 2)

*(Khóa nối `SKU` được tự động kiểm tra ở cả hai bảng; phép nối `LEFT JOIN` đạt 460/460 khớp hoàn toàn. Bảng đầy đủ 35 SKU được lưu tại `phuclong_sku_actual_profit.csv`.)*

### 3.1. Top 5 SKU mang lại Lợi nhuận gộp thực tế (`Actual_Gross_Profit`) cao nhất

| Hạng | `SKU` | `Item_Name` | `Category` | SL bán (`Qty`) | Doanh thu thuần (`Net_Amount`, VNĐ) | `Discount_Rate_%` | `Total_COGS` (VNĐ) | **Lợi nhuận gộp thực (`Actual_Gross_Profit`, VNĐ)** | `Margin_Pct` danh nghĩa | `Actual_Margin_%` thực tế | `Margin_Erosion_%` |
| :---: | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | `SKU_PL_23` | Do uong dac biet PL 23 | `Specialty` | 32 | 1,644,000 | 1.20% | 448,000 | **1,196,000** | 73.08% | **72.75%** | 0.33% |
| 2 | `SKU_PL_21` | Do uong dac biet PL 21 | `Specialty` | 32 | 1,639,000 | 1.50% | 448,000 | **1,191,000** | 73.08% | **72.67%** | 0.41% |
| 3 | `SKU_PL_25` | Do uong dac biet PL 25 | `Specialty` | 28 | 1,421,000 | 2.40% | 392,000 | **1,029,000** | 73.08% | **72.41%** | 0.67% |
| 4 | `SKU_PL_30` | Do uong dac biet PL 30 | `Specialty` | 27 | 1,384,000 | 1.42% | 378,000 | **1,006,000** | 73.08% | **72.69%** | 0.39% |
| 5 | `SKU_PL_17` | Do uong dac biet PL 17 | `Specialty` | 25 | 1,275,000 | 1.92% | 350,000 | **925,000** | 73.08% | **72.55%** | 0.53% |
| — | **Tổng Top 5** | — | — | **144** | **7,363,000** | **1.67%** | **2,016,000** | **5,347,000** (`23.25%` chuỗi) | **73.08%** | **72.62%** | **0.46%** |

### 3.2. Top 3 SKU có Biên lãi thực (`Actual_Margin_%`) thấp nhất

| Hạng | `SKU` | `Item_Name` | `Category` | `Quantity` | `Net_Amount` (VNĐ) | `Discount_Rate_%` | `Total_COGS` (VNĐ) | `Actual_Gross_Profit` (VNĐ) | `Margin_Pct` danh nghĩa | **`Actual_Margin_%` thực tế** | `Margin_Erosion_%` |
| :---: | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | `SKU_PL_11` | **Banh Trung Muoi Chay** | `Bakery` | 15 | 555,000 | 2.63% | 270,000 | 285,000 | 52.63% | **51.35%** | **1.28%** |
| 2 | `SKU_PL_13` | **Banh Tiramisu** | `Bakery` | 14 | 578,000 | 1.70% | 280,000 | 298,000 | 52.38% | **51.56%** | **0.82%** |
| 3 | `SKU_PL_12` | **Banh Croissant Bo** | `Bakery` | 15 | 420,000 | 0.00% | 180,000 | 240,000 | 57.14% | **57.14%** | **0.00%** |

*(Ghi nhận bổ trợ về mức bào mòn: Xét trên toàn bộ 35 SKU, mã bị bào mòn biên lớn nhất không nằm ở `Bakery` mà là **`SKU_PL_14` — `Topping Tran Chau Trang`**: biên danh nghĩa `75.00%` $\rightarrow$ biên thực `72.22%`, **`Margin_Erosion_% = 2.78%`** do `Discount_Rate_% = 10.00%`.)*

### 3.3. Công thức toán học & Đề xuất mức trần giảm giá tối đa (`Max_Discount_Cap_%`)

Gọi $P = \text{Selling\_Price}$, $C = \text{Base\_Cost}$, tỷ lệ giảm giá $d \in [0, 1)$, biên lợi nhuận danh nghĩa $m_{\text{nom}} = 1 - \frac{C}{P}$, và ngưỡng biên lợi nhuận thực tế tối thiểu mong muốn là $m_{\text{target}}$. Ta có biên lãi thực sau chiết khấu:

$$m_{\text{actual}}(d) = \frac{P(1 - d) - C}{P(1 - d)} = 1 - \frac{C}{P(1 - d)}$$

Để đảm bảo điều kiện an toàn $m_{\text{actual}}(d) \ge m_{\text{target}}$:

$$1 - \frac{C}{P(1 - d)} \ge m_{\text{target}} \iff d \le 1 - \frac{C}{P \cdot (1 - m_{\text{target}})} = \frac{m_{\text{nom}} - m_{\text{target}}}{1 - m_{\text{target}}}$$

$$\Longrightarrow \quad \text{Max\_Discount\_Cap\_\%} = \max\left(0,\; \left[1 - \frac{\text{Base\_Cost}}{\text{Selling\_Price} \times (1 - m_{\text{target}})}\right] \times 100\%\right)$$

#### Bảng tính `Max_Discount_Cap_%` cho Top 3 SKU biên lãi thấp (và tham chiếu nhóm Đồ uống biên thấp nhất)

| `SKU` | `Item_Name` | `Base_Cost` ($C$) | `Selling_Price` ($P$) | `Margin_Pct` ($m_{\text{nom}}$) | $d_{\max}$ giữ biên **50%** *(Sàn khẩn cấp Bakery)* | $d_{\max}$ giữ biên **60%** *(Tính toán gốc)* | $d_{\max}$ giữ biên **65%** *(Tính toán gốc)* | Trần giảm giá đề xuất & Điều kiện đạt biên 60% |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `SKU_PL_11` | Banh Trung Muoi Chay | 18,000 | 38,000 | 52.63% | **5.26%** *(tối đa 2,000đ)* | **-18.42%** *(Bất khả thi)* | **-35.34%** *(Bất khả thi)* | **Khóa 0%** bán lẻ (tối đa **5%** chỉ khi kèm combo). Đạt 60% cần giảm $C \le 15,200\text{đ}$ hoặc tăng $P \ge 45,000\text{đ}$ |
| `SKU_PL_13` | Banh Tiramisu | 20,000 | 42,000 | 52.38% | **4.76%** *(tối đa 2,000đ)* | **-19.05%** *(Bất khả thi)* | **-36.05%** *(Bất khả thi)* | **Khóa 0%** bán lẻ (tối đa **4.5%** chỉ khi kèm combo). Đạt 60% cần giảm $C \le 16,800\text{đ}$ hoặc tăng $P \ge 50,000\text{đ}$ |
| `SKU_PL_12` | Banh Croissant Bo | 12,000 | 28,000 | 57.14% | **14.29%** *(tối đa 4,000đ)* | **-7.14%** *(Bất khả thi)* | **-22.45%** *(Bất khả thi)* | **Trần 10–14%** để giữ biên $\ge 50\%$. Đạt 60% cần giảm $C \le 11,200\text{đ}$ hoặc tăng $P \ge 30,000\text{đ}$ |
| *Tham chiếu:* `SKU_PL_34` | *Do uong dac biet PL 34* *(Đồ uống biên thực thấp nhất)* | *14,000* | *52,000* | *73.08%* | *46.15%* | ***32.69%*** | ***23.08%*** | *Khuyến nghị trần vận hành **20–23%** để giữ biên thực $\ge 65\%$* |
| *Tham chiếu:* `SKU_PL_08` | *Matcha Latte Da* *(Đồ uống chủ lực biên danh nghĩa thấp nhất)* | *15,000* | *55,000* | *72.73%* | *45.45%* | ***31.82%*** | ***22.08%*** | *Khuyến nghị trần vận hành **20–22%** để giữ biên thực $\ge 65\%$* |

---

## 4. Kiểm chứng chéo, Phản biện giả thuyết & Kiểm soát rủi ro (Nhiệm vụ 3)

### 4.1. Đối soát chéo 3 chiều (3-Way Reconciliation Audit)

| Nguồn tổng hợp | Tổng `Quantity` | Tổng `Net_Amount` (VNĐ) | Tổng `Total_COGS` (VNĐ) | Tổng `Actual_Gross_Profit` (VNĐ) | `Actual_Margin_%` | Kết quả đối soát |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Bảng chi tiết POS (460 dòng)** | **683** | **31,823,000** | **8,825,000** | **22,998,000** | **72.27%** | Chuẩn gốc |
| **Bảng tổng hợp theo SKU (35 SKU)** | **683** | **31,823,000** | **8,825,000** | **22,998,000** | **72.27%** | **Khớp 100%** |
| **Bảng tổng hợp theo `Order_Channel` (4 kênh)** | **683** | **31,823,000** | **8,825,000** | **22,998,000** | **72.27%** | **Khớp 100%** |

### 4.2. Kiểm chứng giả thuyết: Chiết khấu trên App giao hàng hay Giá vốn gốc (`Base_Cost`) là nguyên nhân chính bào mòn biên lãi nhóm SKU biên thấp?

Phân tách toàn bộ giao dịch của Top 3 SKU biên lãi thấp (`Bakery`: 27 đơn / 44 sản phẩm) theo hai khối kênh:

| Khối kênh bán hàng (`Bakery` – Top 3 biên thấp) | Số đơn | SL (`Qty`) | Doanh thu gộp (VNĐ) | Chiết khấu (VNĐ) | Doanh thu thuần (VNĐ) | `Total_COGS` (VNĐ) | Lợi nhuận gộp thực (VNĐ) | `Discount_Rate_%` | Biên danh nghĩa | **`Actual_Margin_%`** | `Margin_Erosion_%` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **App giao hàng (`GrabFood + ShopeeFood`)** | 15 | 28 | 1,018,000 | 10,000 | 1,008,000 | 472,000 | 536,000 | **0.98%** | 53.63% | **53.17%** | **0.46%** |
| **Tại quầy (`Dine_In + Take_Away`)** | 12 | 16 | 560,000 | 15,000 | 545,000 | 258,000 | 287,000 | **2.68%** | 53.93% | **52.66%** | **1.27%** |

- **Chi tiết cấp SKU xác nhận thêm:**
  - `SKU_PL_11` (`Banh Trung Muoi Chay`): Trên App có `0.00%` chiết khấu (`Actual_Margin_% = 52.63%`), nhưng **Tại quầy** bị giảm `15,000 VNĐ` (`Discount_Rate_% = 5.64%`), kéo `Actual_Margin_%` tụt xuống **`49.80%`** (bào mòn **`2.83%`**).
  - `SKU_PL_13` (`Banh Tiramisu`): Trên App giảm `10,000 VNĐ` (`Discount_Rate_% = 2.16%`, `Actual_Margin_% = 51.33%`, bào mòn `1.05%`); Tại quầy `0.00%` chiết khấu (`52.38%`).
  - `SKU_PL_12` (`Banh Croissant Bo`): `0.00%` chiết khấu trên cả hai khối kênh (`57.14%`).
- **Kết luận phản biện (tách bạch Tương quan & Nhân quả):**
  1. **Bác bỏ giả thuyết "chiết khấu trên App là nguyên nhân chính khiến nhóm Top 3 SKU có biên lãi thấp" (xét trong dữ liệu POS hiện có):** Mức bào mòn do chiết khấu POS trên toàn nhóm `Bakery` chỉ là `0.46%` (trên App) và `1.27%` (Tại quầy), trong khi chênh lệch biên lãi gốc của `Bakery` so với toàn chuỗi lên tới **15.5–20.3 điểm phần trăm**. Nguyên nhân mang tính cấu trúc là **`Base_Cost` chiếm 42.9%–47.6% giá bán**.
  2. **Lưu ý phân biệt tương quan và nhân quả:** Mối quan sát về chênh lệch `Actual_Margin_%` giữa App (`53.17%`) và Tại quầy (`52.66%`) mới là **tương quan mô tả trên mẫu nhỏ (27 đơn)** — không được suy diễn rằng bán `Bakery` trên App sinh lời tốt hơn Tại quầy, bởi dữ liệu POS **chưa trừ phí hoa hồng nền tảng GrabFood/ShopeeFood**. Trên toàn bộ 35 SKU, khối App vẫn có `Discount_Rate_%` (`1.56%`) và `Margin_Erosion_%` (`0.44%`) cao hơn khối Tại quầy (`1.33%` và `0.36%`).

### 4.3. Giới hạn dữ liệu & Các điểm bắt buộc cần con người phê duyệt (Human-in-the-Loop)

#### A. Giới hạn dữ liệu (Data Limitations)
1. **Cỡ mẫu & độ phủ thời gian nhỏ:** Tổng mẫu `460` đơn hàng trong `1` tháng (riêng nhóm `Bakery` chỉ có `27` đơn, từng SKU bánh chỉ có `8–10` đơn), chưa phản ánh tính mùa vụ và biến động lễ/Tết.
2. **Thiếu chi phí ngoài POS (Off-POS Cost Blindspot):** Chưa bao gồm **phí hoa hồng sàn giao hàng (`GrabFood`/`ShopeeFood`, thường `20%–25%`)**, chi phí đồng tài trợ quảng cáo sàn, chi phí bao bì/ly/đá/hộp bánh, chi phí hao hụt bánh cuối ngày (spoilage/waste) và chi phí vận hành cửa hàng (mặt bằng, nhân sự). Nếu trừ `22%` phí sàn, biên đóng góp thực của `Bakery` trên App sẽ giảm từ `53.17%` xuống còn khoảng `31%`.
3. **Giới hạn cấu trúc giỏ hàng:** Mỗi `Order_Code` chỉ chứa 1 SKU nên chưa đo được lợi nhuận gộp tổng hợp của đơn mua kèm Đồ uống + Bánh ngọt.

#### B. Các điểm bắt buộc cần con người phê duyệt (Human-in-the-Loop Governance) trước khi áp trần giảm giá mới
1. **Giám đốc Tài chính (CFO / Finance Control):** Phê duyệt ngưỡng biên an toàn thực tế theo từng nhóm hàng (ví dụ: sàn `50%` cho `Bakery` vs `65%` cho Đồ uống) sau khi bổ sung đầy đủ **phí hoa hồng sàn GrabFood/ShopeeFood** và tỷ lệ hủy bánh cuối ngày.
2. **Giám đốc Thương mại & Marketing (CCO / Marketing Lead):** Đánh giá rủi ro **độ co giãn của cầu theo giá (Price Elasticity)** khi khóa trần giảm giá `0%` đối với `Bakery` bán lẻ hoặc tăng giá bán lẻ, đồng thời phê duyệt cơ chế truyền thông Combo để không làm sụt giảm tỷ lệ chuyển đổi (CVR) trên sàn.
3. **Phòng Thu mua & R&D (Procurement & R&D):** Xác nhận tính khả thi thực tế của mục tiêu giảm `Base_Cost` `12%–16%` cho `Banh Tiramisu` và `Banh Trung Muoi Chay` mà không ảnh hưởng chất lượng cảm quan và điểm hài lòng khách hàng (CSAT).
4. **Phòng Công nghệ / Vận hành POS & Đối tác sàn (IT / Operations):** Kiểm thử kỹ thuật việc cấu hình chặn mã giảm giá trên đơn dưới ngưỡng MOV và khóa giảm giá cho đơn chỉ gồm `Topping` / `Bakery` trước khi triển khai diện rộng, tránh lỗi thanh toán tại 15 cửa hàng.

---

## 5. Kế hoạch hành động ưu tiên cho Ban lãnh đạo Phúc Long (Nhiệm vụ 4)

| Mức ưu tiên | Sáng kiến hành động | Mục tiêu định lượng | Phương án thực thi cụ thể | Tác động kỳ vọng lên `Actual_Gross_Profit` *(mô phỏng Python từ nền 460 đơn/tháng)* |
| :---: | :--- | :--- | :--- | :--- |
| **P1** *(Khẩn cấp – Tác động biên & cấu trúc)* | **Tái cấu trúc biên lợi nhuận nhóm `Bakery` & Áp trần giảm giá phân tầng** | • Nâng `Actual_Margin_%` của `Bakery` từ **`52.99%`** lên **`~59.3%`** (tiệm cận `60%`).<br>• Khóa chiết khấu bán lẻ `Bakery` về **`0%`** (hoặc sàn `<= 5%` khi kèm combo). | 1. **Procurement/R&D:** Đàm phán lại giá vốn/bếp trung tâm giảm **`12%`** `Base_Cost` nhóm `Bakery` (tập trung `SKU_PL_11` & `SKU_PL_13`).<br>2. **POS/Commercial:** Khóa mã giảm lẻ cho `Bakery` (chặn kịch bản `SKU_PL_11` tụt dưới `50%`), chuyển ngân sách sang **Combo Đồ uống biên cao (`75%–78%`) + Bánh** (biên combo `61.3%–63.6%`). | **+112,600 VNĐ/tháng** *(gồm `+87,600 VNĐ` tiết kiệm COGS và `+25,000 VNĐ` loại bỏ chiết khấu lẻ)*; đẩy biên thực nhóm `Bakery` tăng **+6.30 điểm phần trăm** (`52.99%` $\rightarrow$ `59.29%`). |
| **P2** *(Nhanh – Chặn rò rỉ biên ngay lập tức)* | **Thiết lập hàng rào chiết khấu thông minh (Tiered MOV) trên `GrabFood` & Khóa giảm giá đơn lẻ `Topping`** | • Hạ `Discount_Rate_%` trên `GrabFood` từ **`2.32%`** xuống **`<= 1.50%`**.<br>• Giảm `Margin_Erosion_%` của `SKU_PL_14` (`Topping`) từ **`2.78%`** về **`0.00%`**. | 1. Cấu hình POS & gian hàng GrabFood: chỉ áp giảm `5,000đ` cho đơn $\ge 95,000\text{đ}$ và `10,000đ` cho đơn $\ge 150,000\text{đ}$.<br>2. Chặn tuyệt đối áp voucher tiền mặt cố định cho đơn chỉ mua `Topping` hoặc giá trị dưới `50,000đ`.<br>3. Áp trần khuyến mãi chuẩn `<= 22%` cho toàn bộ nhóm Đồ uống để bảo vệ sàn biên `>= 65%`. | **+61,765 VNĐ/tháng** trực tiếp từ siết chiết khấu `GrabFood` (cộng bảo vệ toàn bộ `25,000 VNĐ` tiền giảm giá rò rỉ ở nhóm `Topping`), không cần tăng thêm lưu lượng đơn. |
| **P3** *(Tăng trưởng – Mở rộng tổng lợi nhuận gộp)* | **Đẩy mạnh sản lượng Top 5 SKU sinh lời cao nhất (`Specialty`) & Upsell sang nhóm Đồ uống biên `77%`** | • Tăng **`+15%`** sản lượng bán của Top 5 SKU sinh lời cao nhất (`+22` ly/tháng) với mức chiết khấu không đổi.<br>• Mở rộng thêm 2 SKU thuộc `Tra Trai Cay`/`Tra Nguyen Ban` (biên `77.1%–77.6%`). | 1. Chuẩn hóa tên thương mại hấp dẫn và đặt Top 5 SKU (`SKU_PL_23`, `21`, `25`, `30`, `17` — lãi gộp TB `37,132 VNĐ/ly`) ở vị trí nổi bật đầu thực đơn POS & App.<br>2. Triển khai gợi ý mua kèm `Topping` biên `75%–80%` và chuyển đổi khách App về kênh trực tiếp (`Take_Away`/`Member App`) để giữ trọn biên sau phí sàn. | **+816,903 VNĐ/tháng** lợi nhuận gộp tăng thêm từ Top 5 SKU (`+3.55%` tổng lợi nhuận gộp toàn chuỗi), nâng tổng tác động dự kiến của P1+P2+P3 lên **~+991,268 VNĐ/tháng (+4.31% GP)** trên cùng quy mô mẫu. |
