# Low-Light Image Enhancement Using HVI-CIDNet and Selective Color Blending in CIELAB

A lightweight post-processing study that evaluates when low-light input color can be used to correct color shifts in HVI-CIDNet results. The experiments use CIELAB chromaticity blending without retraining or modifying the HVI-CIDNet model.

Proposed paper title:

> **When Should Low-Light Enhancement Trust Input Color? A Study of Selective Chroma Correction**

---

## Group Members (Group 4 - Package P10)

1. Erza Hanif Pramudita Hanggara (NIM: 245150200111038)
2. Muhammad Naufal Aswita Amanullah (NIM: 245150207111060)
3. Muhammad Rafly Abdu Razzaq (NIM: 245150207111070)

---

## Background

Low-light image enhancement aims to restore brightness and image details. HVI-CIDNet produces strong results on LOLv1, but some outputs show chromaticity shifts in dark areas, such as warm or reddish colors shifting to a different hue after enhancement.

This notebook does not retrain HVI-CIDNet. Instead, it treats the enhanced result and the original low-light input as two possible color sources and studies a lightweight correction rule in CIELAB:

- Keep the enhanced $L^*$ lightness channel.
- Correct only the $a^*$ and $b^*$ chromaticity channels.
- Apply correction selectively based on local lightness and estimated chromatic reliability.
- Avoid global blending, which changes almost every pixel and can reduce PSNR/SSIM.

---

## Implemented Methods

### 1. HVI-CIDNet Baseline

- Model: `Fediory/HVI-CIDNet-LOLv1-wperc`
- Dataset: LOLv1
- Conversion: sRGB to CIELAB using D65 illuminant and 2-degree observer
- Output: clip to sRGB `[0,1]`, then quantize to 8-bit

### 2. Global Chromaticity Blending

The low-light input replaces 25% of the CIDNet $a^*$ and $b^*$ channels for every pixel:

$$
a_f=(1-w)a_c+w a_{in}, \qquad b_f=(1-w)b_c+w b_{in}
$$

with $w=0.25$.

### 3. Original Binary Selective Rule

A pixel is selected when:

$$
L_{in}>L_{th} \quad \text{and} \quad
\sqrt{(a_c-a_{in})^2+(b_c-b_{in})^2}>\tau
$$

Latest frozen parameters:

- $L_{th}=10$
- $\tau=20$
- $w=0.25$
- approximately 0.45% of validation pixels are changed

### 4. Noise-Aware Soft Rule

The latest notebook replaces the hard binary decision with a smoother reliability-weighted rule:

$$
w=w_{max}\cdot \text{smoothstep}(L^*)\cdot
\text{smoothstep}(\text{chromatic SNR})
$$

The frozen independent-test configuration is:

```json
{
  "rule": "baru_derau",
  "w_max": 0.25,
  "l0": 10,
  "l1": 40,
  "s0": 1.0,
  "s1": 4.0,
  "blur": 2.0,
  "use_noise": true,
  "tau_binary": 20,
  "blend_global_w": 0.25
}
```

The soft rule uses local chromatic signal-to-noise estimation, smoothstep transitions, and Gaussian blurring to reduce visible halo/boundary artifacts.

---

## Dataset

### LOLv1

- `our485`: 485 low/high image pairs
- `eval15`: 15 official test pairs
- 50 pairs are sampled deterministically from `our485` as validation data

### LOLv2 Real-captured

- `LOLv2/Real_captured/Test`
- 100 independently matched low/normal image pairs
- Used only after the LOLv1/validation parameters were frozen

---

## Results

### Validation Results (50 LOLv1 pairs)

| Method | $\Delta E_{00}\downarrow$ | PSNR (dB) $\uparrow$ | SSIM $\uparrow$ | Pixels Changed |
| :--- | :---: | :---: | :---: | :---: |
| Original CIDNet | **3.8520** | **28.2859** | **0.8915** | 0.000% |
| Global blending 25% | 4.1364 | 27.5977 | 0.8877 | 100.000% |
| Binary selective ($\tau=20$, $w=0.25$) | 3.8552 | 28.2627 | 0.8912 | 0.4469% |

The binary selective method is slightly worse on average than the original CIDNet, but substantially better than global blending and changes fewer than 0.5% of pixels.

### Noise-Aware Soft-Rule Sweep

| Rule | $\Delta E_{00}\downarrow$ | PSNR (dB) $\uparrow$ | SSIM $\uparrow$ | Active Pixels |
| :--- | :---: | :---: | :---: | :---: |
| Original CIDNet | **3.8520** | **28.2859** | **0.8915** | 0.000% |
| Binary selective $\tau=20$ | 3.8552 | 28.2627 | 0.8912 | 0.4469% |
| Soft rule, no noise, $w_{max}=0.25$ | 3.8529 | 28.2867 | 0.8915 | 3.8561% |
| Soft rule, with noise, $w_{max}=0.25$ | 3.8529 | 28.2868 | 0.8915 | 2.7886% |

