### Phail Sharq (`@whoekage`)

CTO at [Innoforce](https://innoforce.kz) ([Avtobys](https://avtobys.kz) — urban mobility & transit payments across 20+ cities in Kazakhstan) by day.  
Day-to-day production work lives in private GitLab; this GitHub hosts my **independent, personal open-source ML systems research** on a single 24 GiB RTX 4090 (plus upstream open-source contributions such as `nodejs/node`).

- **Research Notes / Blog:** **[whoekage.github.io](https://whoekage.github.io)**
- **Main ML Repository:** **[whoekage/single-gpu-moe](https://github.com/whoekage/single-gpu-moe)** — custom `VQ4_8/10/12/15` CUDA kernels (`MMVQ` + `MMQ`) for `llama.cpp`, `LLAMA_GRAPH_SLOTS=1` (74-LOC speculative-decoding graph cache), 93 Lean 4 formal proofs, native PyTorch LoRA/RL over packed VQ weights, and a C++ MoE/Engram activation tracer.
- **Contact:** [sharkaev.ph@gmail.com](mailto:sharkaev.ph@gmail.com)

#### Latest Single-RTX-4090 Highlights ([Read Post #1 →](https://whoekage.github.io/posts/single-4090-vq4-moe-95k.html))

| Model | GPU Weights | VRAM @ 95K–131K | Decode Speed | HumanEval+ | AIME 24 / 25 | GPQA Diamond |
|---|---:|---:|---:|---:|---:|---:|
| 26B MoE `Q4_K_M` baseline | 17.56 GB | OOM @ 95K (`slots=1`) / 21,975 MiB (`slots=0`) | 88.4 tok/s @ 95K | — | — | — |
| **26B MoE `VQ4` + RL** | **10.42 GB (−41%)** | **16,492 MiB @ 95K (+7.9 GiB free)** | **111.0 tok/s @ 95K** (`145–158` short) | **94.5%** | **86.7% / 70.0%** | **70.2%** |
| **Qwen4-35B-A3B `VQ4`** *(0 C++ edits)* | **14.35 GB (−5.0 GB)** | **17,411 MiB @ 131K (+7.0 GiB free)** | **195–206 tok/s @ 131K (MTP)** | 86.6% | 83.3% / 66.7% | **77.8%** |

*Open to compute grants, research residencies, and collaborations on scaling 8K+ on-policy RL for compressed MoE reasoning models.*
