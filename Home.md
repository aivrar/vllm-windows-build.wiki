# vllm-windows-build wiki

**Native Windows builds of [vLLM](https://github.com/vllm-project/vllm) with
CUDA, Triton, and KV-cache extensions. No WSL, Docker, or Linux VM required.**

The current release is
**[vLLM 0.25.1 for Windows](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.25.1-win-cu128)**.
It targets CPython 3.13, PyTorch 2.11.0+cu128, CUDA 12.8, and NVIDIA
SM 8.6/8.9/12.0 GPUs.

It includes:

- A pre-built `cp313-win_amd64` wheel and reproducible Windows patchset.
- The OpenAI-compatible API server, Rust frontend/tool parser, FlashAttention
  payloads, and native CUDA extensions.
- Ten KV-cache compression formats: six Multi-TurboQuant methods plus four
  upstream TurboQuant variants.
- Experimental, opt-in prompt-KV offload with CPU LRU/ARC and persistent
  RAM + filesystem/NVMe LRU/ARC modes.
- Safe defaults: offload is disabled unless requested, filesystem modes
  require an explicit cache root, and no automatic disk quota is imposed.

## Quick links

| Page | Contents |
|---|---|
| **[Latest release](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.25.1-win-cu128)** | Wheels, hashes, release notes, and downloads |
| [Install](Install) | Portable installer, manual wheel install, or source prerequisites |
| [Usage](Usage) | Python embedding, OpenAI HTTP server, and KV-offload options |
| [Windows KV Offload](Windows-KV-Offload) | Design, LMCache inspiration, evidence, limitations, and roadmap |
| [Multi-TurboQuant](Multi-TurboQuant) | All KV-cache compression methods and their trade-offs |
| [Benchmarks](Benchmarks) | Model loading, cache capacity, and throughput results |
| [Build from source](Build) | Apply the current patch and compile in the v2 workspace |
| [Architecture](Architecture) | Patch, wheel, launcher, and runtime structure |
| [Troubleshooting](Troubleshooting) | Common installation, build, model, and runtime errors |

## Current validation

The final `0.25.1+cu128` wheel was validated on an RTX 3090 with
Qwen3-14B-abliterated-AWQ-4bit.

| Validation | Result |
|---|---|
| Low-level GPU transfer matrix | **24/24 passed** |
| CPU LRU and ARC | Each restored 1,440 of 1,451 prompt tokens with exact output |
| Forced filesystem LRU | 1.359 s cold, 1.017 s restore, exact output |
| Forced filesystem ARC | 1.365 s cold, 0.763 s restore, exact output |
| New-process persistent LRU reuse | 0.963 s, 1,440 cached tokens, exact output |
| Installed release-wheel persistent reuse | 0.806 s, 1,440 cached tokens, exact output |

These are focused eager-mode correctness measurements from one machine and
model, not broad benchmark distributions or performance guarantees. The
filesystem tests forced the target prefix beyond the configured 256 MiB RAM
tier before restoring it.

## LMCache relationship

The local Windows tiering work was informed by the public architecture and
feature set of [LMCache](https://github.com/LMCache/LMCache). It is an
independent adaptation built on vLLM's native offloading framework; it does
not copy or bundle LMCache code and does not claim LMCache feature parity.
Thanks to the LMCache maintainers for publishing the work that inspired this
direction.

Remote/distributed cache, P2P, NIXL, GDS, object-store tiers, and CacheBlend
are not included. See [Windows KV Offload](Windows-KV-Offload) for the
implemented scope and possible next steps.

## Releases

| Release | vLLM | Python / CUDA | Notable additions |
|---|---|---|---|
| **[v0.25.1-win-cu128](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.25.1-win-cu128)** | 0.25.1 | 3.13 / 12.8 | CPU/filesystem KV offload and persistent reuse |
| [v0.24.0-win-cu128](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.24.0-win-cu128) | 0.24.0 | 3.13 / 12.8 | Rust tool parser and packaging fixes |
| [v0.23.0-win-cu128](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.23.0-win-cu128) | 0.23.0 | 3.13 / 12.8 | Rust frontend |
| [v0.21.0-win-cu128](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.21.0-win-cu128) | 0.21.0 | 3.13 / 12.8 | RTX 50-series SM 12.0 support |

## See also

- [Main repository](https://github.com/aivrar/vllm-windows-build)
- [vLLM upstream](https://github.com/vllm-project/vllm)
- [LMCache](https://github.com/LMCache/LMCache)
- [Multi-TurboQuant](https://github.com/aivrar/multi-turboquant)
- [triton-windows](https://github.com/triton-lang/triton-windows)
