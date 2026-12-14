# BÁO CÁO QUẢN TRỊ — PHÂN TÍCH CƠ CẤU DANH MỤC SẢN PHẨM (`PRODUCT_LINE`) PNJ

- **Đơn vị thực hiện:** Chuyên viên Phân tích Kinh doanh (BI Business Analyst) — Công ty CP Vàng bạc Đá quý Phú Nhuận (PNJ)
- **Kỳ báo cáo:** Tháng 10/2024 (`month_period = 2024-10`)
- **Dữ liệu nguồn:** `pnj_executive_kpi_snapshot.csv` (60 dòng × 11 cột, đối chiếu đầy đủ với `DATA_DICTIONARY.md`)
- **Phương pháp thực thi:** Tính toán định lượng 100% qua Python Deterministic Sandbox (tỷ số trọng số $\sum\text{tử số} / \sum\text{mẫu số}$, đối soát tổng khớp 100% Control Totals)
- **Sản phẩm bàn giao đính kèm:**
  - Bảng phân tích cơ cấu sản phẩm chi tiết: `datasets/pnj_product_line_analysis.csv`
  - Biểu đồ phân tích cơ cấu doanh thu – lợi nhuận gộp – biên gộp: `datasets/pnj_product_line_mix_chart.png`

---

## TÓM TẮT ĐIỀU HÀNH (EXECUTIVE SUMMARY)

