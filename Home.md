# vllm-windows-build wiki

> **Choose a release:** [the Windows releases](Releases), with Python/CUDA versions, matching installers and source-build guidance.

**Native Windows builds of [vLLM](https://github.com/vllm-project/vllm) with
CUDA, Triton, and KV-cache extensions. No WSL, Docker, or Linux VM required.**

**Latest: [vLLM 0.33.0 for Windows](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.33.0-win-cu130)** for Python 3.13 /
CUDA 13.0, with PyTorch 2.14.0+cu130 and NVIDIA SM 7.5/8.6/8.9/12.0 kernels.
The same version is also built for
[Python 3.14 / CUDA 13.2](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.33.0-win-cu132-py314) (CPU TorchAudio). Older
versions (0.29.0, 0.27.1 and earlier) remain on the [Releases page](https://github.com/aivrar/vllm-windows-build/releases).

> **Blackwell FP8/NVFP4:** 0.33.0 includes the issue #16 FP8 Marlin fallback
> fixes, but native Blackwell FP4 acceleration is not available on Windows and
> 0.33.0 has not been run on Blackwell hardware. See the
> [Blackwell notes](Troubleshooting#blackwell-fp8-nvfp4) if a model fails.

It includes:

- A pre-built `cp313-win_amd64` wheel (and a `cp314` build), the exact
  `vllm-windows-v12.patch` source delta, and a documented v0.33.0 build.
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
| **[v0.33.0 release](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.33.0-win-cu130)** | Release wheels, hashes, release notes, and downloads |
| [Choose a release](Releases) | Python/CUDA versions, older releases, and build records |
| [Install](Install) | Portable installer, manual wheel install, or source build |
| [Usage](Usage) | Python embedding, OpenAI HTTP server, and KV-offload options |
| [Windows KV Offload](Windows-KV-Offload) | Design, LMCache inspiration, evidence, limitations, and roadmap |
| [Multi-TurboQuant](Multi-TurboQuant) | All KV-cache compression methods and their trade-offs |
| [Benchmarks](Benchmarks) | Model loading, cache capacity, and throughput results |
| [Build from source](Build) | Apply the v12 patch to upstream v0.33.0 and build the wheel |
| [Architecture](Architecture) | Patch, wheel, launcher, and runtime structure |
| [Troubleshooting](Troubleshooting) | Common installation, build, model, and runtime errors |
| [Blackwell FP8/NVFP4](Troubleshooting#blackwell-fp8-nvfp4) | Issue #16 symptoms, fixes, and native FP4 limitations |

## Current validation

The final `0.33.0` wheels were installed outside the source tree and tested on
an RTX 3090 with the local Qwen3.5-9B GPTQ checkpoint. The Python 3.14 wheel
passed the same checks with identical results.

| Artifact | Size | SHA-256 |
|---|---:|---|
| `vllm-0.33.0-cp313-cp313-win_amd64.whl` | 243,466,236 bytes | `28c45d24e246d515d1ae87e8ca286cf7d3b1dadbd8aec4feb685b01b93627321` |
| `vllm-0.33.0-cp314-cp314-win_amd64.whl` | 244,879,376 bytes | `80d68165c53df4f46e7ee0c27f4e5847307f788fbb909037a6295c97d6becbef` |

| Validation | Result |
|---|---|
| Real-model serving | Ordinary and streaming chat with compilation and CUDA graphs |
| Portable install | `install.bat` from an empty folder, then a `launch.bat` chat request |
| Multi-TurboQuant GPU paths | **6/6 cache formats passed** write/decode |
| FP8 Marlin (issue #16) | Padded LM head with/without bias: relative L2 0.223% / 0.276% |
| CPU-ARC restore | 1,056 / 1,452 cached tokens; identical generated token IDs |
| Focused Windows regressions | 46 passed, 24 skipped (POSIX-only or CUDA-without-Triton) |

These are focused compatibility/correctness checks from one machine and model,
not broad benchmarks or performance guarantees. Blackwell hardware, filesystem
offload modes, and other model families were not validated for 0.33.0. Direct
GGUF files are not supported by the Windows launcher; use a Hugging Face-format
model with compatible weights. The full record is in the
[v0.33.0 build record](https://github.com/aivrar/vllm-windows-build/blob/master/docs/v0.33.0-build-candidate.md).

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
| **[v0.33.0-win-cu130 (latest)](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.33.0-win-cu130)** | 0.33.0 | 3.13 / 13.0 | Torch 2.14, v12 source patch, issue #16 Marlin fallback, sleep-allocator and pinned-offload fixes |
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