No rule in the validation sweep produced a statistically significant mean improvement over CIDNet. This is important: the experiments show that these selective corrections can preserve CIDNet quality, but do not reliably improve the $\Delta E_{00}$ mean by themselves.

### LOLv1 Test Results (15 `eval15` pairs)

| Method | $\Delta E_{00}\downarrow$ | PSNR (dB) $\uparrow$ | SSIM $\uparrow$ | Pixels Changed |
| :--- | :---: | :---: | :---: | :---: |
| Original CIDNet | **8.0050** | **23.2188** | **0.8387** | 0.000% |
| Global blending 25% | 8.5543 | 22.5030 | 0.8303 | 100.000% |
| Binary selective ($\tau=20$, $w=0.25$) | 8.0084 | 23.2093 | 0.8383 | 0.5482% |

### Independent LOLv2 Real-captured Test (100 pairs)

| Method | $\Delta E_{00}\downarrow$ | Median | P75 | P90 | P95 | PSNR | SSIM | Pixels Changed |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Original CIDNet | **3.9033** | 3.5209 | 4.2937 | 5.5765 | 6.8483 | 29.7771 | 0.8974 | 0.0000% |
| Global blending 25% | 4.0930 | 3.6964 | 4.5522 | 5.7833 | 6.8047 | 29.3686 | 0.8943 | 100.0000% |
| Binary selective $\tau=20$ | 3.9041 | 3.5214 | 4.3042 | 5.5765 | 6.8480 | 29.7739 | 0.8972 | 0.2216% |
| Frozen noise-aware rule | 3.9041 | 3.5209 | 4.2963 | 5.5766 | 6.8512 | 29.7775 | 0.8974 | 1.5479% |

The frozen soft rule remained close to CIDNet in every main metric and changed only 1.55% of pixels, unlike global blending. It did not significantly improve the independent mean; the result mainly demonstrates stability and generalization.

---

## Scientific Analysis

### Oracle Feasibility

An oracle experiment tested whether a pixel-wise 25% blend could theoretically improve CIDNet. Overall, 29.739% of pixels were potentially improved.

For shadow regions with $10\le L^*<25$, about 25.246% of pixels were improved by the oracle blend, confirming that the low-light input still contains usable chromatic information in some regions.

### Noise-Reliability Indicator

The chromatic SNR is derived from local flat-area noise relative to chromatic signal strength. On validation data:

- SNR 10th percentile: 0.50
- Median SNR: 1.65
- SNR 90th percentile: 4.81

The latest results show that the input reliability indicator is useful for reducing aggressive corrections, although it did not yield a statistically significant average improvement over CIDNet.

### Controlled Exposure Test

A controlled exposure simulation was run with gains from 0.50 to 0.02. The noise-aware rule kept the output close to CIDNet at moderate/high gains and automatically reduced its blending weight near extreme darkness:

| Gain | Mean $L^*$ | Original CIDNet $\Delta E_{00}$ | Global Blend $\Delta E_{00}$ | Soft Rule $\Delta E_{00}$ |
| :---: | :---: | :---: | :---: | :---: |
| 0.50 | 38.346 | 21.946 | 21.807 | 21.904 |
| 0.20 | 24.240 | 18.498 | 18.400 | 18.493 |
| 0.10 | 16.247 | 12.155 | 12.012 | 12.157 |
| 0.05 | 10.215 | 11.941 | 11.701 | 11.941 |
| 0.02 | 4.977 | 21.052 | 20.629 | 21.052 |

In extreme low exposure, read noise dominates and the soft rule approaches $w\to0$, preventing unreliable input color from corrupting the CIDNet result.

---

## Main Conclusions

1. Global blending should not be used: it changes 100% of pixels and consistently worsens PSNR, SSIM, and $\Delta E_{00}$.
2. Binary selective blending changes fewer pixels but provides only negligible/noisy differences from CIDNet.
3. Oracle analysis proves that some shadow pixels contain correctable input chromatic information.
4. A noise-aware soft rule is safer than hard thresholds because it reduces correction weight in unreliable regions.
5. Frozen parameters remain stable on the independent LOLv2 Real-captured test set.
6. At extreme exposure, color information in the low-light input is unreliable and the system should trust CIDNet.

---

## Installation

```bash
pip install torch torchvision einops timm huggingface_hub safetensors \
  scikit-image opencv-python pandas matplotlib tqdm
```

The notebook also uses the HVI-CIDNet repository and Google Drive when run in Google Colab:

```python
!git clone https://github.com/Fediory/HVI-CIDNet.git
```

---

## Running the Notebook

Open `P10_HVICIDNet.ipynb` in Google Colab and run the cells in order:

1. Install dependencies and clone HVI-CIDNet.
2. Mount Google Drive and place the LOLv1/LOLv2 datasets in the configured paths.
3. Run dataset splitting and preprocessing.
4. Run CIDNet inference.
5. Run validation, test, oracle, noise-SNR, and independent dataset experiments.

The notebook writes generated tables and figures to `/content/output_p10/` in Colab.
