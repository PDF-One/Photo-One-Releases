# Photo One — releases

Installers, automatic-update packages and AI model files for Photo One (personal photo/video viewer and editor).
Source code is kept in a separate private repository.

## AI model files (release `models-2026.12.08`)
ONNX files converted by the Photo One project from the authors' official weights. Photo One checks every file by size and SHA-256 before use.

| File | Converted from | Licence |
|---|---|---|
| `nafnet_gopro_512.onnx` | NAFNet-GoPro-width64 (megvii-research/NAFNet, official Google Drive link in its README) | MIT — `LICENSE-NAFNet.txt` |
| `real_esrgan_general_x4v3.onnx` + `.data` | Real-ESRGAN general-x4v3 — unchanged copy of Qualcomm AI Hub v0.68.0 ONNX float export (`real_esrgan_general_x4v3-onnx-float.zip`), re-hosted as plain files | BSD-3-Clause — `LICENSE-Real-ESRGAN.txt` |
| `scunet_real_psnr_512.onnx` | `scunet_color_real_psnr.pth` (cszn/KAIR release v1.0, SCUNet) | Apache-2.0 — `LICENSE-SCUNet.txt` |

Conversion: PyTorch → ONNX opset 17, fixed input 1×3×512×512, RGB 0–1. No retraining or weight changes.
