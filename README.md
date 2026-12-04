# Phân tích Hình thái Lòng dẫn Sa bàn — Xử lý Số liệu Quét Laser
Bộ công cụ Python phục vụ xử lý, hiệu chỉnh và trực quan hóa mặt cắt ngang địa hình đáy từ dữ liệu quét khoảng cách laser 4 cảm biến trong thí nghiệm mô hình vật lý sa bàn hình thái (*Phòng Thí nghiệm Thủy lực, Trường Đại học Thủy lợi*).

## Tổng quan
Trong các thí nghiệm biến dạng địa hình lòng dẫn trên sa bàn, hệ thống gồm **4 cảm biến đo khoảng cách laser** (Banner/Sick) đặt song song cách nhau **35 cm** dọc theo chiều dòng chảy sẽ trượt ngang qua bề rộng kênh để ghi nhận biến dạng đáy (xói lở và bồi tụ).

Do mỗi cảm biến có cao độ lắp đặt và điểm quy chiếu (zero-offset) khác nhau, đồng thời mặt bàn thí nghiệm có độ nghiêng ngang nhẹ, dữ liệu khoảng cách thô $H_k(y)$ được chuẩn hóa bằng phương pháp **khử xu hướng tuyến tính hai đầu bãi (Two-End Floodplain Linear Detrending)**:
1. Tính giá trị trung vị khoảng cách tại hai vùng bãi phẳng bên bờ trái ($H_{k,\text{left}}$) và bờ phải ($H_{k,\text{right}}$).
2. Xây dựng đường cơ sở tuyến tính nối hai bờ dọc theo bề rộng mặt cắt quét:
   $$H_{k,\text{baseline}}(s) = H_{k,\text{left}} + s \cdot (H_{k,\text{right}} - H_{k,\text{left}}), \quad s \in [0, 1]$$
3. Đảo dấu để quy đổi về cao độ địa hình thực tế $Z_k$ so với mặt chuẩn bãi ngập ($Z = 0\text{ mm}$), trong đó vùng xói mang giá trị âm ($Z < 0$) và vùng bồi/cồn cát mang giá trị dương ($Z > 0$):
   $$Z_k(s) = -\big(H_k(s) - H_{k,\text{baseline}}(s)\big)$$

## Cấu trúc Thư mục
```text
stream-table-morphology/
├── README.md                  # Tài liệu hướng dẫn sử dụng
├── requirements.txt           # Danh sách thư viện Python cần thiết
├── .gitignore                 # Loại trừ tệp tạm và thư mục ảnh xuất ra
├── src/
│   ├── __init__.py
│   └── plot_canal_profiles.py # Module xử lý và vẽ mặt cắt ngang lòng dẫn
├── notebooks/
│   └── analysis.ipynb         # Jupyter Notebook phân tích và trực quan hóa dữ liệu
└── examples/
    └── run_example.py         # Ví dụ minh họa chạy bằng script Python
```
# In English
# Stream Table Canal Morphology — Laser Profile Analysis

Python tools for processing and visualizing cross-sectional riverbed profiles from 4-sensor laser distance scanning measurements in a hydraulic stream table (*Hydraulic Laboratory, Thuy Loi University*).

## Overview
During morphological stream table experiments, four laser distance sensors (Banner/Sick) spaced **35 cm** apart longitudinally traverse laterally across the channel to capture bed deformation (scour and deposition).

Because each sensor has a distinct mounting height/reference offset and the stream table has a slight lateral slope, raw distance readings $H_k(y)$ are normalized using **two-end floodplain linear detrending**:
1. Computes the median distance on the left ($H_{k,\text{left}}$) and right ($H_{k,\text{right}}$) flat floodplains.
2. Constructs a linear baseline across the scan width:
   $$H_{k,\text{baseline}}(s) = H_{k,\text{left}} + s \cdot (H_{k,\text{right}} - H_{k,\text{left}}), \quad s \in [0, 1]$$
3. Inverts the sign to obtain physical bed elevation relative to the floodplain datum ($Z = 0\text{ mm}$):
   $$Z_k(s) = -\big(H_k(s) - H_{k,\text{baseline}}(s)\big)$$

## Installation
git clone [https://github.com/](https://github.com/)<your-username>/stream-table-morphology.git
cd stream-table-morphology
pip install -r requirements.txt
