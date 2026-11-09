# vllm-windows-build wiki

> **Choose a release:** [the Windows releases](Releases), with Python/CUDA versions, matching installers and source-build guidance.

**Native Windows builds of [vLLM](https://github.com/vllm-project/vllm) with
CUDA, Triton, and KV-cache extensions. No WSL, Docker, or Linux VM required.**

**vLLM 0.33.0:** regular releases for [Python 3.13 / CUDA 13.0](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.33.0-win-cu130) and [Python 3.14 / CUDA 13.2](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.33.0-win-cu132-py314) (CPU TorchAudio), validated on RTX 3090. Native Blackwell FP4 is not added.

**Optional prerelease:** [Test vLLM 0.29.0](Testing-v0.29.0), including the issue #16 Marlin fallback fixes. Native Blackwell FP4 is not added.

**Python 3.14 / CUDA 13.2:** [Regular 0.29.0 release](Testing-Python-3.14-CUDA-13.2), with CPU TorchAudio and RTX 3090 / RTX 5090 validation.

The current stable release is
**[vLLM 0.27.1 for Windows](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.27.1-win-cu130)**.
It targets CPython 3.13, PyTorch 2.13.0+cu130, CUDA 13.0, and NVIDIA
SM 7.5/8.6/8.9/12.0 GPUs. The v0.27.1 release is published with both wheel
assets attached.

> **Blackwell FP8/NVFP4:** SM 12.0 support in this wheel does not include
> native Blackwell FP4 acceleration. Issue #16's mixed FP8/NVFP4 model needs
> a Marlin setting and a manual Python fix. Follow the
> [confirmed workaround](Troubleshooting#blackwell-fp8-nvfp4);
> the published wheel and installer do not apply it automatically.

It includes:

- A pre-built `cp313-win_amd64` wheel, the exact
  `vllm-windows-v10.patch` source delta, and a reproducible v0.27.1 build
  workflow.
- The OpenAI-compatible API server, Rust frontend/tool parser, FlashAttention
  payloads, and native CUDA extensions.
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
| **[v0.27.1 release](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.27.1-win-cu130)** | Release wheels, hashes, release notes, and downloads |
| [Install](Install) | Portable installer, manual wheel install, or source prerequisites |
| [Usage](Usage) | Python embedding, OpenAI HTTP server, and KV-offload options |
| [Windows KV Offload](Windows-KV-Offload) | Design, LMCache inspiration, evidence, limitations, and roadmap |
| [Multi-TurboQuant](Multi-TurboQuant) | All KV-cache compression methods and their trade-offs |
| [Benchmarks](Benchmarks) | Model loading, cache capacity, and throughput results |
| [Build from source](Build) | Compile the v0.27.1 source in the v2 workspace or apply the v10 patch |
| [Architecture](Architecture) | Patch, wheel, launcher, and runtime structure |
| [Troubleshooting](Troubleshooting) | Common installation, build, model, and runtime errors |
| [Blackwell FP8/NVFP4 workaround](Troubleshooting#blackwell-fp8-nvfp4) | Issue #16 symptoms, existing-wheel fix, and native FP4 limitations |

## Current validation

The final `0.27.1` release wheel was validated after installation from the
v2 build workspace. It contains native SM 7.5/8.6/8.9/12.0 code and the Rust,
FlashAttention, and Windows KV-offload payloads.

| Artifact | Size | SHA-256 |
|---|---:|---|
| `vllm-0.27.1-cp313-cp313-win_amd64.whl` | 239,025,534 bytes | `7c13ed44e94694478bdd4f5fcca23e2d66ba1e8fa9bccad9fddb8651d1b2447b` |

| Validation | Result |
|---|---|
| Qwen3.5-9B GPTQ OpenAI-compatible API on RTX 3090 | **3/3 requests passed** |
| Integrated Windows launcher | **HTTP 200** health and chat completion; 2.918 s request |
| Multi-TurboQuant GPU paths | **6/6 cache formats passed** write/decode |
| Prefix-cache metrics | **1,056 hits / 2,952 prompt tokens (35.77%)** |
| CPU LRU restore | 1,056 / 1,452 cached tokens; exact output |
| Forced filesystem LRU restore | 1,056 / 1,452 cached tokens; exact output |
| Fresh-process persistent reuse | First request hit 1,056 cached tokens; exact output |
| Focused Windows source regressions | **80 passed, 1 expected skip, 0 failed** |
| Repository release contracts | **24 tests passed** |
| Wheel archive/payload/RECORD validation | **Passed** |

These are focused compatibility/correctness measurements from one machine and
model, not broad benchmark distributions or performance guarantees. The
filesystem test forced eviction from RAM before restoring from disk and then
confirmed reuse after a fresh engine start. Direct GGUF files are not supported
by the Windows launcher; use a Hugging Face-format model with compatible
weights.

**Post-release Blackwell confirmation:** the issue #16 reporter served
`unsloth/Qwen3.8-27B-NVFP4` on an RTX PRO 5000 Blackwell (48 GB, SM 12.0),
Windows 11 Pro, with compilation, CUDA graphs, and a successful chat request.
That test used the existing v0.27.1 wheel plus the
[Marlin setting and Python edit](Troubleshooting#blackwell-fp8-nvfp4).
It confirms the fallback for that configuration; native FP4 performance,
reference-model accuracy, and other Blackwell configurations remain unvalidated.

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
| **[v0.27.1-win-cu130 (latest)](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.27.1-win-cu130)** | 0.27.1 | 3.13 / 13.0 | Torch 2.13, Qwen3.5 GPU validation, v10 source patch, persistent KV tiers |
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
