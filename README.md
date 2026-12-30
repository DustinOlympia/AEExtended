---
tags:
- after-effects
- premiere-pro
- adobe-extension
- comfyui
- rotoscoping
- sam3
- frame-interpolation
- speech-to-text
- auto-captions
- generative-fill
- inpainting
- outpainting
- video-editing
- windows
---

# AE Extended: SAM 3.1 Roto, RTX Interpolation and AI Tools for After Effects

AE Extended is an Adobe extension for After Effects and Premiere Pro, with local AI tools powered by ComfyUI.

**Stop tracing frame by frame.** AI Roto powered by SAM 3.1 cuts out your subject right on your own GPU, in After Effects or Premiere Pro. Built-in speech to text turns your audio into styled captions, and layer presets let you save a layer once and paste it into any later project, styles included.

## Features
- **Roto with SAM 3.1** in After Effects and Premiere Pro
- **Speech to text** auto captions, with caption styles and text FX
- **Layer presets** that save layers with their styles and paste them later, similar to Nothi Toolkit
- **NVIDIA RTX frame interpolation** through ComfyUI
- **Topaz** tools
- **Wan Outpaint**
- **Gen Fill** (coming soon)
- **Pitch shifter and time remap** for After Effects, using Rubber Band
- **Premiere Script Runner**

## Requirements
- Windows
- Adobe After Effects or Premiere Pro
- NVIDIA GPU

## Download
Download `AE-Extended-v1.1.zip` (16.9 GB) from the **Files** tab and extract it.

## Install
1. Right-click `Install.bat` and choose **Run as administrator**.
2. When it finishes, run `C:\AEExtended\ComfyUI_windows_portable\run_nvidia_gpu.bat` and keep that window open while you use AE Extended.

## What Install.bat does
1. Moves the AEExtended folder to `C:\AEExtended`.
2. Moves the extension to `C:\Program Files (x86)\Common Files\Adobe\CEP\extensions\AE Extended`.
3. Looks for AI models. Models already in ComfyUI are kept, and any found in the package folder are moved into ComfyUI.
4. Offers to download missing models from huggingface.co: Roto (1.6 GB), Gen Fill + Outpaint (26.1 GB) or both (27.7 GB). Type the number for your choice and press Enter, or type 0 to skip.
5. Installs the ComfyUI nodes (runs `Install-Nodes.ps1`).

The folders are moved, not copied, so they will no longer be in the folder you extracted.
