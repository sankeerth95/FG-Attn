# FG-Attn: Leveraging Fine-Grained Sparse Attention in Video Diffusion Models

Code for the FG-Attn paper (TMLR): fine-grained sparse attention for video diffusion transformers,
implemented as a sliced-attention kernel on FlashAttention 3.

| path | contents |
|---|---|
| `kernels/` | submodule [FG-Attn-kernels](https://github.com/sankeerth95/FG-Attn-kernels): the FA3 sliced-attention kernel, the microbenchmarks behind the paper's kernel figures, and XOR-distance mask merging |

The end-to-end video generation code (Wan 2.1, HunyuanVideo, LTX-2) will be added to this repository.

## Getting started

```bash
git clone --recursive https://github.com/sankeerth95/FG-Attn.git
cd FG-Attn/kernels
```

Then follow [`kernels/README.md`](https://github.com/sankeerth95/FG-Attn-kernels#readme) to build the kernel and reproduce the microbenchmarks (requires an H100).
