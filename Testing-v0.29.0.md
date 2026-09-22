# Testing the vLLM 0.29.0 Python 3.13 / CUDA 13.0 prerelease

For the Python 3.14 / CUDA 13.2 regular release, use its [separate installer and instructions](Testing-Python-3.14-CUDA-13.2). This page covers Python 3.13 / CUDA 13.0.

Download the **Source code (zip)** from [v0.29.0-win-cu130-rc1](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.29.0-win-cu130-rc1), extract it into a new directory and run `install.bat`. Use that tag's installer; `master` continues to install stable 0.27.1.

Version 0.27.1 remains Latest. This Python 3.13 prerelease updates upstream vLLM and includes the Marlin fallback fixes needed for issue #16's mixed NVFP4/FP8 checkpoint. Only the vLLM wheel was rebuilt; the Multi-TurboQuant 0.1.0 companion remains unchanged.

## What the Blackwell test establishes

The prerelease adds the missing FP8 LM-head partition metadata and checks which CUTLASS FP8 kernels were actually compiled. Windows automatically prefers Marlin when the required native implementation is unavailable. The old `VLLM_TEST_FORCE_FP8_MARLIN` workaround is not used in 0.29.0.

This does not add native Blackwell FP4 acceleration. Those SM120 specializations still face the Windows compiler limitation. Local RTX 3090 checks cannot establish execution on Blackwell.

## Tester checklist

1. Keep the working installation and use a separate directory for this prerelease.
2. Use the same model revision and launch settings as the successful baseline. Remove the old force-Marlin environment setting and initially leave linear backend selection automatic.
3. Confirm startup and a chat request, then compare warmed generation separately from cold compilation time.
4. Share the selected backend, driver and package versions, command line and result. Remove API keys from logs.

If using filesystem KV offload, use a fresh cache directory for this version. The maintained launcher also exposes `--linear-backend marlin` for an explicit selection if troubleshooting requires it.

The installed wheel passed native-payload validation, ordinary and streaming real-model chat with compilation/CUDA graphs on RTX 3090, the padded FP8 LM-head Marlin regression, and all six local cache-format write/decode checks. Exact hashes, cache-restoration results and scope are recorded in the [build record](https://github.com/aivrar/vllm-windows-build/blob/v0.29.0-win-cu130-rc1/docs/v0.29.0-build-candidate.md).
