# GMB-MatrixPy Releases (Binary Distribution Only)

Official Windows x64 offline releases for **GMB-MatrixPy** (Free Base Edition). No source code is hosted in this repository.

## Latest Release: **V3.0** (3.0)
- Download page: https://github.com/GMB9453/gmb-matrixpy-releases/releases/tag/v3.0
- Package: GMB-MatrixPy_V3.0_Windows_x64.zip (121,458,812 bytes, LGPLv3 --onedir layout)
- SHA-256: c7866b811f71fa5e5becbd7244c3937bfb0569ed67fb2ee9ad0e440edda8482f
- Legal & Notices: LICENSE and THIRD_PARTY_NOTICES.txt are included in the release assets and inside the ZIP root.

### What is New in V3.0
- **Grouped Menus & Searchable Sample Browser**: Reorganized Stat(S) (<= 9 top-level items, 7 domain submenus) and Data(D) Sample Browser covering 52/52 clean-room synthetic datasets.
- **Data Prep & Recipe Studio**: AST-safe formulas, visual pipeline builder, and headless --run-recipe CLI batch reporting.
- **V3.0-Beta Modules** *(optional Feature Packs)*: Monte Carlo Tolerance Stack-Up, Constrained D/I-Optimal DOE, and CLSI EP09 Clinical Method Comparison.
- **37-Chapter Bilingual Manual** (zh_TW / en_US) & **3,446 aligned UI strings**.

### Verify Checksum (PowerShell)
`powershell
Get-FileHash .\GMB-MatrixPy_V3.0_Windows_x64.zip -Algorithm SHA256
`

### Quick Start
Extract the entire ZIP folder and run GMB-MatrixPy_V3.0\GMB-MatrixPy_V3.0.exe (keep _internal and DLLs alongside the executable). Works 100% offline with zero telemetry.

Earlier release 2.9 remains archived under Releases for compatibility.
