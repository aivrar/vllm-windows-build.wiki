# vllm-windows-build wiki

**Native Windows builds of [vLLM](https://github.com/vllm-project/vllm) with
CUDA, Triton, and KV-cache extensions. No WSL, Docker, or Linux VM required.**

The current release is
**[vLLM 0.26.0 for Windows](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.26.0-win-cu128)**.
It targets CPython 3.13, PyTorch 2.11.0+cu128, CUDA 12.8, and NVIDIA
SM 7.5/8.6/8.9/12.0 GPUs. The v0.26.0 release is published with both wheel
assets attached.

It includes:

- A pre-built `cp313-win_amd64` wheel, the historical Windows patchset, and a
  reproducible v0.26.0 build workflow.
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
| **[v0.26.0 release](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.26.0-win-cu128)** | Release wheel, hash, release notes, and downloads |
| [Install](Install) | Portable installer, manual wheel install, or source prerequisites |
| [Usage](Usage) | Python embedding, OpenAI HTTP server, and KV-offload options |
| [Windows KV Offload](Windows-KV-Offload) | Design, LMCache inspiration, evidence, limitations, and roadmap |
| [Multi-TurboQuant](Multi-TurboQuant) | All KV-cache compression methods and their trade-offs |
| [Benchmarks](Benchmarks) | Model loading, cache capacity, and throughput results |
| [Build from source](Build) | Compile the v0.26.0 source in the v2 workspace; historical patch notes included |
| [Architecture](Architecture) | Patch, wheel, launcher, and runtime structure |
| [Troubleshooting](Troubleshooting) | Common installation, build, model, and runtime errors |

## Current validation

The `0.26.0+cu128` release wheel was validated after installation from the
v2 build workspace. It contains native SM 7.5/8.6/8.9/12.0 code and the Rust,
FlashAttention, and Windows KV-offload payloads.

| Artifact | Size | SHA-256 |
|---|---:|---|
| `vllm-0.26.0+cu128-cp313-cp313-win_amd64.whl` | 389,473,142 bytes | `a9fd2e5752d885a03c28aaa25472b9cdbe8685b4d3ed1a7ce3999803f0179658` |

| Validation | Result |
|---|---|
| Direct Qwen3-14B AWQ HTTP smoke test on RTX 3090 | **HTTP 200** |
| Integrated launcher smoke test on RTX 3060 | **HTTP 200** with Turing profile |
| Qwen3.5-9B AWQ model load on RTX 2080 Ti | **Confirmed by issue #14 reporter**; inference response pending |
| Regression/release checks | **23 tests, 19 subtests passed** |
| Issue #14 launcher/verifier follow-up | **27 tests passed**; wheel contents, size, and SHA-256 revalidated |
| Low-level GPU transfer matrix (previous stable) | **24/24 passed** |
| CPU LRU and ARC | Each restored 1,440 of 1,451 prompt tokens with exact output |
| Forced filesystem LRU | 1.359 s cold, 1.017 s restore, exact output |
| Forced filesystem ARC | 1.365 s cold, 0.763 s restore, exact output |
| New-process persistent LRU reuse | 0.963 s, 1,440 cached tokens, exact output |
| Installed release-wheel persistent reuse | 0.806 s, 1,440 cached tokens, exact output |

These are focused compatibility/correctness measurements from one machine and
model, not broad benchmark distributions or performance guarantees. The
v0.25.1 filesystem tests forced the target prefix beyond the configured 256 MiB
RAM tier before restoring it. The exact Qwen3.5-9B GPTQ checkpoint still has a
Transformers/vLLM config-name mismatch. Direct GGUF files are not supported by
the Windows launcher; use a Hugging Face-format model with compatible weights.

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
| **[v0.26.0-win-cu128 (latest)](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.26.0-win-cu128)** | 0.26.0 | 3.13 / 12.8 | SM 7.5/8.6/8.9/12.0, Turing profile, current wheel |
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
