### Phail Sharq (`@whoekage`)

CTO at [Innoforce](https://innoforce.kz) ([Avtobys](https://avtobys.kz) — transit payments across 20+ cities in Kazakhstan). Corporate work lives in private GitLab; this GitHub hosts independent single-GPU ML systems research and open-source tools.

#### Single-RTX-4090 Results ([Post #1 →](https://whoekage.github.io/posts/single-4090-vq4-moe-95k.html))

| Model | GPU Weights | VRAM @ 95K–131K | Decode Speed | HumanEval+ | AIME 24 / 25 | GPQA Diamond |
|---|---:|---:|---:|---:|---:|---:|
| `Inkling-2-Mini` `Q4_K_M` baseline | 17.56 GB | OOM @ 95K (`slots=1`) / 21,975 MiB (`slots=0`) | 88.4 tok/s @ 95K | — | — | — |
| **`Inkling-2-Mini` `VQ4` + RL** | **10.42 GB (−41%)** | **16,492 MiB @ 95K (+7.9 GiB free)** | **111.0 tok/s @ 95K** (`145–158` short) | **94.5%** | **86.7% / 70.0%** | **70.2%** |
| **`Qwen4-35B-A3B` `VQ4`** *(0 C++ edits)* | **14.35 GB (−5.0 GB)** | **17,411 MiB @ 131K (+7.0 GiB free)** | **195–206 tok/s @ 131K (MTP)** | 86.6% | 83.3% / 66.7% | **77.8%** |

#### Open-Source Tracks

- **ML Kernels & Proofs:** [whoekage/single-gpu-moe](https://github.com/whoekage/single-gpu-moe) — `VQ4_8/10/12/15` CUDA kernels (`MMVQ` + `MMQ`) for `llama.cpp`, 74-LOC `LLAMA_GRAPH_SLOTS=1`, 93 Lean 4 proofs, native PyTorch LoRA/RL over packed VQ weights, and a C++ MoE/Engram tracer.
- **Research Notes:** [whoekage.github.io](https://whoekage.github.io) — MoE quantization, custom CUDA kernels, on-policy RL, and formal verification.
- **Stock Models:** [huggingface.co/whoekage](https://huggingface.co/whoekage) — strictly stock-weight `VQ4` GGUF releases (`Inkling-2-Mini`, `Qwen4-35B-A3B`) and reproducible LoRA adapters.
- **Upstream Runtime Patches:** [nodejs/node](https://github.com/nodejs/node) and Node.js infrastructure (e.g., [porsager/postgres](https://github.com/porsager/postgres)).
- **Backend Tools:** [whoekage/bunny-route](https://github.com/whoekage/bunny-route) — Express-style RabbitMQ client for Node.js/TypeScript (middleware, retry, RPC, dead-letter queues).

**Contact:** [sharkaev.ph@gmail.com](mailto:sharkaev.ph@gmail.com) — open to compute grants, research residencies, and scaling 8K+ on-policy RL on compressed MoE models.
