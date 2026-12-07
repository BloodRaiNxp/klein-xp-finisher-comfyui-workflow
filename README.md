# 🖤 FLUX.2 Klein 9B Workflow: Finisher (LoRA, Inpaint, Upscale)

Finishes pictures you already have, including ones made with other models or tools. Load a finished picture, optionally fix faces and hands with inpaint, then optionally upscale it 2x with a tiled detail pass and seam fix. Both steps are optional. If you bypass Inpaint, the upscale uses the original picture.

by BloodRaiNxp

![Finisher overview](images/preview_Klein_xp_finisher_large.png)

Closer look at the READ ME note:

![Finisher READ ME](images/preview_Klein_xp_finisher_readme.png)

🔗 𝗔𝗹𝘀𝗼 𝗮𝘃𝗮𝗶𝗹𝗮𝗯𝗹𝗲

- Simple beginner workflow (core nodes only): [FLUX.2 Klein 9B workflow](https://github.com/BloodRaiNxp/flux2-klein-comfyui-workflow) ([Civitai](https://civitai.com/models/3072136))
- 𝗞𝗹𝗲𝗶𝗻_𝘅𝗽 𝗔𝗱𝘃𝗮𝗻𝗰𝗲𝗱 — text to image, reference edit, hires fix, inpaint, and a 2x detail upscale in one graph, with a switch panel. [klein-xp-advanced-comfyui-workflow](https://github.com/BloodRaiNxp/klein-xp-advanced-comfyui-workflow) ([Civitai](https://civitai.com/models/3076663))

## 📦 What's inside

1. Model + 3 LoRA slots
2. Prompt
3. Load image + mask
4. Inpaint (optional) with soft paste-back
5. Detail upscale 2x (optional), tiled, with seam fix

## ⚙️ Requirements

Use a recent ComfyUI build with FLUX.2 nodes, plus one custom node pack (install with ComfyUI Manager, then restart):

- [ComfyUI_UltimateSDUpscale](https://github.com/ssitu/ComfyUI_UltimateSDUpscale) (Detail upscale)

Everything else is core ComfyUI.

Turn off Nodes 2.0 in ComfyUI Settings (search "Nodes 2.0") before you use this workflow. This graph has no rgthree nodes, so it matters less here, but it avoids odd display glitches.

### 📥 Models

#### 𝗟𝗶𝗴𝗵𝘁, 𝟭𝟮 𝗚𝗕 𝗰𝗮𝗿𝗱𝘀 (𝗱𝗲𝗳𝗮𝘂𝗹𝘁)

| Role | Filename | Folder | Download |
| --- | --- | --- | --- |
| Diffusion model | `flux-2-klein-base-9b-fp8.safetensors` (9.6 GB) | `models/diffusion_models` | [Hugging Face](https://huggingface.co/black-forest-labs/FLUX.2-klein-base-9b-fp8/resolve/main/flux-2-klein-base-9b-fp8.safetensors) |
| Text encoder | `qwen_3_8b_fp8mixed.safetensors` (8.7 GB) | `models/text_encoders` | [Hugging Face](https://huggingface.co/Comfy-Org/Flux-2-Klein-9B/resolve/main/split_files/text_encoders/qwen_3_8b_fp8mixed.safetensors) |
| VAE | `flux2-vae.safetensors` (0.3 GB) | `models/vae` | [Hugging Face](https://huggingface.co/Comfy-Org/Flux-2-Klein-9B/resolve/main/split_files/vae/flux2-vae.safetensors) |
| Upscale model | `4x-UltraSharp.pth` (67 MB) | `models/upscale_models` | [Hugging Face](https://huggingface.co/Kim2091/UltraSharp/resolve/main/4x-UltraSharp.pth) |
| LoRAs (optional) | your files | `models/loras` | your own files |

The diffusion model is on the Black Forest Labs page: log in to Hugging Face and accept the licence first. Klein 9B is non-commercial, read it before any commercial use.

In **Load Qwen3 8B**, the type must stay `flux2`.

#### 𝗛𝗲𝗮𝘃𝘆, 𝟮𝟰 𝗚𝗕 𝗰𝗮𝗿𝗱𝘀

Pick these in the loaders instead. The same LoRAs work on both.

| Role | Filename | Folder | Download |
| --- | --- | --- | --- |
| Diffusion model | `flux-2-klein-base-9b.safetensors` (18.2 GB) | `models/diffusion_models` | [Hugging Face](https://huggingface.co/black-forest-labs/FLUX.2-klein-base-9B/resolve/main/flux-2-klein-base-9b.safetensors) |
| Text encoder | `qwen_3_8b.safetensors` (16.4 GB) | `models/text_encoders` | [Hugging Face](https://huggingface.co/Comfy-Org/Flux-2-Klein-9B/resolve/main/split_files/text_encoders/qwen_3_8b.safetensors) |

## 🚀 How to load

1. Turn off Nodes 2.0 (see above).
2. Install ComfyUI_UltimateSDUpscale with ComfyUI Manager, then restart.
3. Download the files and check the loaders.
4. Open ComfyUI and drag `Klein_xp_finisher.json` onto the canvas, or use **Load**.
5. Load your picture in **Load Image**.
6. To fix something: right-click the picture > Open in MaskEditor. Set brush Opacity to 1 and Hardness to 1, paint the spot, then Save. Describe the picture (or the fix) in the prompt and press Ctrl+Enter.
7. To use a LoRA: pick the file in a slot, then press Ctrl+B to turn that slot on. Use the same LoRA and settings you used to make the picture.

### 🔘 Bypass vs mute

- Bypass a node with **Ctrl+B** (it turns purple).
- Do not use **Ctrl+M** (mute). Muting gives a "Missing connection" error.
- Turn a LoRA slot on only after you pick a real file in it.
- Whole group: right-click the group title and choose **Set Group Nodes to Always** (on) or **Bypass Group Nodes** (off). Never choose **Set Group Nodes to Never**.

### 🖌️ Inpaint tips

- Right-click the picture > Open in MaskEditor. Set brush Opacity to 1 and Hardness to 1, then paint and Save. A faint mask barely changes the spot.
- Denoise starts at 0.6 for faces, lips, and hands. Adding something new? Raise it to 0.9–1.0 and draw a bigger mask.
- Use the picture's original prompt and only change the part you are fixing.
- If the fixed spot looks too smooth or too glossy, try CFG 4. The default stays at 5.
- If the picture was made with a different model (or no LoRA), load the LoRA you made it with and describe the texture in the prompt (for example matte, grainy, brush texture). A quick touch-up in a photo editor is normal too.

## ⏱️ Rough timings

Measured on a 12 GB card. Your times will vary with hardware, size, and settings.

| Step | Rough time |
| --- | --- |
| Inpaint | about 10–15 seconds |
| Detail upscale, 1024 input (2048 out) | about 1.5 minutes (longer with seam fix on) |
| Detail upscale, 2048 input (4096 out) | several minutes |

## 📁 Files

- `Klein_xp_finisher.json` — the workflow
- `LICENSE` — CC BY 4.0 license

## 📜 License

This workflow is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You're free to use and share it, including commercially, as long as you credit **BloodRaiNxp** ([@BloodRaiNxp on X](https://x.com/BloodRaiNxp)).