# PanoWorld: Geometry-Consistent Panoramic Video World Modeling

**NeurIPS 2026** · [Project page](https://drow999.github.io/PanoWorld/) · [Paper](https://arxiv.org/abs/2605.15391) · [Code](https://github.com/ostadabbas/PanoWorld)

Le Jiang, Xiangyu Bai, Bishoy Galoaa, Shayda Moezzi, Caleb James Lee, Tooba Imtiaz, Edmund Yeh, Jennifer Dy, Yanzhi Wang, Sarah Ostadabbas<br>
Northeastern University

PanoWorld is a panoramic video world model that generates geometry-consistent 360° video from a single perspective image and a text prompt.

[![PanoWorld overview](static/pano/intro.png)](https://drow999.github.io/PanoWorld/)

## This repository

This repository hosts the project website, served from the `gh-pages` branch at https://drow999.github.io/PanoWorld/. It holds the page (`index.html`), the 360° viewer (`360_viewer.html`), and the videos and images shown on the page (`static/`).

The inference code, the pre-trained checkpoint and the 150-clip evaluation set are in the [code repository](https://github.com/ostadabbas/PanoWorld).

## Citation

```bibtex
@inproceedings{jiang2026panoworld,
  title={PanoWorld: Geometry-Consistent Panoramic Video World Modeling},
  author={Jiang, Le and Bai, Xiangyu and Galoaa, Bishoy and Moezzi, Shayda and Lee, Caleb James and Imtiaz, Tooba and Yeh, Edmund and Dy, Jennifer and Wang, Yanzhi and Ostadabbas, Sarah},
  booktitle={Advances in Neural Information Processing Systems (NeurIPS)},
  year={2026},
  eprint={2605.15391},
  archivePrefix={arXiv}
}
```

## Acknowledgment

The 360° viewer on the page is [html-360-viewer](https://github.com/ProGamerGov/html-360-viewer) by Ben Egan, used under the MIT License.
