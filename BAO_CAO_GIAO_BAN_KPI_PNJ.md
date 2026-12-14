# BÁO CÁO GIAO BAN TUẦN — PHÂN TÍCH CHỈ SỐ KPI ĐIỀU HÀNH BÁN LẺ (PNJ)

- **Đơn vị:** Khối Báo cáo Quản trị & Phân tích Kinh doanh (BI) — Công ty Cổ phần Vàng bạc Đá quý Phú Nhuận (PNJ)
- **Người nhận:** Giám đốc Bán lẻ (Retail Director) & Ban Quản lý Vùng/Kênh
- **Kỳ dữ liệu:** Tháng 10/2024 (`month_period = 2024-10`)
- **Nguồn dữ liệu:** `pnj_executive_kpi_snapshot.csv` (60 bản ghi, đối chiếu chuẩn với `DATA_DICTIONARY.md`)
- **Phương pháp thực thi:** Tính toán định lượng 100% qua Python (công thức tỷ số trọng số $\sum\text{tử số} / \sum\text{mẫu số}$, đối soát tổng khớp 100% Control Totals)
- **Sản phẩm đính kèm:**
  - Bảng tổng hợp KPI đa chiều: `datasets/pnj_executive_kpi_summary.csv`
  - Bảng điều khiển trực quan KPI: `datasets/pnj_kpi_dashboard_chart.png`

---

## TÓM TẮT ĐIỀU HÀNH (EXECUTIVE SUMMARY)

| Chỉ số KPI Trọng tâm | Kết quả Tháng 10/2024 | Mốc Kế hoạch / Chuẩn | Chênh lệch / Đánh giá |
| :--- | :---: | :---: | :--- |
| **Tổng Doanh thu thực tế** | **2.446,70 tỷ VNĐ** | 2.451,88 tỷ VNĐ | **-5,18 tỷ VNĐ** (Hụt nhẹ ngân sách) |
| **Tỷ lệ Hoàn thành Ngân sách (`Budget_Achievement_%`)** | **99,79%** | 100,00% | **-0,21 điểm %** (Chỉ 2/5 vùng & 1/3 kênh đạt ≥ 100%) |
| **Tổng Lợi nhuận gộp thực tế** | **461,88 tỷ VNĐ** *(461,8788)* | — | 97,42% đến từ 3 dòng Trang sức |
| **Biên Lợi nhuận gộp (`Gross_Margin_%`)** | **18,88%** | 18,86% *(trọng số KH)* | **+0,02 điểm %** (Khả quan nhẹ nhờ `Da Quy & Kim Cuong`) |
| **Tổng lượng Khách hàng VIP** | **88.376 khách hàng** | — | Miền Bắc đông nhất (22,04%) nhưng DT/VIP thấp nhất |
| **Doanh thu bình quân / Khách VIP (`Rev_per_VIP`)** | **27,69 triệu VNĐ/VIP** | — | `GP_per_VIP`: **5,23 triệu VNĐ/VIP** |

> **Thông điệp cốt lõi cho cuộc họp giao ban:** Toàn hệ thống PNJ đạt **99,79% ngân sách** (-5,18 tỷ VNĐ), chủ yếu do điểm nghẽn toàn diện ở dòng **`Da Quy & Kim Cuong`** (hụt **-20,95 tỷ VNĐ**, chỉ đạt **96,68%** trên cả 5 vùng và cả 3 kênh) kéo kênh **`TT_ThuongMai`** (**98,80%**, -9,26 tỷ) và tổ hợp **`Mien Nam × Retail_Stores`** (**96,75%**, -7,15 tỷ) tụt dưới kế hoạch. Về chất lượng lợi nhuận, tuy kênh **`Wholesale`** vượt ngân sách (**100,82%**), nhưng tỷ trọng **`Vang Tai Chinh`** quá cao (**28,13%**, biên gộp chỉ **1,96%**) cùng tình trạng rò rỉ biên gộp thực tế xuống **0,56%–0,75%** tại 4 tổ hợp trọng điểm đã làm thất thoát **2,83 tỷ VNĐ** lợi nhuận gộp.

---

## PHẦN 1: KHẢO SÁT CẤU TRÚC & TIỀN KIỂM ĐỊNH DỮ LIỆU ĐẦU VÀO (NHIỆM VỤ 1)

### 1.1. Kiểm tra Cấu trúc, Kiểu dữ liệu, Khuyết thiếu & Giá trị Bất thường (`<= 0`)

Tệp `pnj_executive_kpi_snapshot.csv` *(nằm tại thư mục gốc workspace theo bộ dữ liệu thực hành tương ứng đặc tả `DATA_DICTIONARY.md`)* có đúng **60 dòng × 11 cột**, tạo thành ma trận phân tầng hoàn chỉnh **5 Vùng miền × 3 Kênh bán × 4 Dòng sản phẩm × 1 Kỳ (`2024-10`)**, với **0 dòng trùng lặp** và **0 giá trị khuyết thiếu (`0,00% NaN/Null`)**.

