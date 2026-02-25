# Manim Hierarchical Refinement

Animated visualisation of the **hierarchical refinement** scheme used in continuous gravitational-wave (CW) searches.

The animation shows how an observation $T_{\rm obs}$ is partitioned into $N$ coherent segments. At each stage, an additional segment is folded in, and the parameter-space grid is refined accordingly — building up from a coarse initial grid to a fine final grid that covers the full observation.

<p align="center">
  <img src="preview.png" width="700" alt="Final frame of the hierarchical refinement animation"/>
</p>

## Requirements

- Python 3.11+
- [Manim Community](https://www.manim.community/) (`pip install manim`)
- LaTeX (BasicTeX or MacTeX)
- FFmpeg

## Usage

Open `manim.ipynb` in VS Code (or JupyterLab) with the `manim_pruning` kernel and run the cells.
