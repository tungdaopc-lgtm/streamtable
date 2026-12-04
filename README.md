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
```bash
git clone [https://github.com/](https://github.com/)<your-username>/stream-table-morphology.git
cd stream-table-morphology
pip install -r requirements.txt
