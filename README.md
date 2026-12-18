# Sintered Nd–Fe–B Dataset Explorer

An interactive, dependency-free web explorer for sintered Nd–Fe–B base magnets extracted from
the literature with an LLM-assisted pipeline and quality-controlled (composition-sum and
physical-range checks, de-duplication).

**Live page:** https://hnuai4m.github.io/-sintered-NdFeB-RAG-/

## Contents

This public release contains a **50% subset** of the quality-controlled dataset:
**236 samples from 99 papers**, selected at the paper level (all samples of a selected paper are
included). The data are embedded in `docs/index.html`; no separate data file is distributed.

The explorer supports keyword search by paper, DOI or country; minimum H<sub>cj</sub>,
B<sub>r</sub> and (BH)<sub>max</sub> filters; a year range; a light-rare-earth-only (no Dy/Tb)
filter; a reliable-composition filter; column selection, sorting, and a per-record detail view
with a link to the source DOI.

Values are LLM-extracted and LLM-judge-audited estimates, not human ground truth. Records with
`comp_reliable = False` have compositions flagged by the audit as possibly mis-extracted and are
marked with ⚠.

## Usage

Open `docs/index.html` in a browser (no server needed), or publish it with GitHub Pages
(Settings → Pages → Branch `main`, folder `/docs`).

## License

MIT — see `LICENSE`.

## Citation

If you use this explorer or its data, please cite:

C. Nam et al., *An LLM-Assisted Multimodal Materials-Informatics Pipeline for Predicting
Remanence and Intrinsic Coercivity in Sintered Nd–Fe–B Magnets*, Materials Today Communications
(under review).
