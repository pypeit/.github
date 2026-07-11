<p align="center">
  <img src="https://raw.githubusercontent.com/pypeit/PypeIt/release/doc/_static/PypeIt_color_white_txt_black_background.png" alt="PypeIt logo" width="500"/>
</p>

<h1 align="center">The PypeIt Organization</h1>

<p align="center"><i>The Python Spectroscopic Data Reduction Pipeline — and the tools that grow around it.</i></p>

## About

**PypeIt** (pronounced *"pipe it"*) is a Python package for the semi-automated
reduction of astronomical spectroscopic data. It turns raw spectrograph frames
into calibrated, science-ready 1D and 2D spectra, and supports long-slit,
multi-slit, and cross-dispersed echelle data from a large and growing list of
instruments.

This GitHub Organization is the home for the PypeIt pipeline itself, its
development and testing infrastructure, and a collection of companion tools and
datasets built by the PypeIt community for spectroscopic reduction and analysis.

## Core repositories

| Repository | Description |
|---|---|
| [**PypeIt**](https://github.com/pypeit/PypeIt) | The Python Spectroscopic Data Reduction Pipeline — the flagship package. |
| [**PypeIt-development-suite**](https://github.com/pypeit/PypeIt-development-suite) | Example datasets and end-to-end tests used to develop and validate PypeIt across instruments. |

## Companion tools

| Repository | Description |
|---|---|
| [**arclines**](https://github.com/pypeit/arclines) | Database of arc lines from optical–IR spectrographs, used for wavelength calibration. |
| [**tell_grid**](https://github.com/pypeit/tell_grid) | Generates telluric absorption grids for telluric correction. |
| [**kcwitools**](https://github.com/pypeit/kcwitools) | Tools for KCWI (Keck Cosmic Web Imager) reduction and analysis. |
| [**spit**](https://github.com/pypeit/spit) | Deep-learning classification of spectral images. |

## Projects &amp; miscellany

| Repository | Description |
|---|---|
| [**the-holy-grail**](https://github.com/pypeit/the-holy-grail) | Wavelength-solution experiments — "one solution to rule them all." |
| [**pypeit-and-dragons**](https://github.com/pypeit/pypeit-and-dragons) | A comparison of reducing Gemini data with DRAGONS and PypeIt. |
| [**shane-telescope**](https://github.com/pypeit/shane-telescope) | Work related to the Shane telescope at Lick Observatory. |
| [**adap**](https://github.com/pypeit/adap) | Organizes ADAP-related work, papers, etc. |
| [**PypeIt-misc**](https://github.com/pypeit/PypeIt-misc) | Assorted material related to PypeIt. |

## Getting started

- 📦 **Install &amp; docs:** the full documentation lives at
  [pypeit.readthedocs.io](https://pypeit.readthedocs.io).
- 🐛 **Issues &amp; questions:** open an issue on the relevant repository, or join
  the PypeIt community Slack (see the main
  [PypeIt README](https://github.com/pypeit/PypeIt#readme)).
- 🤝 **Contributing:** contributions are welcome — see the contribution guide in
  the [PypeIt](https://github.com/pypeit/PypeIt) repository.

## Citing PypeIt

If you use PypeIt in your research, please cite the project as described in the
[main PypeIt repository](https://github.com/pypeit/PypeIt#citation). PypeIt is
released under the BSD-3-Clause license.
