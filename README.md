# TabMosaic

Official repository for **TabMosaic: Unified In-Context Diffusion for Tabular Generative Tasks** ([arXiv:2610.15699](https://arxiv.org/abs/2610.15699)).

TabMosaic is one pretrained diffusion model that answers conditional queries `p(x_S | x_obs, D)` on a table it has never seen: given the table `D` as context, it generates any set `S` of target cells of a row. Generation, conditional generation and imputation are the same query with a different target set, and none of them trains or tunes anything on the table.

## Code and pretrained weights: coming soon

The code and the pretrained weights are not available yet. 
We will publish them in this repository as soon as the release is approved.

To get notified, use **Watch → Custom → Releases** at the top of this page.

## Citation

```bibtex
@article{kim2026tabmosaic,
  title   = {TabMosaic: Unified In-Context Diffusion for Tabular Generative Tasks},
  author  = {Kim, Jayoung and Hong, Sanghyun and Park, Noseong},
  journal = {arXiv preprint arXiv:2610.15699},
  year    = {2026}
}
```
