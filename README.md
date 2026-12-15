# Secure-MMIF-Review

Code for the three worked examples in the review article
**"[ARTICLE TITLE]"** (secure multimodal medical image fusion: fusion quality, image encryption, and protecting fused images in transit).

The scripts recompute every number in the article's worked examples from the original images, using one fixed random seed, so the results can be reproduced exactly.

| Script | Article section | What it produces |
|---|---|---|
| `fusion_metrics.py` | Section 5.4 | Fusion quality of seven MRI–PET fusion methods on 20 atlas image pairs: EN, SD, MI, Q<sup>AB/F</sup>, SSIM and PSNR against the two source images, plus scores against the atlas overlay, Wilcoxon signed-rank tests and a ranking comparison |
| `aes_mri_case_study.py` | Section 8.2 | AES-ECB, AES-CBC and AES-CTR on one brain MRI slice: entropy, adjacent-pixel correlation, NPCR/UACI with reused and fresh IVs, and decryption after salt-and-pepper, Gaussian, speckle and cropping attacks (Tables 11–12, Figures 6–7) |
| `fused_image_encryption.py` | Section 9.4 | AES-GCM, AES-CBC, AES-CTR and a textbook chaotic cipher applied to the fused images, sent through clean, bit-error, salt-and-pepper and tampering channels; also the payload of fuse-then-protect versus protecting both source images |

## Repository layout

```
Secure-MMIF-Review/
├── fusion_metrics.py            Section 5.4
├── aes_mri_case_study.py        Section 8.2
├── fused_image_encryption.py    Section 9.4 (imports its settings from fusion_metrics.py)
├── requirements.txt
├── LICENSE
├── data/                        images go here (not included, see below)
└── results/                     created when the scripts run
```

## Installation

Python 3.9 or later.

```bash
git clone https://github.com/kandalaramesh/Secure-MMIF-Review.git
cd Secure-MMIF-Review
pip install -r requirements.txt
```

## Data

The images are **not** redistributed in this repository. All source images come from the Harvard Whole Brain Atlas (AANLIB): https://www.med.harvard.edu/aanlib/

Place them as follows, with each file named by its 3-digit ID (e.g. `023.png`):

```
data/
├── MR_T1/          MRI T1 slices (source image A)
├── PET/            PET slices (source image B)
├── T1_PET/         atlas MRI–PET overlay (used only for the second, overlay-referenced evaluation)
├── MR_T2/023.png   the T2-weighted axial slice used in Section 8.2
└── fused/
    ├── PCA/  VGG19/  LP-EMD/  ASFE/  CEEMDAN-LPAS/  MSRPAN/  PFHBSSO-DTCWT/
```

**Image IDs.** The worked examples use 20 evenly spaced IDs from 023 to 116:

`023 028 033 038 043 047 052 057 062 067 072 077 082 087 092 096 101 106 111 116`

**Fused images.** The fused images in `data/fused/<method>/` were produced by running each method's own published code on the MRI–PET pairs above, at the settings recommended by its authors. The article cites the source of each method. They are not included here. If your folders or file names differ (e.g. `fused_023.png`), edit the `CONFIG` block at the top of `fusion_metrics.py`; `fused_image_encryption.py` reads the same settings.

## Running the experiments

Run from the repository folder:

```bash
python fusion_metrics.py           # Section 5.4
python aes_mri_case_study.py       # Section 8.2
python fused_image_encryption.py   # Section 9.4, a few minutes (run fusion_metrics.py first)
```

`aes_mri_case_study.py` also accepts another slice: `python aes_mri_case_study.py path/to/slice.png`.

## Outputs

All results go to `results/`.

**`results/metrics_results/`** (Section 5.4)
- `selected_ids.txt`: the 20 image IDs used
- `per_image.csv`, `summary.csv`: metrics against the source images, per image and as mean ± SD per method
- `wilcoxon.csv`: each method against CEEMDAN-LPAS
- `per_image_vs_overlay.csv`, `summary_vs_overlay.csv`: MSE, PSNR, SSIM, CC and VIF against the atlas overlay
- `ranking_comparison.csv`: method ranks under the two references

**`results/aes_case_study/`** (Section 8.2)
- `table11_statistics.csv`, `table12_distortions.csv`: rows of Tables 11 and 12
- `figure6.png`, `figure7.png`: Figures 6 and 7 (300 dpi)
- `images/`: every cipher and decrypted image
- `run_info.txt`: image, seed, key, IV and nonce used

**`results/encryption_results/`** (Section 9.4)
- `per_image_cipher_stats.csv`, `summary_cipher_stats.csv`: entropy, correlation, NPCR, UACI and timing per cipher
- `per_image_channels.csv`, `summary_channels.csv`, `summary_channels_by_method.csv`: whether the receiver rejected or accepted each ciphertext, and PSNR/SSIM of accepted images
- `payload_sources_vs_fused.csv`: bytes and AES-GCM time for MRI + PET versus one fused image
- `example_CEEMDAN-LPAS_023/`: cipher and decrypted images for one example

## Notes

- **Seed.** Keys, IVs, nonces and noise all come from one seeded generator (`SEED = 2026`) so that every number can be reproduced. This is for reproducibility only: a real system must draw keys and IVs from a cryptographic random source (e.g. `Crypto.Random.get_random_bytes`).
- **The chaotic cipher is not secure.** `fused_image_encryption.py` includes a simple textbook logistic-map permutation–diffusion cipher only to represent the chaos-based family reviewed in the article. It is not a proposed method.
- **Timing.** AES runs in compiled code, while the chaotic cipher is plain Python, so only the AES timings are meaningful.
- **Q<sup>AB/F</sup>.** Published implementations differ in small details (e.g. pixels with zero gradient in both images), so absolute values can differ slightly from other papers. All methods here are scored with the same code.
- **Colour images.** PET and colour fused images are converted to YCbCr and only the luminance (Y) channel is used for the source-referenced metrics; the overlay-referenced SSIM uses full colour.

## Citation

If you use this code, please cite the article:

```
[AUTHORS], "[ARTICLE TITLE]," [JOURNAL], [YEAR]. DOI: [DOI]
```

## License

Released under the MIT License (see `LICENSE`). The Harvard Whole Brain Atlas images and the third-party fusion methods are subject to their own terms.
