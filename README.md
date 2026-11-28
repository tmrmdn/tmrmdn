<div align="center">

# Muhammad Tamir Ramadhan

### Machine Learning & Computer Vision · Informatics Engineering

*Building ML systems end to end — dataset, modelling, evaluation, and a working demo.*

[![GitHub](https://img.shields.io/badge/GitHub-tmrmdn-181717?style=flat-square&logo=github)](https://github.com/tmrmdn)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)

</div>

---

## About

Informatics Engineering undergraduate (Semester 5) focused on **applied machine learning and image processing**. My work centres on one discipline: take a real problem, find a real dataset, build a reproducible pipeline, evaluate it honestly, and ship a demo that anyone can run.

**What I care about in every project:**
- Real datasets with a verifiable source — no made-up numbers
- Correct evaluation: proper train/test splits, the right metric for the problem, and leakage-free preprocessing
- Reproducibility: `requirements.txt`, fixed seeds, and a README that actually lets you rerun everything
- A working demo, not just a notebook

---

## Core Expertise

| Area | What I do |
|---|---|
| **Classification** | Logistic Regression vs Random Forest, stratified splits, precision / recall / F1 / ROC-AUC, confusion-matrix analysis |
| **Computer Vision** | Image segmentation with Otsu thresholding, morphology, and contour detection (OpenCV) |
| **ML Engineering** | scikit-learn `Pipeline`s (scaler fit on train only — no leakage), modular `src/` code, `random_state` everywhere |
| **Evaluation** | Model comparison tables, feature-importance analysis, error analysis (FP vs FN trade-offs) |
| **Demos** | Streamlit apps for live inference on new input |

---

## Featured Work

### 🔍 Phishing Website Detection — *Random Forest · F1 0.9738*

Classifies websites as phishing or legitimate from 30 URL, domain, and page features (UCI Phishing Websites, 11,055 sites).

- **Pipeline:** `StandardScaler` + model, stratified 80/20 split, `random_state=42`
- **Results (test set, 2,211 sites, 980 phishing):**

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.9317 | 0.9295 | 0.9153 | 0.9224 | 0.9786 |
| **Random Forest** | **0.9769** | **0.9804** | **0.9673** | **0.9738** | **0.9964** |

- **Key finding:** `SSLfinal_State` (0.32) and `URL_of_Anchor` (0.25) together drive 57% of the model's decisions.
- **Demo:** Streamlit app — enter a site's features, get phishing/legitimate + probability.
- 🔗 [tmrmdn/deteksi-website-phishing](https://github.com/tmrmdn/deteksi-website-phishing)

### 🖼️ Product Surface Defect Detection — *Image Segmentation · 10/10 detected*

Detects surface defects on manufactured products using image segmentation — grayscale → Gaussian blur → Otsu thresholding → morphology → contour detection and defect classification (scratch / crack / stain).

- **Results:** 10/10 defects detected across 3 defective samples, **0 false positives** on clean samples.
- 🔗 [tmrmdn/deteksi-cacat-permukaan-produk](https://github.com/tmrmdn/deteksi-cacat-permukaan-produk)

---

## Tech Stack

**Languages:** Python

**Machine Learning & Data:** scikit-learn · pandas · NumPy · Matplotlib · SciPy

**Computer Vision:** OpenCV

**Apps & Tooling:** Streamlit · Git · GitHub · VS Code

---

## GitHub Stats

![Tamir's GitHub stats](https://github-readme-stats.vercel.app/api?username=tmrmdn&show_icons=true&theme=default&count_private=false)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=tmrmdn&layout=compact&theme=default)
![GitHub streak](https://github-readme-streak-stats.herokuapp.com/?user=tmrmdn&theme=default)

---

## Currently

- 🔭 Building: phishing website detection (UAS Machine Learning project)
- 📚 Deepening: model evaluation, error analysis, and honest reporting of limitations
- 🎯 Next: turning coursework projects into polished, documented repositories

---

<div align="center">

📫 **Find me on GitHub:** [@tmrmdn](https://github.com/tmrmdn)

*Every metric on this profile comes from a real run on a real dataset.*

</div>
