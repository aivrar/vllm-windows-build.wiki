# vllm-windows-build wiki

> **Choose a release:** [the Windows releases](Releases), with Python/CUDA versions, matching installers and source-build guidance.

**Native Windows builds of [vLLM](https://github.com/vllm-project/vllm) with
CUDA, Triton, and KV-cache extensions. No WSL, Docker, or Linux VM required.**

**Latest: [vLLM 0.34.0 for Windows](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.34.0-win-cu130)** for Python 3.13 /
CUDA 13.0, with PyTorch 2.14.0+cu130 and NVIDIA SM 7.5/8.6/8.9/12.0 kernels.
The same version is also built for
[Python 3.14 / CUDA 13.2](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.34.0-win-cu132-py314) (CPU TorchAudio). Older
versions (0.33.0, 0.29.0, 0.27.1 and earlier) remain on the [Releases page](https://github.com/aivrar/vllm-windows-build/releases).

> **Blackwell FP8/NVFP4:** 0.34.0 includes the issue #16 FP8 Marlin fallback
> fixes, but native Blackwell FP4 acceleration is not available on Windows and
> 0.34.0 has not been run on Blackwell hardware. See the
> [Blackwell notes](Troubleshooting#blackwell-fp8-nvfp4) if a model fails.

It includes:

- A pre-built `cp313-win_amd64` wheel (and a `cp314` build), the exact
  `vllm-windows-v14.patch` source delta, and a documented v0.34.0 build.
- The OpenAI-compatible API server, the optimized opt-in Rust frontend,
  FlashAttention payloads, and native CUDA extensions.
- Ten KV-cache compression formats: six Multi-TurboQuant methods plus four
  upstream TurboQuant variants.
- Experimental, opt-in prompt-KV offload with CPU LRU/ARC and persistent
  RAM + filesystem/NVMe LRU/ARC modes.
- Safe defaults: offload is disabled unless requested, filesystem modes
  require an explicit cache root, and no automatic disk quota is imposed.
- RTX 20xx/Turing compatibility profile: `--turing-compat` selects
  `TRITON_ATTN`, float16 KV cache, 32-token blocks, eager execution, and the
  RTX 2080 Ti-tested 0.89/one-sequence/2,048-token memory profile.

## Quick links

| Page | Contents |
|---|---|
| **[v0.34.0 release](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.34.0-win-cu130)** | Release wheels, hashes, release notes, and downloads |
| [Choose a release](Releases) | Python/CUDA versions, older releases, and build records |
| [Install](Install) | Portable installer, manual wheel install, or source build |
| [Usage](Usage) | Python embedding, OpenAI HTTP server, and KV-offload options |
| [Windows KV Offload](Windows-KV-Offload) | Design, LMCache inspiration, evidence, limitations, and roadmap |
| [Multi-TurboQuant](Multi-TurboQuant) | All KV-cache compression methods and their trade-offs |
| [Benchmarks](Benchmarks) | Model loading, cache capacity, and throughput results |
| [Build from source](Build) | Apply the v14 patch to upstream v0.34.0 and build the wheel |
| [Architecture](Architecture) | Patch, wheel, launcher, and runtime structure |
| [Troubleshooting](Troubleshooting) | Common installation, build, model, and runtime errors |
| [Blackwell FP8/NVFP4](Troubleshooting#blackwell-fp8-nvfp4) | Issue #16 symptoms, fixes, and native FP4 limitations |

## Current validation

Both exact wheels installed and served Qwen3.5-9B GPTQ on an RTX 3090. Each answered the first eager INT8 per-token-head request with launcher warm-up disabled, passed all six Multi-TurboQuant formats and the FP8 Marlin regression, and restored 1,152 of 1,452 prompt tokens from CPU memory with identical output. Blackwell hardware remains unvalidated for these wheels.

The [build record](https://github.com/aivrar/vllm-windows-build/blob/master/docs/v0.34.0-build.md) lists the wheel hashes and pinned source revisions. Thanks to [Astemiir](https://github.com/aivrar/vllm-windows-build/issues/23) for the v14 Windows port.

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
| **[v0.34.0-win-cu130 (latest)](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.34.0-win-cu130)** | 0.34.0 | 3.13 / 13.0 | Torch 2.14, v14 source patch, issue #16 Marlin fallback, Windows KV rewrite and Qwen3.5 fallback |
| [v0.34.0-win-cu132-py314](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.34.0-win-cu132-py314) | 0.34.0 | 3.14 / 13.2 | Same as above with CPU TorchAudio |
| [v0.33.0-win-cu130](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.33.0-win-cu130) | 0.33.0 | 3.13 / 13.0 | Previous release, v12 source patch |
| [v0.33.0-win-cu132-py314](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.33.0-win-cu132-py314) | 0.33.0 | 3.14 / 13.2 | Same as above with CPU TorchAudio |
| [v0.29.0-win-cu132-py314](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.29.0-win-cu132-py314) | 0.29.0 | 3.14 / 13.2 | First Python 3.14 build; issue #16 Marlin fallback |
| [v0.29.0-win-cu130-rc1](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.29.0-win-cu130-rc1) (prerelease) | 0.29.0 | 3.13 / 13.0 | Issue #16 Marlin fallback fixes |
| [v0.27.1-win-cu130](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.27.1-win-cu130) | 0.27.1 | 3.13 / 13.0 | Torch 2.13, Qwen3.5 GPU validation, v10 source patch, persistent KV tiers |
| [v0.26.0-win-cu128](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.26.0-win-cu128) | 0.26.0 | 3.13 / 12.8 | SM 7.5/8.6/8.9/12.0 and Turing profile |
| [v0.25.1-win-cu128](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.25.1-win-cu128) | 0.25.1 | 3.13 / 12.8 | CPU/filesystem KV offload and persistent reuse |
| [v0.24.0-win-cu128](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.24.0-win-cu128) | 0.24.0 | 3.13 / 12.8 | Rust tool parser and packaging fixes |
| [v0.23.0-win-cu128](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.23.0-win-cu128) | 0.23.0 | 3.13 / 12.8 | Rust frontend |
| [v0.21.0-win-cu128](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.21.0-win-cu128) | 0.21.0 | 3.13 / 12.8 | RTX 50-series SM 12.0 support |

## See also

- [Main repository](https://github.com/aivrar/vllm-windows-build)
- [vLLM upstream](https://github.com/vllm-project/vllm)
- [LMCache](https://github.com/LMCache/LMCache)
- [Multi-TurboQuant](https://github.com/aivrar/multi-turboquant)
- [triton-windows](https://github.com/triton-lang/triton-windows)
