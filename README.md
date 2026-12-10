# Low-Light Image Enhancement Using HVI-CIDNet and Selective Color Blending in CIELAB Color Space

A lightweight post-processing method using selective color blending in CIELAB color space to mitigate color shift in low-light image enhancement outputs from **HVI-CIDNet** without retraining the network.

---

## 👥 Group Members (Group 4 - Package Code P10)

1. **Erza Hanif Pramudita Hanggara** (NIM: 245150200111038)
2. **Muhammad Naufal Aswita Amanullah** (NIM: 245150207111060)
3. **Muhammad Rafly Abdu Razzaq** (NIM: 245150207111070)

---

## 📌 Background & Problem Statement

- **Low-Light Image Enhancement (LLIE):** Aims to brighten low-light images, enhance contrast, and restore critical visual details lost in dark environments or due to hardware limitations.
- **HVI-CIDNet Limitation:** Although HVI-CIDNet effectively brightens low-light images on benchmark datasets like **LOLv1**, its output frequently suffers from color shift (e.g., red fabric appearing orange after brightening).
- **Proposed Solution:** A lightweight post-processing selective color blending approach in CIELAB color space without retraining. It modifies only the chromaticity channels ($a^*, b^*$) on pixels meeting initial brightness and color shift thresholds, while strictly retaining the lightness channel ($L^*$) from the HVI-CIDNet output across all pixels.

---

## 🛠️ Methodology

### 1. Baseline Architecture & Color Space Conversion
- **Baseline Model:** Pre-trained HVI-CIDNet model (`Fediory/HVI-CIDNet-LOLv1-wperc` with ~1.976M parameters).
- **Color Space:** Conversion from sRGB to CIELAB float64 representation (D65 illuminant, 2° observer).

### 2. Selective Color Blending Algorithm
1. Calculate pixel-wise chromaticity distance between the low-light input image ($I_{in}$) and CIDNet output ($I_c$):
   $$\Delta ab(x) = \sqrt{(a_c(x) - a_{in}(x))^2 + (b_c(x) - b_{in}(x))^2}$$
2. Form binary mask $M(x)$:
   $$M(x) = 1 \quad \text{if } L_{in}(x) > L_{th} \text{ and } \Delta ab(x) > \tau, \quad \text{otherwise } 0$$
   *(where $L_{th} = 10$ and $\tau = 20$)*
3. Blend chromaticity linearly with weight $\alpha = 0.25$:
   $$a_f(x) = a_c(x) + \alpha \cdot M(x) \cdot (a_{in}(x) - a_c(x))$$
   $$b_f(x) = b_c(x) + \alpha \cdot M(x) \cdot (b_{in}(x) - b_c(x))$$
4. Convert back $(L_c, a_f, b_f)$ to sRGB, clip values to $[0, 1]$, and quantize to 8-bit.

---

## 📊 Dataset & Evaluation Results

Evaluated on the **LOLv1** dataset (485 image pairs in `our485` and 15 pairs in `eval15`).

### Validation Set Results (50 LOLv1 Validation Pairs)

| Method | $\Delta E_{00} \downarrow$ | PSNR (dB) $\uparrow$ | SSIM $\uparrow$ | Pixels Changed |
| :--- | :---: | :---: | :---: | :---: |
| Original CIDNet | **3.8378** | **28.2909** | **0.8922** | 0.000% |
| Global Blending 25% | 4.1181 | 27.6062 | 0.8888 | 100.000% |
| **Selective Blending ($\tau=20, \alpha=0.25$)** | 3.8411 | 28.2676 | 0.8919 | 0.445% |

### Final Evaluation Results (15 `eval15` Test Pairs)

| Method | $\Delta E_{00} \downarrow$ | PSNR (dB) $\uparrow$ | SSIM $\uparrow$ | Pixels Changed |
| :--- | :---: | :---: | :---: | :---: |
| Original CIDNet | **8.0050** | **23.2188** | **0.8387** | 0.000% |
| Global Blending 25% | 8.5525 | 22.5051 | 0.8308 | 100.000% |
| **Selective Blending ($\tau=20, \alpha=0.25$)** | 8.0084 | 23.2093 | 0.8383 | 0.548% |

---

## ⚙️ Installation & Prerequisites

Ensure the required dependencies are installed:

```bash
pip install torch torchvision numpy scikit-image opencv-python