| Trụ cột Phân tích Danh mục | Kết quả Định lượng (Python Sandbox) | Hàm ý Quản trị Trọng tâm |
| :--- | :--- | :--- |
| **Tổng Doanh thu & Ngân sách** | **2.446,70 tỷ** vs KH **2.451,88 tỷ** (**-5,18 tỷ**; **99,79%**) | Duy nhất **`Da Quy & Kim Cuong`** hụt sâu (**-20,95 tỷ**; 96,68%), triệt tiêu hoàn toàn phần vượt của `Vang Tai Chinh` (+8,31 tỷ) và `Trang Suc Vang` (+7,93 tỷ). |
| **Nghịch lý Doanh thu vs Lợi nhuận** | **3 dòng Trang sức** = **75,19%** DT → tạo **97,42%** LNG (**449,98 tỷ**; GM **24,46%**) | **`Trang Suc Vang`** nhỏ nhất về doanh thu (**22,18%**, Hạng #4) nhưng là **động cơ lợi nhuận số 1** (**34,91%** LNG, Hạng #1; GM **29,71%**). |
| **Điểm pha loãng biên (`Vang Tai Chinh`)** | **24,81%** DT (Hạng #3, sát nút #2) → chỉ **2,58%** LNG (Hạng #4; GM **1,96%**) | Biên gộp chỉ bằng **1/15,16** `Trang Suc Vang`; dù vượt doanh thu +8,31 tỷ nhưng LN gộp vẫn hụt kế hoạch (**-0,0736 tỷ**), rò rỉ **2,83 tỷ LNG** tại 4 điểm nóng có biên < 0,80%. |
| **Tệp khách VIP & Hiệu suất sinh lời** | **88.376 VIP** (`25,18%` = **22.253 VIP** nằm ở `Vang Tai Chinh`) | `GP_per_VIP` của `Trang Suc Vang` (**8,65 tr/VIP**) **gấp 16,17 lần** `Vang Tai Chinh` (**0,53 tr/VIP**) — dư địa chuyển đổi chéo cực lớn. |

---

## PHẦN 1: KHẢO SÁT CẤU TRÚC & TIỀN KIỂM ĐỊNH DỮ LIỆU ĐẦU VÀO (NHIỆM VỤ 1)

### 1.1. Kiểm tra Cấu trúc, Kiểu dữ liệu, Giá trị Khuyết thiếu & Bất thường (`<= 0`)

Tệp `pnj_executive_kpi_snapshot.csv` *(lưu tại thư mục gốc workspace theo bộ dữ liệu thực hành tương ứng đặc tả `DATA_DICTIONARY.md`)* gồm đúng **60 dòng × 11 cột** (ma trận đầy đủ **5 Vùng × 3 Kênh × 4 Dòng sản phẩm × 1 Kỳ `2024-10`**), với **0% khuyết thiếu (`NaN/Null`)**, **0 bản ghi trùng lặp** và **0 trùng khóa tổ hợp**.

| STT | Tên trường | `dtype` | Khuyết thiếu (`Null %`) | Unique | Min | Max | Bản ghi `<= 0` | Đối chiếu `DATA_DICTIONARY.md` & Kiểm định |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | `region_code` | `str` | 0 (0,00%) | 5 | — | — | — | Khớp đặc tả (5 vùng: `Mien Bac`, `Mien Trung`, `Mien Nam`, `Mien Tay`, `Tay Nguyen`; 12 dòng/vùng). |
| 2 | `sales_channel` | `str` | 0 (0,00%) | 3 | — | — | — | Khớp đặc tả (3 kênh: `Retail_Stores`, `TT_ThuongMai`, `Wholesale`; 20 dòng/kênh). |
| 3 | `product_line` | `str` | 0 (0,00%) | 4 | — | — | — | Khớp đặc tả (4 dòng SP: `Vang Tai Chinh`, `Trang Suc Vang`, `Da Quy & Kim Cuong`, `PNJSilver`; 15 dòng/dòng SP). |
| 4 | `month_period` | `str` | 0 (0,00%) | 1 | — | — | — | Trường kỳ báo cáo bổ sung (`2024-10` cho toàn bộ 60 bản ghi). |
| 5 | `revenue_budget_bil` | `float64` | 0 (0,00%) | 60 | 17,53 | 64,86 | **0** | Khớp đặc tả — 100% giá trị dương hợp lệ. |
| 6 | `revenue_actual_bil` | `float64` | 0 (0,00%) | 60 | 18,10 | 65,15 | **0** | Khớp đặc tả — 100% giá trị dương hợp lệ. |
| 7 | `revenue_variance_bil` | `float64` | 0 (0,00%) | 57 | -3,62 | +3,92 | **30** *(30 `< 0`, 0 `== 0`)* | Trường chênh lệch tính sẵn (`actual - budget`). 30 giá trị âm biểu thị tổ hợp hụt kế hoạch, hợp lệ về mặt nghiệp vụ. |
| 8 | `gross_profit_bil` | `float64` | 0 (0,00%) | 60 | 0,2515 | 18,9048 | **0** | Khớp đặc tả — 100% giá trị dương hợp lệ. |
| 9 | `gross_margin_budget_pct` | `float64` | 0 (0,00%) | 3 | 2,00 | 30,00 | **0** | Trường biên KH bổ sung (`2,0%` VTC; `22,0%` Đá Quý & PNJSilver; `30,0%` Trang Sức Vàng). |
| 10 | `gross_margin_actual_pct` | `float64` | 0 (0,00%) | 58 | 0,56 | 31,08 | **0** | Trường biên thực tế bổ sung — 100% giá trị dương (thấp nhất `0,56%` ở `Mien Tay × Retail_Stores × Vang Tai Chinh`). |
| 11 | `vip_customer_count` | `int64` | 0 (0,00%) | 59 | 666 | 2.639 | **0** | Khớp đặc tả — 100% nguyên dương hợp lệ. |

**Kiểm định nhất quán số học nội tại (60 bản ghi):**
- $\max \big|(\text{revenue\_actual\_bil} - \text{revenue\_budget\_bil}) - \text{revenue\_variance\_bil}\big| = \mathbf{0{,}000000}$.
- $\max \big|(\text{gross\_profit\_bil} / \text{revenue\_actual\_bil} \times 100) - \text{gross\_margin\_actual\_pct}\big| = \mathbf{0{,}000229}$ điểm % (sai số làm tròn 4 chữ số thập phân của `gross_profit_bil`).

### 1.2. Xác nhận 4 Chỉ số Đối soát Chuẩn (Control Totals — 60 Bản ghi)

| Chỉ số Đối soát Chuẩn (Control Total) | Mốc chuẩn bắt buộc (`DATA_DICTIONARY.md`) | Kết quả thực thi Python Sandbox | Trạng thái |
| :--- | :---: | :---: | :---: |
| **Tổng số dòng đầu vào** | **60 bản ghi** | **60 bản ghi** | **KHỚP 100%** |
| **Tổng Doanh thu kế hoạch (`SUM(revenue_budget_bil)`)** | **2.451,88 tỷ VNĐ** | **2.451,8800 tỷ VNĐ** (`2.451,88`) | **KHỚP 100%** |
| **Tổng Doanh thu thực tế (`SUM(revenue_actual_bil)`)** | **2.446,70 tỷ VNĐ** | **2.446,7000 tỷ VNĐ** (`2.446,70`) | **KHỚP 100%** |
| **Tổng Lợi nhuận gộp thực tế (`SUM(gross_profit_bil)`)** | **461,88 tỷ VNĐ** | **461,8788 tỷ VNĐ** (`461,88`) | **KHỚP 100%** |
| **Tổng lượng Khách hàng VIP (`SUM(vip_customer_count)`)** | **88.376 khách hàng** | **88.376 khách hàng** | **KHỚP 100%** |

---

## PHẦN 2: PHÂN TÍCH CƠ CẤU DÒNG SẢN PHẨM (`PRODUCT_LINE`) & ĐỐI SOÁT TỔNG (NHIỆM VỤ 2)

### 2.1. Bảng Tổng hợp 9 Chỉ số Quản trị Trọng tâm theo Dòng Sản phẩm (`product_line`)

*(Sắp xếp giảm dần theo đóng góp Lợi nhuận gộp — `Gross_Profit_Share_%`; dữ liệu chi tiết xuất tại `datasets/pnj_product_line_analysis.csv`)*

| Dòng sản phẩm (`product_line`) | (1) DT Thực tế (tỷ) | (2) DT Kế hoạch (tỷ) | (3) `Revenue_Variance_Bil` (tỷ) | (4) `Budget_Achievement_%` | (5) `Revenue_Share_%` | (6) LN Gộp Thực tế (tỷ) | (7) `Gross_Profit_Share_%` | (8) `Gross_Margin_%` *(KH / Chênh)* | (9) Khách VIP & `VIP_Share_%` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Trang Suc Vang** | 542,67 | 534,74 | **+7,93** | **101,48%** | 22,18% | **161,2403** *(161,24)* | **34,91%** | **29,71%** *(30,00% / -0,29 đ%)* | 18.644 *(21,10%)* |
| **PNJSilver** | **687,29** | **687,76** | -0,47 | 99,93% | **28,09%** | 151,2269 *(151,23)* | 32,74% | 22,00% *(22,00% / 0,00 đ%)* | **24.644** *(27,89%)* |
| **Da Quy & Kim Cuong** | 609,82 | 630,77 | **-20,95** | **96,68%** | 24,92% | 137,5130 *(137,51)* | 29,77% | 22,55% *(22,00% / +0,55 đ%)* | 22.835 *(25,84%)* |
| **Vang Tai Chinh** | 606,92 | 598,61 | **+8,31** | **101,39%** | 24,81% | **11,8986** *(11,90)* | **2,58%** | **1,96%** *(2,00% / -0,04 đ%)* | 22.253 *(25,18%)* |
| **TỔNG TOÀN PNJ (60 dòng)** | **2.446,70** | **2.451,88** | **-5,18** | **99,79%** | **100,00%** | **461,8788 *(461,88)*** | **100,00%** | **18,88%** *(18,86% / +0,02 đ%)* | **88.376 *(100,00%)*** |

*(Ghi chú kỹ thuật: Tỷ trọng `Gross_Profit_Share_%` tính trên mẫu số chính xác `461,8788 tỷ` đảm bảo tổng đạt tuyệt đối `100,00%`; độ lệch tối đa so với chia cho mốc làm tròn `461,88` chỉ là `0,000091` điểm % — hoàn toàn không làm thay đổi bất kỳ giá trị nào ở 2 chữ số thập phân).*

### 2.2. Đối chiếu Thứ hạng Doanh thu vs Thứ hạng Lợi nhuận gộp & Hiệu suất Sinh lời

| Dòng sản phẩm (`product_line`) | Hạng Doanh thu | Hạng LN Gộp | Dịch chuyển Hạng | Chênh lệch `LNG% - DT%` (đ%) | Chỉ số Hiệu quả LN (`LNG% / DT%`) | Hệ số Biên so với VTC | `Rev_per_VIP` (tr) | `GP_per_VIP` (tr) | Số ô âm KH (/15 ô) | Chênh lệch LN Gộp vs KH (tỷ) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Trang Suc Vang** | **#4** *(nhỏ nhất)* | **#1** *(lớn nhất)* | **↑ +3 bậc** | **+12,73 đ%** | **1,57x** | **15,16x** | **29,11** | **8,65** *(16,17x VTC)* | 5 / 15 | **+0,8183** |
| **PNJSilver** | **#1** *(lớn nhất)* | #2 | ↓ -1 bậc | +4,65 đ% | 1,17x | 11,22x | 27,89 | 6,14 *(11,48x VTC)* | 9 / 15 | -0,0803 |
| **Da Quy & Kim Cuong** | #2 | #3 | ↓ -1 bậc | +4,85 đ% | 1,19x | 11,50x | **26,71** | 6,02 *(11,26x VTC)* | **12 / 15** | **-1,2564** |
| **Vang Tai Chinh** | **#3** *(sát nút #2)* | **#4** *(thấp nhất)* | ↓ -1 bậc | **-22,23 đ%** | **0,10x** | **1,00x** | 27,27 | **0,53** *(1,00x VTC)* | 4 / 15 | **-0,0736** |
| *Tổng nhóm 3 dòng Trang sức* | *—* | *—* | *—* | *+22,23 đ%* | *1,30x* | *12,48x* | *27,82* | *6,81 (12,73x VTC)* | *26 / 45* | *-0,5184* |

### 2.3. Phân tích Chi tiết Nguyên nhân Hụt Ngân sách (`Revenue_Variance_Bil = -5,18 tỷ`)

Phân rã cầu chênh lệch ngân sách cho thấy **toàn bộ khoản vượt ngân sách `+16,24 tỷ VNĐ`** của hai dòng `Vang Tai Chinh` (**+8,31 tỷ**) và `Trang Suc Vang` (**+7,93 tỷ**) đã bị **xóa sạch bởi mức hụt `-21,42 tỷ VNĐ`** từ hai dòng còn lại (`Da Quy & Kim Cuong` **-20,95 tỷ** và `PNJSilver` **-0,47 tỷ**), kéo chênh lệch ròng toàn công ty xuống **-5,18 tỷ VNĐ**.

Đáng chú ý, mức hụt **-20,95 tỷ VNĐ** của **`Da Quy & Kim Cuong`** xảy ra đồng đều trên **cả 5/5 vùng miền** và **cả 3/3 kênh bán** (12/15 tổ hợp vùng × kênh bị âm kế hoạch):

| Phân rã `Da Quy & Kim Cuong` theo Vùng | DT KH (tỷ) | DT TT (tỷ) | Chênh lệch (tỷ) | Đạt KH (%) | Biên gộp (%) | Phân rã theo Kênh | DT KH (tỷ) | DT TT (tỷ) | Chênh lệch (tỷ) | Đạt KH (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :---: | :---: | :---: | :---: |
| **Mien Trung** | 137,49 | 131,58 | **-5,91** | **95,70%** | 22,97% | **Retail_Stores** | 234,86 | 227,15 | **-7,71** | 96,72% |
| **Mien Nam** | 111,18 | 106,35 | **-4,83** | **95,66%** | 23,11% | **TT_ThuongMai** | 212,22 | 205,00 | **-7,22** | **96,60%** |
| **Mien Bac** | 128,20 | 123,48 | **-4,72** | 96,32% | 21,30% | **Wholesale** | 183,69 | 177,67 | **-6,02** | 96,72% |
| **Tay Nguyen** | 102,83 | 99,39 | -3,44 | 96,65% | 22,81% | — | — | — | — | — |
| **Mien Tay** | 151,07 | 149,02 | -2,05 | 98,64% | 22,64% | **TỔNG DÒNG** | **630,77** | **609,82** | **-20,95** | **96,68%** |

### 2.4. Kiểm chứng Đối soát Tổng (Control Total Check)

| Hạng mục đối soát | Bảng chi tiết (60 dòng) | Bảng tổng hợp `product_line` (4 dòng) | Sai lệch | Trạng thái |
| :--- | :---: | :---: | :---: | :---: |
| Số bản ghi cấu thành | 60 | 60 *(15 × 4 dòng)* | 0 | **KHỚP 100%** |
| `SUM(revenue_budget_bil)` | 2.451,88 tỷ | 2.451,88 tỷ | 0,0000 | **KHỚP 100%** |
| `SUM(revenue_actual_bil)` | 2.446,70 tỷ | 2.446,70 tỷ | 0,0000 | **KHỚP 100%** |
| `SUM(gross_profit_bil)` | 461,8788 tỷ *(461,88)* | 461,8788 tỷ *(461,88)* | 0,0000 | **KHỚP 100%** |
| `SUM(vip_customer_count)` | 88.376 khách | 88.376 khách | 0 | **KHỚP 100%** |
| Tổng `Revenue_Share_%` / `Gross_Profit_Share_%` / `VIP_Share_%` | 100,00% | 100,00% / 100,00% / 100,00% | 0,00% | **KHỚP 100%** |

### 2.5. Trực quan hóa Cơ cấu Danh mục Sản phẩm (`product_line`)

![Phân tích Cơ cấu Danh mục Sản phẩm PNJ](datasets/pnj_product_line_mix_chart.png)

---

## PHẦN 3: NHẬN ĐỊNH KINH DOANH ĐỊNH LƯỢNG & KHUYẾN NGHỊ VẬN HÀNH (NHIỆM VỤ 3)

### 3.1. 03 Phát hiện Định lượng Trọng yếu (Business Insights)

#### Phát hiện 1: Nghịch lý Đảo ngược Thứ hạng giữa Doanh thu và Lợi nhuận gộp — `Trang Suc Vang` nhỏ nhất về Doanh thu nhưng dẫn đầu Lợi nhuận gộp, trong khi `Vang Tai Chinh` là "cỗ máy doanh thu không tạo lợi nhuận"
- **Đảo hạng ngoạn mục ở `Trang Suc Vang`:** Tuy chỉ đứng **Hạng #4 (nhỏ nhất)** về quy mô doanh thu (**542,67 tỷ**, chiếm **22,18%**), **`Trang Suc Vang`** nhảy vọt **+3 bậc** lên **Hạng #1** về đóng góp lợi nhuận gộp (**161,24 tỷ**, chiếm **34,91%** tổng LNG) nhờ hàm lượng chế tác cao mang lại biên lợi nhuận gộp **29,71%** — tạo ra độ lệch dương **`+12,73 điểm %`** giữa tỷ trọng LNG và tỷ trọng DT (chỉ số hiệu quả lợi nhuận **`1,57x`**).
- **Khoảng trống giá trị khổng lồ tại `Vang Tai Chinh`:** Ở thái cực ngược lại, **`Vang Tai Chinh`** đứng **Hạng #3** về doanh thu (**606,92 tỷ**, chiếm **24,81%** — chỉ kém Hạng #2 `Da Quy & Kim Cuong` đúng 2,90 tỷ VNĐ) và chiếm tới **25,18%** tổng tệp khách hàng VIP (**22.253 VIP**), nhưng chỉ đứng **Hạng #4 (bét bảng)** về lợi nhuận gộp với vỏn vẹn **11,90 tỷ VNĐ** (**2,58%** tổng LNG — lệch âm tới **`-22,23 điểm %`**; chỉ số hiệu quả chỉ **`0,10x`**).
- **Giải mã định lượng bản chất "tăng trưởng doanh thu rỗng":** Biên lợi nhuận gộp thực tế của `Vang Tai Chinh` chỉ đạt **`1,96%`** (thậm chí mỏng hơn mốc 2,00% kế hoạch và thấp hơn hẳn kỳ vọng ~3%), tức là chỉ bằng **1/15,16** biên của `Trang Suc Vang` (**29,71%**), **1/11,50** `Da Quy & Kim Cuong` (**22,55%**) và **1/11,22** `PNJSilver` (**22,00%**). Hệ quả là dù `Vang Tai Chinh` vượt kế hoạch doanh thu mạnh nhất toàn công ty (**+8,31 tỷ**, đạt **101,39%**), **lợi nhuận gộp của chính dòng này vẫn hụt kế hoạch (-0,0736 tỷ)** do có tới 4 tổ hợp rò rỉ biên xuống dưới 0,80% (`Mien Tay × Retail_Stores` **0,56%**, `Tay Nguyen × TT_ThuongMai` **0,63%**, `Tay Nguyen × Wholesale` **0,70%**, `Mien Nam × Retail_Stores` **0,75%**), làm thất thoát **2,83 tỷ VNĐ** lợi nhuận gộp so với chuẩn 2,00%.
- **Tổng hợp đối lập:** Ba dòng Trang sức chế tác (`Trang Suc Vang`, `PNJSilver`, `Da Quy & Kim Cuong`) chiếm **75,19%** doanh thu (**1.839,78 tỷ**) nhưng gánh tới **97,42%** tổng lợi nhuận gộp toàn PNJ (**449,98 tỷ**, biên bình quân **24,46%** — gấp **12,48 lần** `Vang Tai Chinh`).

#### Phát hiện 2: Điểm nghẽn duy nhất kéo tụt ngân sách toàn PNJ (-5,18 tỷ) là sự sụt giảm mang tính hệ thống của `Da Quy & Kim Cuong` (-20,95 tỷ)
- Toàn hệ thống PNJ hụt ngân sách **-5,18 tỷ VNĐ** (**99,79%** KH), nhưng nếu bóc tách từng dòng sản phẩm sẽ thấy bức tranh không hề xấu đồng đều:
  - `Vang Tai Chinh` (**+8,31 tỷ**; 101,39%) và `Trang Suc Vang` (**+7,93 tỷ**; 101,48%) cùng vượt mạnh kế hoạch (**+16,24 tỷ**); `PNJSilver` giữ quy mô doanh thu lớn nhất toàn công ty (**687,29 tỷ**, 28,09% DT, 24.644 VIP) và bám sát kế hoạch (**99,93%**, chỉ hụt -0,47 tỷ).
  - Duy nhất **`Da Quy & Kim Cuong`** sụt giảm nghiêm trọng **-20,95 tỷ VNĐ** (chỉ đạt **96,68%** KH), âm trên **5/5 vùng miền**, **3/3 kênh bán** và **12/15 tổ hợp vùng × kênh**. Mức hụt này không chỉ kéo tổng doanh thu toàn PNJ rơi xuống dưới 100%, mà còn làm hụt **-1,2564 tỷ VNĐ** lợi nhuận gộp so với kế hoạch (lớn gấp hơn 2 lần mức hụt LNG ròng toàn công ty là -0,5920 tỷ).
- **Tín hiệu quan trọng cho giải pháp:** Biên lợi nhuận gộp thực tế của `Da Quy & Kim Cuong` vẫn đạt **22,55%**, **vượt kế hoạch +0,55 điểm %** (cao nhất về mức vượt biên trong 4 dòng), nhưng `Rev_per_VIP` lại thấp nhất trong 4 dòng (**26,71 triệu VNĐ/VIP**). Điều này chứng minh `Da Quy & Kim Cuong` **không gặp áp lực phá giá**, mà đang tắc nghẽn ở **khâu tỷ lệ chuyển đổi (conversion) và giá trị hóa đơn trên mỗi khách VIP**.

#### Phát hiện 3: Khoảng trống khai thác giá trị VIP (`GP_per_VIP`) gấp 16,17 lần giữa `Trang Suc Vang` và `Vang Tai Chinh`
- Hiện có tới **22.253 khách hàng VIP** (**25,18%** tổng cơ sở VIP của PNJ) tập trung giao dịch ở dòng `Vang Tai Chinh`, nhưng bình quân mỗi khách VIP ở dòng này chỉ tạo ra **0,53 triệu VNĐ lợi nhuận gộp (`GP_per_VIP`)**.
- Trong khi đó, mỗi khách VIP ở **`Trang Suc Vang`** tạo ra **8,65 triệu VNĐ lợi nhuận gộp** (**gấp 16,17 lần**), ở **`PNJSilver`** là **6,14 triệu** (**11,48 lần**) và ở **`Da Quy & Kim Cuong`** là **6,02 triệu** (**11,26 lần**). Như vậy, PNJ đang nắm sẵn một "mỏ vàng" khách hàng có năng lực tài chính cao ngay tại quầy Vàng Tài Chính nhưng chưa chuyển hóa sang các dòng trang sức có hàm lượng chế tác cao.

---

### 3.2. 03 Khuyến nghị Hành động Cụ thể, Khả thi cho Ban Quản lý PNJ

#### Khuyến nghị 1: Chiến lược Tái cơ cấu Danh mục (Product Mix Optimization) — Giảm trần tỷ trọng `Vang Tai Chinh` xuống 21%–22% & Khóa sàn biên gộp ≥ 2,00%
- **Hành động cụ thể:**
  1. **Thiết lập trần tỷ trọng doanh thu (Mix Cap) cho `Vang Tai Chinh`:** Đưa tỷ trọng doanh thu `Vang Tai Chinh` từ **24,81%** hiện tại xuống khung mục tiêu **21,0%–22,5%** trong quý tới bằng cách chuyển cơ chế tính thưởng vùng/kênh (đặc biệt kênh `Wholesale` và vùng Tây Nguyên – Miền Tây) từ **KPI thuần doanh số** sang **KPI trọng số Lợi nhuận gộp (GP-weighted KPI)**, trong đó 1 đồng doanh thu `Trang Suc Vang` có hệ số thưởng cao hơn rõ rệt so với `Vang Tai Chinh`.
  2. **Ban hành sàn kiểm soát biên gộp `Vang Tai Chinh` (Margin Floor ≥ 1,80%–2,00%):** Thực hiện kiểm toán biên khẩn cấp tại 4 điểm nóng đang có biên gộp < 0,80% (`Mien Tay × Retail_Stores` 0,56%, `Tay Nguyen × TT_ThuongMai` 0,63%, `Tay Nguyen × Wholesale` 0,70%, `Mien Nam × Retail_Stores` 0,75%) để kiểm soát chênh lệch giá mua–bán, phí gia công và chiết khấu đại lý.
- **Tác động định lượng kiểm chứng (Python Sandbox):**
  - Chặn rò rỉ biên tại 4 điểm nóng VTC về lại chuẩn 2,00% mang lại ngay **+2,83 tỷ VNĐ** lợi nhuận gộp ròng mà không cần tăng thêm doanh thu.
  - Dịch chuyển **10%–15% doanh số `Vang Tai Chinh`** (**60,69–91,04 tỷ VNĐ**, đưa tỷ trọng VTC về **22,33%–21,08%**) sang nhóm 3 dòng Trang sức (biên TB 24,46%) hoặc `Trang Suc Vang` (29,71%) sẽ tạo thêm **+13,65 đến +25,26 tỷ VNĐ** lợi nhuận gộp (**+2,96% đến +5,47%** tổng LNG toàn công ty), nâng biên lợi nhuận gộp toàn PNJ từ **18,88%** lên **19,44%–19,91%**.

#### Khuyến nghị 2: Chính sách Chuyển đổi Khách hàng VIP mua `Vang Tai Chinh` (`22.253` VIP) sang Trang Sức Biên cao (`Trang Suc Vang` & `Da Quy & Kim Cuong`)
- **Hành động cụ thể:**
  1. **Chương trình "Chuyển đổi Tài sản Vàng sang Trang sức Đẳng cấp" (Gold-to-Jewelry Upgrade):** Khi khách hàng VIP giao dịch `Vang Tai Chinh` (vàng miếng/nhẫn trơn 24K) đạt ngưỡng tích lũy, hệ thống CRM tự động kích hoạt **ưu đãi miễn/giảm phí công chế tác hoặc voucher nâng hạng** chỉ áp dụng khi mua `Trang Suc Vang` (18K/14K) hoặc `Da Quy & Kim Cuong` trong vòng 30 ngày.
  2. **Kịch bản bán kèm ngay tại quầy (Counter Cross-sell Playbook):** Bố trí tủ trưng bày bộ sưu tập `Trang Suc Vang` và `Da Quy & Kim Cuong` liền kề khu vực giao dịch `Vang Tai Chinh` tại các cửa hàng có tỷ trọng VTC > 30% (`Mien Tay × Retail_Stores`, `Mien Tay × TT_ThuongMai`, `Tay Nguyen × TT_ThuongMai`), kèm KPI tỷ lệ chuyển đổi chéo (Cross-sell Attachment Rate ≥ 10%–15%) cho đội ngũ tư vấn viên.
- **Tác động định lượng kiểm chứng (Python Sandbox):**
  - Chuyển đổi thành công **10%–15%** tệp khách VIP `Vang Tai Chinh` (**2.225–3.338 khách VIP**) mua kèm đơn hàng trang sức bảo thủ **15 triệu VNĐ/VIP** sẽ mang về thêm **+33,38 đến +50,07 tỷ VNĐ** doanh thu và **+8,16 đến +14,88 tỷ VNĐ** lợi nhuận gộp.
  - Nếu chuyển đổi toàn phần sức mua của 10%–15% tệp VIP này từ `Vang Tai Chinh` sang `Trang Suc Vang`, lợi nhuận gộp tăng ròng đạt **+18,05 đến +27,08 tỷ VNĐ**.

#### Khuyến nghị 3: Kế hoạch Phục hồi Ngân sách `Da Quy & Kim Cuong` (-20,95 tỷ) & Thiết lập Bộ KPI Quản trị theo Dòng sản phẩm
- **Hành động cụ thể:**
  1. **Gói kích cầu chuyển đổi không giảm giá cho `Da Quy & Kim Cuong`:** Tập trung vào 3 vùng hụt nặng nhất (**Miền Trung -5,91 tỷ**, **Miền Nam -4,83 tỷ**, **Miền Bắc -4,72 tỷ**) và 2 kênh bán lẻ (`Retail_Stores` -7,71 tỷ; `TT_ThuongMai` -7,22 tỷ) thông qua sự kiện *Private Diamond Showcase* mời trực tiếp 22.835 khách VIP của dòng hàng, chương trình thu đổi nâng kích thước kim cương GIA (trade-up) và trả góp 0% — giữ vững biên gộp vượt chuẩn **22,55%** nhưng đẩy mạnh `Rev_per_VIP` từ **26,71 triệu** lên mốc **≥ 28,5 triệu/VIP**.
  2. **Khung KPI theo dõi định kỳ hàng tuần cho từng `product_line`:**

| Dòng sản phẩm (`product_line`) | Vai trò Chiến lược trong Danh mục | Mục tiêu Tỷ trọng DT (`Revenue_Share_%`) | Sàn Biên LN gộp (`Gross_Margin_%`) | Mục tiêu Đạt KH & KPI Vận hành Chính |
| :--- | :--- | :---: | :---: | :--- |
| **Trang Suc Vang** | **Động cơ Lợi nhuận #1** (Profit Engine) | Tăng từ 22,18% → **≥ 24,0%** | **≥ 29,8% – 30,0%** | Đạt KH **≥ 102%**; duy trì `GP_per_VIP` **≥ 8,65 tr/VIP**; tăng bán theo bộ (*Set Selling*). |
| **Da Quy & Kim Cuong** | **Trụ cột Phục hồi Ngân sách** (High-Ticket Growth) | Tăng từ 24,92% → **≥ 25,5%** | **≥ 22,0% – 22,5%** | Thu hồi tối thiểu **25%–50%** mức hụt (**+5,24 đến +10,47 tỷ DT**; kéo toàn PNJ lên **100,00%–100,22% KH**); nâng `Rev_per_VIP` từ 26,71 → **≥ 28,5 tr**. |
| **PNJSilver** | **Đầu phễu Quy mô & Tệp VIP** (Traffic & Volume Anchor) | Duy trì ổn định **27,5% – 28,5%** | **≥ 22,0%** | Đạt KH **≥ 100%** (xử lý điểm hụt tại Miền Tây -5,44 tỷ); dùng làm sản phẩm phễu nâng hạng VIP lên Trang Sức Vàng. |
| **Vang Tai Chinh** | **Kênh dẫn Lưu lượng (Traffic Driver) — Kiểm soát chặt** | Khống chế trần **≤ 21,5% – 22,5%** | **Sàn cứng ≥ 2,00%** *(cảnh báo < 1,80%)* | Chặn rò rỉ tại 4 điểm < 0,80% (**+2,83 tỷ LNG**); tỷ lệ chuyển đổi chéo VIP sang Trang sức đạt **≥ 10% – 15%**. |
