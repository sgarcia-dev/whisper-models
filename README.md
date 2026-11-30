# whisper-models

Model files for the Whisper Android app. This is a temporary home for test builds.

## The file

`sherpa-onnx-nemo-parakeet-unified-en-0.6b-int8-streaming-2080ms.tar.bz2` (release `parakeet-unified-lite-2080ms-v1`).

It is an int8 ONNX export of NVIDIA Parakeet Unified English 0.6B (https://huggingface.co/nvidia/parakeet-unified-en-0.6b) at a 2080 ms streaming size (70/13/13 encoder frames, 1.04 s hop). It was made with the sherpa-onnx v2.0.3 exporter (with a new 2080 ms preset) and NeMo 3.0.0.

This file is modified from the original. The changes are the ONNX export and the int8 quantization.

- Size: 501,187,077 bytes
- SHA-256: `f7dd4574b11147d67e5c072e648d501b1c974af99e4001d0129a94d71ea0a897`

## Licence and attribution

Licensed by NVIDIA Corporation under the NVIDIA Open Model License.
Licence page: https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/

The full text is in `LICENSE`. The notice is in `NOTICE`.
