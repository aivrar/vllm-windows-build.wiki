# Testing Python 3.14 / CUDA 13.2

> **Launcher correction (2026-09-20, Python 3.14/cu132 only):** Download [the corrected launch.bat](https://github.com/aivrar/vllm-windows-build/releases/download/v0.29.0-win-cu132-py314-rc1/launch.bat) and replace `launch.bat` in your extracted installation directory. This also applies to fresh installs from the rc1 Source code ZIP. It fixes unnecessary installer reruns caused by Python 3.13 file checks. No wheel reinstall or rebuild is needed. It does not fix the separate TorchCodec/FFmpeg DLL popup.


This is a separate **vLLM 0.29.0 prerelease** for [issue #17](https://github.com/aivrar/vllm-windows-build/issues/17). Stable/Latest remains 0.27.1; the [Python 3.13/cu130 prerelease](Testing-v0.29.0) remains available.

Download **Source code (zip)** from [v0.29.0-win-cu132-py314-rc1](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.29.0-win-cu132-py314-rc1), extract into a **new directory**, and run `install.bat`, then `launch.bat`. Use this release's installer, not the one on `master` or the cu130 tag. No compilation is needed. Use a fresh filesystem KV-cache directory.

The installer supplies Python 3.14.2, Torch 2.13.0+cu132, torchvision 0.28.0+cu132, torchcodec 0.16.0+cu132, and Triton Windows 3.7.1.post27, with the tested dependency constraints.

**TorchAudio uses the CPU wheel** (2.11.0 from PyPI; runtime 2.11.0+cpu). No matching cu132 wheel was available. Import and CPU resampling passed; GPU audio processing and audio-model serving are not validated. vLLM inference uses CUDA.

The exact wheel passed real-model ordinary/streaming chat with compilation and CUDA graphs on RTX 3090, FP8 Marlin checks, all six local KV formats, and filesystem ARC restore across a fresh process (1,056 cached tokens with identical generated IDs). Local driver: 596.36. Windows features and the issue #16 fallback fixes are retained; native Blackwell FP4 is not added and Blackwell execution needs a tester. No speed improvement over cu130 is claimed.

Please report GPU and driver, model/revision, launch command, whether startup and generation succeed, and any traceback with credentials removed. Separate first compilation/import time from warmed performance.

[Exact wheel hash, build changes, validation and limitations](https://github.com/aivrar/vllm-windows-build/blob/v0.29.0-win-cu132-py314-rc1/docs/v0.29.0-cu132-py314.md).
