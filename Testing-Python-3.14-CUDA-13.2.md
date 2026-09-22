# Python 3.14 / CUDA 13.2 release

[vLLM 0.29.0 for Python 3.14 / CUDA 13.2](https://github.com/aivrar/vllm-windows-build/releases/tag/v0.29.0-win-cu132-py314) is a regular release alongside the 0.27.1 Latest release and the Python 3.13 / CUDA 13.0 prerelease. It addresses [issue #17](https://github.com/aivrar/vllm-windows-build/issues/17).

Download **Source code (zip)** from the release page, extract it to a new directory, then run `install.bat` and `launch.bat`. The final source ZIP includes the corrected Python 3.14 launcher. It installs Python 3.14.2, Torch 2.13.0+cu132, torchvision 0.28.0+cu132, torchcodec 0.16.0+cu132, Triton Windows 3.7.1.post27, and the existing vLLM and Multi-TurboQuant wheels. No compilation is needed.

The exact wheel passed real Qwen3.5-9B GPTQ chat, compilation and CUDA graphs on an RTX 3090; FP8 Marlin checks; six local KV formats; and persistent filesystem ARC cache restore. An [RTX 5090 tester](https://github.com/aivrar/vllm-windows-build/issues/17#issuecomment-5774839645) served a Qwen3.8-27B INT4 checkpoint with FP8 KV cache and one-token MTP at 131,072 configured context. A request with 127,987 input tokens returned the correct hidden label. The earlier long request without MTP also worked. Those requests show this model can process long input; they do not establish a speed advantage.

**Limitations:** TorchAudio is the CPU wheel. GPU audio processing and audio-model serving were not validated. Native Blackwell FP4 is not included; the RTX 5090 result used INT4 via Marlin. TorchCodec video input needs compatible shared FFmpeg libraries available to the process; see [Troubleshooting](Troubleshooting). Existing `rc1` users need the [corrected launcher asset](https://github.com/aivrar/vllm-windows-build/releases/download/v0.29.0-win-cu132-py314-rc1/launch.bat), while fresh final-release installs already include it.

[Exact wheel hash, build changes, validation and limitations](https://github.com/aivrar/vllm-windows-build/blob/v0.29.0-win-cu132-py314/docs/v0.29.0-cu132-py314.md).
