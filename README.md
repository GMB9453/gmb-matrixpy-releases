# GMB-MatrixPy V2.9 — Official Windows Binary Releases

**GMB-MatrixPy** is a 100% offline Windows desktop statistical, quality engineering, and Design of Experiments (DOE) application built by **GMB Lab**. This repository hosts official, standalone, zero-telemetry binary releases for the **Free Base Edition** — no source code is hosted here.

![GMB-MatrixPy Free Base Edition](https://github.com/GMB9453/gmb-matrixpy-releases/releases/download/v2.9/gmb_free_base_cover.png)

## Download Options

- **GitHub Releases (Direct Mirror):** [Latest Release (v2.9)](https://github.com/GMB9453/gmb-matrixpy-releases/releases/latest)
- **Gumroad ($0+ Free Base Edition):** https://mediawave34.gumroad.com/l/gmb-matrixpy-free

---

## What's Included in the Free Base Edition (Perpetual, $0)

No account, no license key, no cloud login, and no telemetry required for the Free Base Edition:

- **Descriptive Statistics** & summary KPI tables
- **Normality Tests** & Q-Q probability plots
- **Scatter, Correlation & Regression** analysis
- **2-Level Factorial DOE** (design creation & analysis)
- **Taguchi Robust Design** (orthogonal arrays & S/N ratios)
- **32-Chapter Offline User Manual** (English & Traditional Chinese UI)
- **Light & Dark Themes** with HiDPI scaling and CSV / Excel import

## System Requirements

- Windows 10 or Windows 11 (64-bit)
- Standalone `.exe` (~115 MB) — no Python installation required
- Fully offline / air-gapped compatible

## Verify Checksum (PowerShell)

Before running the binary, verify its integrity against `SHA256SUMS.txt`:

```powershell
Get-FileHash -Algorithm SHA256 .\GMB-MatrixPy_V2.9.exe
```

Expected SHA-256 (`v2.9`):

```text
737659d44bb9d0b8f6eb8f03e257256115c7c45608289e1e307dace71808f3d6
```

## Windows SmartScreen Note

Because this indie desktop build is currently distributed as an unsigned standalone `.exe`, Windows SmartScreen may show an "Unknown publisher" notice on first launch. Verify the SHA-256 hash above matches the official release, then click **More info → Run anyway**.

---

## Optional Modular Upgrade Packs (Offline Ed25519 Keys)

Need specialized engineering modules? Purchase only the packs you need — keys work 100% offline with Annual or Perpetual licensing:

- **Pro All-Access Suite (3 QC Packs — 9 Modules: RSM, ANOVA/SPC/Capability, AIAG MSA):** `$299/yr` or `$499 perpetual` — https://mediawave34.gumroad.com/l/gmb-pack-all-pro
- **Enterprise Full-Suite Edition (All 11 Packs — 26 Modules):** `$549/yr` or `$1,399 perpetual` — https://mediawave34.gumroad.com/l/gmb-pack-enterprise-suite
- **Individual Packs (starting at `$99/yr` / `$249 perpetual`):**
  - RSM & Optimization: https://mediawave34.gumroad.com/l/gmb-pack-rsm
  - ANOVA, SPC & Capability: https://mediawave34.gumroad.com/l/gmb-pack-spc-cap
  - AIAG MSA Full Suite: https://mediawave34.gumroad.com/l/gmb-pack-msa
  - Reliability & Life Data: https://mediawave34.gumroad.com/l/gmb-pack-reliability
  - MedTech & Pharma Validation: https://mediawave34.gumroad.com/l/gmb-pack-validation
  - Formulation & Advanced DOE: https://mediawave34.gumroad.com/l/gmb-pack-formulation-doe
  - Multivariate & Yield Analytics: https://mediawave34.gumroad.com/l/gmb-pack-multivariate
  - Biomed Lab Assays: https://mediawave34.gumroad.com/l/gmb-pack-biomed-lab
  - IE & Sampling Operations: https://mediawave34.gumroad.com/l/gmb-pack-ie-ops
  - Predictive Analytics & Time Series: https://mediawave34.gumroad.com/l/gmb-pack-predictive-analytics
  - Advanced SPC Monitoring: https://mediawave34.gumroad.com/l/gmb-pack-advanced-spc

© GMB Lab — Offline Quality & Statistical Engineering Software.