| STT | Tên trường (Column) | Kiểu dữ liệu (`dtype`) | Khuyết thiếu (`Null %`) | Giá trị duy nhất | Min | Max | Số bản ghi `<= 0` | Đối chiếu `DATA_DICTIONARY.md` & Ghi chú kiểm định |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | `region_code` | `str` | 0 (0,00%) | 5 | — | — | — | Khớp đặc tả (`Mien Bac`, `Mien Trung`, `Mien Nam`, `Mien Tay`, `Tay Nguyen`; mỗi vùng 12 dòng). |
| 2 | `sales_channel` | `str` | 0 (0,00%) | 3 | — | — | — | Khớp đặc tả (`Retail_Stores`, `TT_ThuongMai`, `Wholesale`; mỗi kênh 20 dòng). |
| 3 | `product_line` | `str` | 0 (0,00%) | 4 | — | — | — | Khớp đặc tả (`Vang Tai Chinh`, `Trang Suc Vang`, `Da Quy & Kim Cuong`, `PNJSilver`; mỗi dòng 15 bản ghi). |
| 4 | `month_period` | `str` | 0 (0,00%) | 1 | — | — | — | Trường kỳ báo cáo bổ sung (`2024-10` cho toàn bộ 60 dòng). |
| 5 | `revenue_budget_bil` | `float64` | 0 (0,00%) | 60 | 17,53 | 64,86 | **0** | Khớp đặc tả. Hợp lệ (100% dương). |
| 6 | `revenue_actual_bil` | `float64` | 0 (0,00%) | 60 | 18,10 | 65,15 | **0** | Khớp đặc tả. Hợp lệ (100% dương). |
| 7 | `revenue_variance_bil` | `float64` | 0 (0,00%) | 57 | -3,62 | +3,92 | **30** *(30 âm, 0 bằng 0)* | Trường chênh lệch tính sẵn (`actual - budget`). 30 giá trị `< 0` là **hụt kế hoạch hợp lệ**, không phải lỗi dữ liệu. |
| 8 | `gross_profit_bil` | `float64` | 0 (0,00%) | 60 | 0,2515 | 18,9048 | **0** | Khớp đặc tả. Hợp lệ (100% dương). |
| 9 | `gross_margin_budget_pct` | `float64` | 0 (0,00%) | 3 | 2,00 | 30,00 | **0** | Trường biên KH bổ sung (`2,0%` VTC; `22,0%` Đá Quý & PNJSilver; `30,0%` Trang Sức Vàng). |
| 10 | `gross_margin_actual_pct` | `float64` | 0 (0,00%) | 58 | 0,56 | 31,08 | **0** | Trường biên thực tế bổ sung. Hợp lệ (100% dương; thấp nhất `0,56%` ở `Mien Tay × Retail_Stores × VTC`). |
| 11 | `vip_customer_count` | `int64` | 0 (0,00%) | 59 | 666 | 2.639 | **0** | Khớp đặc tả. Hợp lệ (100% nguyên dương). |

**Kiểm tra tính nhất quán số học nội tại trên toàn bộ 60 bản ghi:**
- Độ lệch lớn nhất giữa `(revenue_actual_bil - revenue_budget_bil)` và `revenue_variance_bil`: **`0,000000`** (khớp tuyệt đối).
- Độ lệch lớn nhất giữa `(gross_profit_bil / revenue_actual_bil × 100)` và `gross_margin_actual_pct`: **`0,000229`** điểm % (thuần túy sai số làm tròn 4 chữ số thập phân của `gross_profit_bil`).

### 1.2. Xác nhận Đối soát Dữ liệu Chuẩn (Control Totals — 60 Bản ghi)

| Chỉ số Đối soát Chuẩn (Control Total) | Mốc chuẩn yêu cầu (`DATA_DICTIONARY.md`) | Kết quả tính trong Python Sandbox | Trạng thái khớp |
| :--- | :---: | :---: | :---: |
| **Tổng số dòng đầu vào** | **60 bản ghi** | **60 bản ghi** | **KHỚP 100%** |
| **Tổng Doanh thu kế hoạch (`SUM(revenue_budget_bil)`)** | **2.451,88 tỷ VNĐ** | **2.451,8800 tỷ VNĐ** (`2.451,88`) | **KHỚP 100%** |
| **Tổng Doanh thu thực tế (`SUM(revenue_actual_bil)`)** | **2.446,70 tỷ VNĐ** | **2.446,7000 tỷ VNĐ** (`2.446,70`) | **KHỚP 100%** |
| **Tổng Lợi nhuận gộp thực tế (`SUM(gross_profit_bil)`)** | **461,88 tỷ VNĐ** | **461,8788 tỷ VNĐ** (`461,88`) | **KHỚP 100%** |
| **Tổng lượng Khách hàng VIP (`SUM(vip_customer_count)`)** | **88.376 khách hàng** | **88.376 khách hàng** | **KHỚP 100%** |

---

## PHẦN 2: KẾT QUẢ PHÂN TÍCH KPI ĐA CHIỀU & ĐỐI SOÁT TỔNG (NHIỆM VỤ 2)

