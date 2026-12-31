# Cereal Root Histology Suite

**Interactive Measurement & Trait Analysis Software for Cereal Root Cross-Sections**

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-Academic%20Use-green.svg)](#license)
[![University of Concepción](https://img.shields.io/badge/University-Concepci%C3%B3n-orange.svg)](https://www.udec.cl/)

---

## Overview

The **Cereal Root Histology Suite** is a desktop application for quantitative analysis of transverse sections of cereal roots (wheat, maize, barley, rice, etc.). It supports both fully automated and fully manual measurement of key anatomical traits that determine axial water transport capacity.

### Key Features

- **Calibration** – Convert pixels to real units (µm, mm, …) with a simple two-point scale-bar measurement
- **Image processing** – Multiple thresholding methods (Otsu, adaptive, CLAHE, Canny, colour channels) + CLAHE enhancement
- **Automated detection**
  - Root cross-sectional area
  - Stele area
  - Late metaxylem (LMX) vessels
  - Maximum root & stele diameters
  - Radial distance (stele centre → root periphery)
- **Manual tools** – Line, circle, polygon, segmented line, eraser, rectangular & polygonal crop
- **Live calculations**
  - Average LMX diameter
  - Hydraulic diameter (Dh)
  - Theoretical hydraulic conductivity (Kh) via Hagen–Poiseuille
- **Shape management** – Select, move, edit vertices, copy/cut/paste, convert circle → polygon, undo/redo
- **Export** – One-click Excel (.xlsx) report of all measurements and derived traits

---

## Installation

### Requirements

- Python 3.8 or newer
- OpenCV, NumPy, Pillow, Pandas, openpyxl
- Tkinter (usually included; on Linux may need `python3-tk`)

```bash
# Recommended: create a virtual environment
python -m venv root_hist_env
source root_hist_env/bin/activate   # Linux / macOS
# root_hist_env\Scripts\activate    # Windows

pip install opencv-python numpy Pillow pandas openpyxl
```

### Optional branding images

Place `LOGO.jpg` (≈90×90 px) and `INTRO.jpg` (≈240×180 px) in the same folder as the script if you want the home-screen graphics.

### Run

```bash
python RootHistology.py
```

---

## Quick Start

1. Click **“1. Load Calibration Image (Required)”** → draw a line over a known distance → enter real length and unit (e.g. 100 µm).
2. Click **“2. Load Histology Image & Open Workspace”**.
3. (Optional) Press **Enhance** and choose a suitable threshold method.
4. On the **Auto** tab: Root Area → Stele Area → LMX Area (then diameters / radial distance if desired).
5. Review, edit or re-assign shapes as needed.
6. Click **Save to Excel**.

A full illustrated manual is provided:  
**[Root_Histology_Analyzer_User_Manual.pdf](Root_Histology_Analyzer_User_Manual.pdf)**

---

## Calculated Traits

| Trait | Description |
|-------|-------------|
| Root / Stele Area | Cross-sectional area in calibrated units² |
| RD / SD | Maximum diameter of root / stele |
| Radial Distance | Distance from stele centroid to outermost root point |
| LMX Count | Number of late metaxylem vessels (auto or manual) |
| Average LMXD | Mean equivalent diameter of LMX vessels |
| Hydraulic LMXD (Dh) | (Σ dᵢ⁴ / N)¹ᵀ⁴ |
| Theoretical Kh | Hagen–Poiseuille conductivity (mg m MPa⁻¹ s⁻¹) |

---

## Citation

If you use this software in a publication, please cite:

> Elazab, A. (2026). Cereal Root Histology Suite: An interactive tool for quantitative root anatomy (Version 1.0.0) [Computer software]. University of Concepción. GitHub. https://github.com/elazabemah-commits/Cereal-Root-Histology-Suite

---

## Author

**Dr. Abdelhalim Khaled Elazab**  
Plant Ecophysiology  
University of Concepción, Chile  

GitHub: [elazabemah-commits](https://github.com/elazabemah-commits)

---

## License

Provided for academic and research use. See the User Manual for the full disclaimer.  
You may freely use, modify and distribute the code for non-commercial scientific purposes provided appropriate credit is given.

---

## Repository Contents

```
.
├── RootHistology.py                              # Main application
├── Root_Histology_Analyzer_User_Manual.pdf       # Comprehensive user manual
├── README.md                                     # This file
├── requirements.txt
└── LICENSE
```
