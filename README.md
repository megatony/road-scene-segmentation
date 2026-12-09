# Urban Road Scene Segmentation & Object Detection  

[![DOI](https://img.shields.io/badge/DOI-10.3390%2Fapp162412209-blue)](https://doi.org/10.3390/app162412209)
[![Journal](https://img.shields.io/badge/Applied%20Sciences-2026%2C%2016(24)%2C%2012209-2ea44f)](https://www.mdpi.com/2076-3417/16/24/12209)
[![Open Access PDF](https://img.shields.io/badge/Open%20Access-PDF-d9534f)](https://www.mdpi.com/2076-3417/16/24/12209/pdf)

**Official Training, Evaluation & Grad-CAM Interpretability Codebase for:**  
> **Cross-City Understanding of Detection and Semantic Segmentation in Equirectangular Urban Panoramas**  
> Bahadır Akın Akgül, Abdulkadir Hazar Ünal, Ismail Burak Parlak\*, Mouloud Adel, and Salah Bourennane  
> *Applied Sciences* **2026**, *16*(24), 12209 — **DOI:** [https://doi.org/10.3390/app162412209](https://doi.org/10.3390/app162412209) | **[Article Webpage](https://www.mdpi.com/2076-3417/16/24/12209)** | **[Full-Text PDF](https://www.mdpi.com/2076-3417/16/24/12209/pdf)**  
> **Companion Dataset & Split Metadata Repository:** [megatony/GSU-Urban3D-Perception](https://github.com/megatony/GSU-Urban3D-Perception)

---

**DeepLabV3+MobileNetV3, DeepLabV3+ResNet50/ResNet101, YOLOv8/v10/v26, Data Preparation & Evaluation Scripts**

This repository contains code, data preparation scripts, training pipelines, and evaluation tools for **urban scene understanding** — focused on object detection and semantic segmentation in multi-city, multi-split experimental setups across $360^\circ$ equirectangular panoramic street-view imagery (Istanbul, Paris, Marseille, and Munich).

Models:  
- **Semantic Segmentation:** DeepLabV3 + ResNet-50, DeepLabV3 + ResNet-101, DeepLabV3 + MobileNetV3-Large (PyTorch, Albumentations)
- **Object Detection:** YOLOv8, YOLOv10, YOLOv26 (Ultralytics, multi-GPU)

Utilities:  
- Dataset filtering, city-wise splits, symlink management, dataset statistics
- Per-class/per-city evaluation & metrics extraction
- Grad-CAM spatial attention & quantitative interpretability descriptors (`gradcam_visualization_toolkit.ipynb`)
- Visualization of best/worst predictions
- Failure analysis and error visualization

**Each script includes a detailed README and usage instructions at the top.**

---

## Repository Structure

- `deeplab/` — DeepLabV3 segmentation training/evaluation scripts  
- `yolo/` — YOLOv8 & YOLOv10 detection training/evaluation scripts  
- `data_utils/` — Data splitting, symlink, city filter, and preprocessing tools  
- `evaluation/` — Metrics extraction, sample visualization, error analysis  
- `gradcam_visualization_toolkit.ipynb` — Grad-CAM spatial interpretability & quantitative descriptor analysis  
- `CITATION.cff` — Machine-readable citation metadata (DOI: `10.3390/app162412209`)  
- `README.md` — This file  
- `LICENSE` — Usage & citation requirements

---

## Academic Use & Citation

**All code and scripts are for academic and non-commercial research purposes.  
Usage is free _provided you give appropriate credit (citation required)_.**

### Citation Requirement

If you use any part of this codebase, its evaluation pipelines, or its ideas in your work, please cite our published article:

> Akgül, B.A.; Ünal, A.H.; Parlak, I.B.; Adel, M.; Bourennane, S. Cross-City Understanding of Detection and Semantic Segmentation in Equirectangular Urban Panoramas. *Appl. Sci.* **2026**, *16*, 12209. [https://doi.org/10.3390/app162412209](https://doi.org/10.3390/app162412209)

**BibTeX (Published Article):**
```bibtex
@article{akgul2026crosscity,
  author         = {Akg{\"u}l, Bahad{\i}r Ak{\i}n and {\"U}nal, Abdulkadir Hazar and Parlak, Ismail Burak and Adel, Mouloud and Bourennane, Salah},
  title          = {Cross-City Understanding of Detection and Semantic Segmentation in Equirectangular Urban Panoramas},
  journal        = {Applied Sciences},
  volume         = {16},
  number         = {24},
  article-number = {12209},
  year           = {2026},
  issn           = {2076-3417},
  doi            = {10.3390/app162412209},
  url            = {https://www.mdpi.com/2076-3417/16/24/12209}
}
```

**BibTeX (Code Repository):**
```bibtex
@misc{akgul2025roadscene,
  author       = {Akg{\"u}l, Bahad{\i}r Ak{\i}n},
  title        = {Urban Road Scene Segmentation \& Detection: Evaluation \& Preparation Scripts},
  year         = {2025},
  howpublished = {\url{https://github.com/megatony/road-scene-segmentation}},
  note         = {Companion codebase for DOI: 10.3390/app162412209}
}
```