> **Lưu ý phương pháp luận BI (Tránh bẫy Trung bình cộng giản đơn):** Toàn bộ các tỷ số `Budget_Achievement_%`, `Gross_Margin_%` và `Rev_per_VIP` đều được tính bằng tỷ số tổng hợp theo trọng số quy mô ($\sum\text{tử số} / \sum\text{mẫu số}$). Kiểm chứng trong Python cho thấy nếu lấy trung bình cộng giản đơn trên 60 dòng sẽ gây sai lệch quyết định điều hành: `Budget_Achievement_%` bị đẩy ảo lên **100,01%** (che giấu thực tế hụt kế hoạch **99,79%**), `Gross_Margin_%` bị phóng đại lên **19,01%** (so với **18,88%**), và `Rev_per_VIP` bị nâng lên **27,91 triệu** (so với **27,69 triệu**).

### 2.1. Tổng hợp KPI theo Vùng miền (`region_code`)

| Vùng miền (`region_code`) | DT Kế hoạch (tỷ) | DT Thực tế (tỷ) | Chênh lệch DT (tỷ) | `Budget_Achievement_%` | LN Gộp (tỷ) | `Gross_Margin_%` | Khách VIP | `Rev_per_VIP` (tr/VIP) | `GP_per_VIP` (tr/VIP) | Tỷ trọng VTC (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Mien Bac** | 503,15 | 503,58 | **+0,43** | **100,09%** | 89,1165 *(89,12)* | 17,70% | **19.481** | **25,85** | **4,57** | 27,35% |
| **Mien Trung** | 458,82 | 453,90 | **-4,92** | **98,93%** | 93,5848 *(93,58)* | **20,62%** | 16.745 | 27,11 | 5,59 | **16,74%** |
| **Mien Nam** | 506,07 | 504,17 | -1,90 | 99,62% | **102,2215** *(102,22)* | 20,28% | 17.667 | 28,54 | **5,79** | 22,33% |
| **Mien Tay** | 537,32 | **535,24** | -2,08 | 99,61% | 97,6920 *(97,69)* | 18,25% | 18.046 | **29,66** | 5,41 | 28,07% |
| **Tay Nguyen** | 446,52 | 449,81 | **+3,29** | **100,74%** | 79,2640 *(79,26)* | **17,62%** | 16.437 | 27,37 | 4,82 | **28,98%** |
| **TỔNG TOÀN PNJ** | **2.451,88** | **2.446,70** | **-5,18** | **99,79%** | **461,8788 *(461,88)*** | **18,88%** | **88.376** | **27,69** | **5,23** | **24,81%** |

### 2.2. Tổng hợp KPI theo Kênh bán hàng (`sales_channel`)

| Kênh bán (`sales_channel`) | DT Kế hoạch (tỷ) | DT Thực tế (tỷ) | Chênh lệch DT (tỷ) | `Budget_Achievement_%` | LN Gộp (tỷ) | `Gross_Margin_%` | Khách VIP | `Rev_per_VIP` (tr/VIP) | `GP_per_VIP` (tr/VIP) | Tỷ trọng DT / LNG (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Retail_Stores** | 895,82 | **893,49** | -2,33 | 99,74% | **172,4807** *(172,48)* | 19,30% | **31.890** | **28,02** | **5,41** | 36,52% / 37,34% |
| **TT_ThuongMai** | 773,12 | 763,86 | **-9,26** | **98,80%** | 147,8089 *(147,81)* | **19,35%** | 27.394 | 27,88 | 5,40 | 31,22% / 32,00% |
| **Wholesale** | 782,94 | 789,35 | **+6,41** | **100,82%** | 141,5892 *(141,59)* | **17,94%** | 29.092 | **27,13** | **4,87** | 32,26% / 30,66% |
| **TỔNG TOÀN PNJ** | **2.451,88** | **2.446,70** | **-5,18** | **99,79%** | **461,8788 *(461,88)*** | **18,88%** | **88.376** | **27,69** | **5,23** | **100% / 100%** |

### 2.3. Bảng Tổng hợp Chéo theo Vùng miền × Kênh bán hàng (`region_code × sales_channel`)

| Vùng miền | Kênh bán | DT Kế hoạch (tỷ) | DT Thực tế (tỷ) | Chênh lệch (tỷ) | `Budget_Achievement_%` | LN Gộp (tỷ) | `Gross_Margin_%` | Khách VIP | `Rev_per_VIP` (tr/VIP) | Tỷ trọng VTC (%) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Mien Bac | Retail_Stores | 144,46 | 147,41 | +2,95 | **102,04%** | 27,3148 | 18,53% | 5.549 | 26,57 | 26,22% |
| Mien Bac | TT_ThuongMai | 184,43 | 186,06 | +1,63 | **100,88%** | 34,3782 | 18,48% | 7.337 | **25,36** | 23,69% |
| Mien Bac | Wholesale | 174,26 | 170,11 | **-4,15** | 97,62% | 27,4235 | **16,12%** | 6.595 | 25,79 | 32,34% |
| Mien Trung | Retail_Stores | 171,63 | 171,41 | -0,22 | 99,87% | 34,6013 | 20,19% | 6.117 | 28,02 | 20,03% |
| Mien Trung | TT_ThuongMai | 170,96 | 166,81 | **-4,15** | 97,57% | 35,9325 | **21,54%** | 6.353 | 26,26 | 13,90% |
| Mien Trung | Wholesale | 116,23 | 115,68 | -0,55 | 99,53% | 23,0510 | 19,93% | 4.275 | 27,06 | 15,98% |
| Mien Nam | Retail_Stores | 220,07 | 212,92 | **-7,15** | **96,75%** | 43,6364 | 20,49% | 7.493 | 28,42 | 22,20% |
| Mien Nam | TT_ThuongMai | 133,83 | 133,89 | +0,06 | 100,04% | 29,9153 | **22,34%** | 4.570 | 29,30 | 13,98% |
| Mien Nam | Wholesale | 152,17 | 157,36 | **+5,19** | **103,41%** | 28,6698 | 18,22% | 5.604 | 28,08 | 29,59% |
| Mien Tay | Retail_Stores | 183,97 | 183,09 | -0,88 | 99,52% | 28,9351 | **15,80%** | 6.219 | 29,44 | 35,58% |
| Mien Tay | TT_ThuongMai | 129,76 | 127,32 | -2,44 | 98,12% | 22,2630 | 17,49% | 4.139 | **30,76** | 32,58% |
| Mien Tay | Wholesale | 223,59 | 224,83 | +1,24 | 100,55% | **46,4939** | 20,68% | 7.688 | 29,24 | 19,40% |
| Tay Nguyen | Retail_Stores | 175,69 | 178,66 | +2,97 | **101,69%** | 37,9931 | 21,27% | 6.512 | 27,44 | 17,96% |
| Tay Nguyen | TT_ThuongMai | 154,14 | 149,78 | **-4,36** | 97,17% | 25,3199 | 16,90% | 4.995 | **29,99** | 26,65% |
| Tay Nguyen | Wholesale | 116,69 | 121,37 | **+4,68** | **104,01%** | 15,9510 | **13,14%** | 4.930 | **24,62** | **48,09%** |
| **TỔNG 15 TỔ HỢP** | **ALL** | **2.451,88** | **2.446,70** | **-5,18** | **99,79%** | **461,8788** | **18,88%** | **88.376** | **27,69** | **24,81%** |

### 2.4. Phân tích Bổ trợ theo Dòng sản phẩm (`product_line`) — Giải mã Nguyên nhân Biến động

| Dòng sản phẩm (`product_line`) | DT Kế hoạch (tỷ) | DT Thực tế (tỷ) | Chênh lệch (tỷ) | `Budget_Achievement_%` | LN Gộp (tỷ) | `Gross_Margin_%` | Biên KH (%) | Chênh biên (pp) | Khách VIP | `Rev_per_VIP` (tr) | `GP_per_VIP` (tr) | Tỷ trọng DT (%) | Tỷ trọng LNG (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Trang Suc Vang** | 534,74 | 542,67 | **+7,93** | **101,48%** | **161,2403** | **29,71%** | 30,00% | -0,29 | 18.644 | **29,11** | **8,65** | 22,18% | **34,91%** |
| **Da Quy & Kim Cuong** | 630,77 | 609,82 | **-20,95** | **96,68%** | 137,5130 | **22,55%** | 22,00% | **+0,55** | 22.835 | **26,71** | 6,02 | 24,92% | 29,77% |
| **PNJSilver** | 687,76 | **687,29** | -0,47 | 99,93% | 151,2269 | 22,00% | 22,00% | 0,00 | **24.644** | 27,89 | 6,14 | **28,09%** | 32,74% |
| **Vang Tai Chinh** | 598,61 | 606,92 | **+8,31** | **101,39%** | **11,8986** | **1,96%** | 2,00% | -0,04 | 22.253 | 27,27 | **0,53** | 24,81% | **2,58%** |
| **TỔNG 4 DÒNG SP** | **2.451,88** | **2.446,70** | **-5,18** | **99,79%** | **461,8788** | **18,88%** | **18,86%** | **+0,02** | **88.376** | **27,69** | **5,23** | **100,00%** | **100,00%** |

### 2.5. Xác nhận Đối soát Tổng (Control Total Check) trên Các Bảng Tổng hợp

| Bảng tổng hợp | Tổng số dòng gốc | `SUM(revenue_budget_bil)` | `SUM(revenue_actual_bil)` | `SUM(gross_profit_bil)` | `SUM(vip_customer_count)` | Khớp bảng gốc (60 dòng) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Bảng chi tiết gốc (60 bản ghi) | 60 | 2.451,88 | 2.446,70 | 461,8788 *(461,88)* | 88.376 | Chuẩn gốc |
| Tổng hợp theo `region_code` (5 vùng) | 60 | 2.451,88 | 2.446,70 | 461,8788 *(461,88)* | 88.376 | **KHỚP 100%** |
| Tổng hợp theo `sales_channel` (3 kênh) | 60 | 2.451,88 | 2.446,70 | 461,8788 *(461,88)* | 88.376 | **KHỚP 100%** |
| Tổng hợp chéo `region_code × sales_channel` (15 tổ hợp) | 60 | 2.451,88 | 2.446,70 | 461,8788 *(461,88)* | 88.376 | **KHỚP 100%** |
| Tổng hợp theo `product_line` (4 dòng SP) | 60 | 2.451,88 | 2.446,70 | 461,8788 *(461,88)* | 88.376 | **KHỚP 100%** |

### 2.6. Trực quan hóa KPI Điều hành

![Bảng điều khiển KPI Điều hành Bán lẻ PNJ](datasets/pnj_kpi_dashboard_chart.png)

---

## PHẦN 3: NHẬN ĐỊNH KINH DOANH ĐỊNH LƯỢNG & KHUYẾN NGHỊ VẬN HÀNH (NHIỆM VỤ 3)

### 3.1. Các Phát hiện Định lượng Trọng yếu (Key Business Insights)

#### Phát hiện 1: Hoàn thành ngân sách phân hóa mạnh theo Vùng/Kênh — Điểm nghẽn hệ thống nằm ở `Da Quy & Kim Cuong` (-20,95 tỷ) và kênh `TT_ThuongMai` (-9,26 tỷ)
- **Mức độ phân hóa theo Vùng & Kênh:** Toàn công ty hụt nhẹ **-5,18 tỷ VNĐ** (**99,79%** kế hoạch), nhưng sự chênh lệch nội bộ rất rõ rệt:
  - Chỉ **2/5 vùng** vượt kế hoạch là **Tây Nguyên** (**100,74%**, +3,29 tỷ) và **Miền Bắc** (**100,09%**, +0,43 tỷ); trong khi **Miền Trung** hụt sâu nhất (**98,93%**, -4,92 tỷ), tiếp đến là **Miền Tây** (**99,61%**, -2,08 tỷ) và **Miền Nam** (**99,62%**, -1,90 tỷ).
  - Xét theo kênh, duy nhất **`Wholesale`** vượt ngân sách (**100,82%**, +6,41 tỷ), gánh một phần mức hụt từ hai kênh bán lẻ trực tiếp là **`TT_ThuongMai`** (**98,80%**, hụt nặng **-9,26 tỷ**) và **`Retail_Stores`** (**99,74%**, -2,33 tỷ).
  - Ở cấp tổ hợp, riêng **`Mien Nam × Retail_Stores`** hụt tới **-7,15 tỷ VNĐ** (**96,75%** — vượt quá mức hụt ròng toàn hệ thống), theo sau là **`Tay Nguyen × TT_ThuongMai`** (**97,17%**, -4,36 tỷ), **`Mien Trung × TT_ThuongMai`** (**97,57%**, -4,15 tỷ) và **`Mien Bac × Wholesale`** (**97,62%**, -4,15 tỷ).
- **Nguyên nhân gốc rễ từ cơ cấu sản phẩm:** Dòng **`Da Quy & Kim Cuong`** sụt giảm mang tính hệ thống khi **hụt kế hoạch trên toàn bộ 5/5 vùng và 3/3 kênh**, tổng cộng **-20,95 tỷ VNĐ** (chỉ đạt **96,68%**): `Retail_Stores` (-7,71 tỷ; 96,72%), `TT_ThuongMai` (-7,22 tỷ; 96,60%) và `Wholesale` (-6,02 tỷ; 96,72%); nặng nhất tại `Mien Trung` (-5,91 tỷ; 95,70%) và `Mien Nam` (-4,83 tỷ; 95,66%). Điểm tích cực là biên gộp thực tế của dòng này đạt **22,55%** (+0,55 điểm % so với kế hoạch 22,00%), chứng tỏ sức ép nằm ở **sản lượng/tỷ lệ chốt đơn** chứ không phải do phá giá bán. Toàn công ty chỉ bám sát mốc 100% nhờ **`Vang Tai Chinh`** (+8,31 tỷ; 101,39%) và **`Trang Suc Vang`** (+7,93 tỷ; 101,48%) bù đắp.

#### Phát hiện 2: Nghịch lý Biên lợi nhuận gộp (`Gross_Margin_%`) — `Vang Tai Chinh` chiếm gần 1/4 doanh thu nhưng chỉ tạo 2,58% lợi nhuận gộp và xuất hiện rò rỉ biên gộp nghiêm trọng tại 4 điểm nóng
- **Khoảng cách biên lợi nhuận cực lớn giữa các dòng sản phẩm:**
  - **`Vang Tai Chinh`** chiếm **24,81%** tổng doanh thu (**606,92 tỷ VNĐ**) nhưng biên lợi nhuận gộp thực tế chỉ đạt **1,96%**, đóng góp vỏn vẹn **11,90 tỷ VNĐ** (**2,58%** tổng lợi nhuận gộp).
  - Ngược lại, **3 dòng Trang sức** (`Trang Suc Vang`, `PNJSilver`, `Da Quy & Kim Cuong`) chiếm **75,19%** doanh thu (**1.839,78 tỷ**) nhưng tạo ra tới **97,42%** tổng lợi nhuận gộp (**449,98 tỷ**, biên gộp bình quân **24,46%**). Dẫn đầu là **`Trang Suc Vang`** với biên gộp **29,71%** — **gấp 15,16 lần** `Vang Tai Chinh` — tạo ra **34,91%** tổng lợi nhuận gộp (**161,24 tỷ**) dù chỉ chiếm **22,18%** doanh thu.
- **Tác động pha loãng biên gộp lên Kênh/Vùng & Cảnh báo rò rỉ biên thực tế:**
  - Vì tỷ trọng `Vang Tai Chinh` cao nhất tại **`Wholesale` (28,13%)** so với `Retail_Stores` (24,34%) và `TT_ThuongMai` (21,91%), kênh `Wholesale` có **`Gross_Margin_%` thấp nhất (17,94%)** — kém `TT_ThuongMai` (19,35%) **-1,41 điểm %** dù dẫn đầu hoàn thành doanh số.
  - Ở cấp vùng, **Tây Nguyên (17,62%)** và **Miền Bắc (17,70%)** bị kéo tụt biên gần **3,0 điểm %** so với **Miền Trung (20,62%)** và **Miền Nam (20,28%)** do tỷ trọng VTC cao (28,98% và 27,35% so với 16,74% tại Miền Trung).
  - Đặc biệt nghiêm trọng là **hiệu ứng kép (tỷ trọng VTC cao + biên VTC thực tế sụt dưới chuẩn 2,00%)** tại 4 điểm nóng: **`Mien Tay × Retail_Stores`** (VTC 35,58%; biên VTC chỉ **0,56%** → biên tổ hợp **15,80%**), **`Tay Nguyen × Wholesale`** (VTC **48,09%**; biên VTC chỉ **0,70%** → biên tổ hợp chạm đáy **13,14%**), **`Mien Nam × Retail_Stores`** (biên VTC **0,75%**), và **`Tay Nguyen × TT_ThuongMai`** (biên VTC **0,63%**). Riêng 4 tổ hợp này làm thất thoát **2,83 tỷ VNĐ** lợi nhuận gộp so với chuẩn biên kế hoạch 2,00% của dòng Vàng Tài Chính (trên tổng thất thoát 2,96 tỷ của toàn bộ 8 ô VTC có biên < 2,0%).

#### Phát hiện 3: Chênh lệch hiệu suất chi tiêu Khách hàng VIP (`Rev_per_VIP` & `GP_per_VIP`) — Nghịch lý "Đông VIP nhưng chi tiêu thấp" tại Miền Bắc và kênh `Wholesale`
- **Hiệu suất theo Kênh bán:** Hai kênh bán lẻ trực tiếp khai thác giá trị VIP hiệu quả hơn hẳn bán sỉ: **`Retail_Stores`** dẫn đầu với **`28,02 triệu VNĐ/VIP`** (**5,41 triệu LNG/VIP** trên 31.890 VIP), sát nút là **`TT_ThuongMai`** với **`27,88 triệu VNĐ/VIP`** (**5,40 triệu LNG/VIP** trên 27.394 VIP). Ngược lại, **`Wholesale`** chỉ đạt **`27,13 triệu VNĐ/VIP`** và đặc biệt **`GP_per_VIP` tụt xuống 4,87 triệu/VIP** (-10,0% so với `Retail_Stores`) dù phục vụ tới 29.092 khách VIP.
- **Hiệu suất theo Vùng miền:** **Miền Bắc** có tệp khách VIP **lớn nhất toàn quốc (19.481 khách = 22,04%)**, nhưng **`Rev_per_VIP` thấp nhất hệ thống: 25,85 triệu VNĐ/VIP** (và `GP_per_VIP` thấp nhất: **4,57 triệu/VIP**), kém vùng dẫn đầu **Miền Tây (29,66 triệu VNĐ/VIP)** tới **-3,81 triệu VNĐ/VIP (-12,85%)** và thấp hơn bình quân toàn PNJ (**27,69 triệu**) là **-1,84 triệu/VIP**. Vùng trũng rõ nhất là **`Mien Bac × TT_ThuongMai` (25,36 triệu/VIP trên 7.337 VIP)** và **`Tay Nguyen × Wholesale` (24,62 triệu/VIP; `GP_per_VIP` chỉ 3,24 triệu)**; trong khi điểm sáng vượt trội là **`Mien Tay × TT_ThuongMai` (30,76 triệu/VIP)** và **`Tay Nguyen × TT_ThuongMai` (29,99 triệu/VIP)**.
- **Giá trị sinh lời trên mỗi VIP theo dòng sản phẩm:** **`Trang Suc Vang`** dẫn đầu tuyệt đối cả `Rev_per_VIP` (**29,11 triệu**) lẫn `GP_per_VIP` (**8,65 triệu**) — **gấp 16,17 lần** `GP_per_VIP` của `Vang Tai Chinh` (**0,53 triệu**). Điều này cho thấy chuyển đổi chéo tệp VIP hiện hữu từ Vàng Tài Chính sang Trang Sức Vàng và Đá Quý & Kim Cương là đòn bẩy tăng trưởng đồng thời cả doanh thu lẫn biên lợi nhuận.

---

### 3.2. Đề xuất Khuyến nghị Hành động Cụ thể cho Ban Quản lý Bán lẻ PNJ

#### Khuyến nghị 1: Chiến dịch "Giải cứu Ngân sách" cho dòng `Da Quy & Kim Cuong` tại `Mien Nam × Retail_Stores` và `TT_ThuongMai` (Miền Trung & Tây Nguyên)
- **Phạm vi trọng tâm:**
  - **Vùng & Kênh:** `Mien Nam × Retail_Stores` (hụt -7,15 tỷ; tệp 7.493 VIP), `Mien Trung × TT_ThuongMai` (hụt -4,15 tỷ; 6.353 VIP), và `Tay Nguyen × TT_ThuongMai` (hụt -4,36 tỷ; 4.995 VIP).
  - **Dòng sản phẩm:** **`Da Quy & Kim Cuong`** (đang hụt -20,95 tỷ trên toàn quốc; riêng 3 vùng này đã hụt -14,18 tỷ) kết hợp bổ trợ **`PNJSilver`** tại `Mien Nam × Retail_Stores` (-3,35 tỷ).
- **Hành động triển khai ngay trong tuần tới:**
  1. Tổ chức chuỗi **Private VIP Viewing / Thu đổi nâng cấp Kim cương GIA & Đá quý** nhắm trực tiếp nhóm khách VIP hạng cao tại các cửa hàng trọng điểm Miền Nam và gian hàng TTTM Miền Trung – Tây Nguyên, đi kèm gói trả góp 0% và quà tặng chéo `PNJSilver` để đẩy tỷ lệ chuyển đổi mà **không giảm giá niêm yết** (bảo toàn biên gộp tốt hiện tại **22,55%**).
  2. Rà soát ngay cơ cấu tồn kho trưng bày (showcase assortment) đối với SKU kim cương rời/đá quý giá trị hóa đơn cao (tham chiếu giá trị hóa đơn chuẩn 45 triệu VNĐ trong `pnj_product_margins.csv`) và áp dụng **KPI thưởng nóng tuần riêng** cho nhóm hàng `Da Quy & Kim Cuong` đối với quản lý cửa hàng/TTTM.
- **Tác động định lượng dự kiến (kiểm chứng Python):** Chỉ cần thu hồi **30%–50%** mức hụt của `Da Quy & Kim Cuong` (**+6,28 đến +10,47 tỷ VNĐ** doanh thu), tỷ lệ hoàn thành ngân sách toàn PNJ sẽ đảo chiều từ **99,79%** lên **100,05%–100,22%**, đồng thời mang về thêm **+1,42 đến +2,36 tỷ VNĐ** lợi nhuận gộp.

#### Khuyến nghị 2: Thiết lập Sàn biên lợi nhuận `Vang Tai Chinh` & Chuyển đổi KPI kép cho Kênh `Wholesale` (Tây Nguyên, Miền Tây, Miền Bắc)
- **Phạm vi trọng tâm:**
  - **Vùng & Kênh:** `Tay Nguyen × Wholesale` (VTC 48,09%, GM 13,14%), `Mien Tay × Retail_Stores` (VTC 35,58%, GM 15,80%), `Mien Nam × Retail_Stores` (biên VTC 0,75%), `Tay Nguyen × TT_ThuongMai` (biên VTC 0,63%) và `Mien Bac × Wholesale` (VTC 32,34%, GM 16,12%).
  - **Dòng sản phẩm:** Kiểm soát **`Vang Tai Chinh`** và đẩy tỷ trọng **`Trang Suc Vang`** (biên thực tế **29,96%** ngay trên kênh `Wholesale`, hiện đạt **104,53%** KH).
- **Hành động triển khai ngay trong tuần tới:**
  1. **Kiểm toán biên khẩn cấp (Margin Audit):** Khối Tài chính – Kinh doanh rà soát chênh lệch giá mua/bán, phí gia công và chính sách chiết khấu đối với `Vang Tai Chinh` tại 4 điểm nóng biên < 0,80% (`Mien Tay × Retail_Stores`, `Tay Nguyen × Wholesale`, `Mien Nam × Retail_Stores`, `Tay Nguyen × TT_ThuongMai`), ban hành ngưỡng cảnh báo tự động khi biên gộp tuần tụt dưới sàn **1,80%–2,00%**.
  2. **Tái thiết kế cơ chế thưởng kênh `Wholesale` theo KPI kép (Doanh thu + Lợi nhuận gộp):** Chấm dứt cơ chế thưởng thuần doanh số (đang khuyến khích đẩy VTC biên mỏng để chạy đạt kế hoạch); áp dụng chính sách chiết khấu bậc thang gắn điều kiện **tỷ lệ đơn hàng kèm (bundle ratio)** tối thiểu cho `Trang Suc Vang` khi đại lý nhập lô `Vang Tai Chinh`.
- **Tác động định lượng dự kiến (kiểm chứng Python):**
  - Chặn rò rỉ biên `Vang Tai Chinh` tại 4 tổ hợp trọng điểm về lại chuẩn kế hoạch 2,00% mang lại ngay **+2,83 tỷ VNĐ** lợi nhuận gộp ròng (không cần tăng thêm doanh thu).
  - Dịch chuyển chỉ **5% cơ cấu doanh thu kênh `Wholesale`** (**39,47 tỷ VNĐ**) từ `Vang Tai Chinh` (2,07% GM) sang `Trang Suc Vang` (29,96% GM) sẽ tạo thêm **+11,01 tỷ VNĐ** lợi nhuận gộp, kéo biên gộp `Wholesale` từ **17,94%** lên **19,33%** và nâng biên gộp toàn PNJ từ **18,88%** lên **19,33%**.

#### Khuyến nghị 3: Chương trình Nâng giá trị giỏ hàng VIP (`Rev_per_VIP`) chuyên biệt cho Thị trường Miền Bắc (`TT_ThuongMai` & `Retail_Stores`)
- **Phạm vi trọng tâm:**
  - **Vùng & Kênh:** Toàn vùng **Miền Bắc** (19.481 VIP — đông nhất cả nước nhưng `Rev_per_VIP` thấp nhất **25,85 triệu**), ưu tiên số 1 tại **`Mien Bac × TT_ThuongMai`** (7.337 VIP; **25,36 triệu/VIP**) và **`Mien Bac × Retail_Stores`** (5.549 VIP; **26,57 triệu/VIP**).
  - **Dòng sản phẩm:** Cross-sell từ tệp khách mua `PNJSilver` và `Vang Tai Chinh` sang **`Trang Suc Vang`** (GM 28,77% tại Miền Bắc) và **`Da Quy & Kim Cuong`** (GM 21,30%, đang hụt -4,72 tỷ tại Miền Bắc).
- **Hành động triển khai ngay trong tuần tới:**
  1. Nhân bản mô hình tư vấn VIP hiệu suất cao từ **`Mien Tay × TT_ThuongMai` (30,76 triệu/VIP)** và **`Mien Nam × TT_ThuongMai` (29,30 triệu/VIP)** ra hệ thống gian hàng TTTM Miền Bắc: thiết lập gói mua bộ sưu tập (Set Selling: nhẫn + dây chuyền + bông tai) và lịch hẹn tư vấn 1-1 cho top 20% khách VIP Miền Bắc có tần suất mua `Vang Tai Chinh` cao nhưng chưa phát sinh đơn trang sức.
  2. Chuyển hóa ưu đãi điểm thưởng VIP từ giảm giá trực tiếp sang **voucher đặc quyền nâng hạng chỉ áp dụng cho `Trang Suc Vang` & `Da Quy & Kim Cuong`** với ngưỡng hóa đơn tối thiểu từ 30 triệu VNĐ.
- **Tác động định lượng dự kiến (kiểm chứng Python):** Nâng `Rev_per_VIP` tại Miền Bắc thêm chỉ **+1,00 triệu VNĐ/VIP** (từ 25,85 lên 26,85 triệu — vẫn thấp hơn mức trung bình toàn quốc 27,69 triệu) sẽ tạo thêm **+19,48 tỷ VNĐ** doanh thu và **+4,55 tỷ VNĐ** lợi nhuận gộp (tính theo biên gộp nhóm trang sức Miền Bắc 23,36%). Nếu tiệm cận mức trung bình toàn hệ thống (**27,69 triệu/VIP**), dư địa doanh thu tăng thêm lên tới **+35,75 tỷ VNĐ** (**+8,35 tỷ VNĐ** lợi nhuận gộp).

---

### 3.3. Bảng Tóm tắt Lộ trình Hành động Ưu tiên (Tuần Giao ban)

| Ưu tiên | Hạng mục Hành động | Vùng / Kênh Trọng tâm | Dòng SP Trọng tâm | Đầu mối phối hợp | Tác động định lượng mục tiêu |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **P1** | Chiến dịch Private VIP & rà soát tồn kho trưng bày | `Mien Nam × Retail_Stores`, `Mien Trung` & `Tay Nguyen × TT_ThuongMai` | `Da Quy & Kim Cuong` | Giám đốc Vùng + Merchandising | Thu hồi **+6,28 – +10,47 tỷ DT**; kéo toàn PNJ đạt **100,05% – 100,22% KH** |
| **P1** | Kiểm toán sàn biên VTC (< 0,8%) & áp dụng KPI kép Wholesale | `Tay Nguyen × Wholesale/TTTM`, `Mien Tay × Retail_Stores`, `Mien Bac × Wholesale` | `Vang Tai Chinh` → `Trang Suc Vang` | Tài chính + Giám đốc Kênh Sỉ | Chặn thất thoát **+2,83 tỷ LNG**; dịch chuyển 5% mix tăng **+11,01 tỷ LNG** |
| **P2** | Chương trình Cross-sell VIP & nhân bản mô hình TTTM Miền Tây | Toàn **Miền Bắc** (trọng tâm `TT_ThuongMai` & `Retail_Stores`) | `Trang Suc Vang`, `Da Quy & Kim Cuong` | CRM/VIP + Giám đốc Vùng Bắc | Nâng +1,0 tr/VIP mang về **+19,48 tỷ DT** & **+4,55 tỷ LNG** |
