# AlphaFold Test Repo 🧬

This repository contains the results of an AlphaFold 2 test run performed entirely locally on an **RTX 3090 GPU**.

### Performance
The 40-amino-acid test sequence (`MKWVTFISLLFLFSSAYSRGVFRRDAHKSEVAHRFKDLGE`) was aligned and completely folded into a 3D structure in **~2.5 minutes**!

### View the Structure
The `index.html` file includes an interactive 3D WebGL viewer powered by `3Dmol.js`. The structures are color-coded by prediction confidence (`pLDDT`).

- **Red**: Low confidence
- **White/Blue**: High confidence

### Files
- `model.pdb`: The top-ranking `.pdb` 3D structure output.
- `test_sequence_plddt.png`: Per-residue confidence plot.
- `test_sequence_pae.png`: Predicted Aligned Error plot.
