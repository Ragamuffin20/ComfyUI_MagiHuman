# Branch Notes

This branch contains compatibility and usability fixes for running `ComfyUI_MagiHuman` in a Windows ComfyUI portable setup without Triton or FlashAttention, plus support for the official sharded MagiHuman base checkpoint layout.

## Branch

`codex/magihuman-portable-fixes`

## What Changed

- Added support for official sharded MagiHuman base checkpoints stored as folders such as `davinci_magihuman_base\base`.
- Fixed multiple CPU/CUDA device-placement issues in the DiT path that caused repeated runtime crashes during inference.
- Added fallbacks for environments without Triton and without FlashAttention.
- Added a safer SDPA fallback for grouped-query attention.
- Fixed T5-Gemma loading in this portable environment so the clip/text encoder can load from local checkpoints.
- Fixed VAE compile behavior when Triton is unavailable.
- Added clearer error messages for common wiring mistakes, including feeding video latents into the audio decoder.
- Added a guard explaining that Turbo-VAE is decode-only in this workflow and cannot be used to encode an input image.
- Added support for the official MagiHuman base model folder in the model dropdown.

## How To Use

- For base generation, use `dit = davinci_magihuman_base\base`.
- For image-to-video, use the regular VAE:
  - `vae = wan2.2_vae.safetensors`
  - `turbo_vae = none`
- For audio decoding, keep:
  - `audio_vae = sd_audio.safetensors`
- For text encoding, use:
  - `clip = t5gemma-9b-9b-ul2-encoder-only-bf16.safetensors`
  - or `gguf = t5gemma-9b-9b-ul2-Q6_K.gguf`
- Turbo-VAE is available as:
  - `turbo_vae\checkpoint-340000.ckpt`
- Turbo-VAE should be treated as decode-only here. Do not use it for image-to-video input encoding.
- The optional SR model can still be loaded separately, but it is slower and was not the recommended path for this setup.

## Model Downloads

Official MagiHuman models:

- Base model and Turbo-VAE:
  - https://huggingface.co/GAIR/daVinci-MagiHuman

ComfyUI-oriented model pack used during this setup:

- Audio VAE, Wan VAE, T5-Gemma files, and SR checkpoint:
  - https://huggingface.co/smthem/daVinci-MagiHuman-custom-comfyUI

Files used in this setup:

- Base DIT:
  - `davinci_magihuman_base\base`
- Optional SR DIT:
  - `davinci_magihuman_1080p_sr_full.safetensors`
- Regular video VAE:
  - `wan2.2_vae.safetensors`
- Audio VAE:
  - `sd_audio.safetensors`
- Text encoder:
  - `t5gemma-9b-9b-ul2-encoder-only-bf16.safetensors`
- Optional text GGUF:
  - `t5gemma-9b-9b-ul2-Q6_K.gguf`
- Turbo-VAE:
  - `turbo_vae\checkpoint-340000.ckpt`

## Related Branches

Additional branches were created for nearby compatibility fixes:

- `ComfyUI-MagCache`
  - branch: `codex/comfyui-018-compat`
- `MagiCompiler`
  - branch: `codex/comfy-shim-loader`

## Credit

- Original ComfyUI node pack:
  - https://github.com/smthemex/ComfyUI_MagiHuman
- Official MagiHuman project and weights:
  - https://github.com/GAIR-NLP/daVinci-MagiHuman
  - https://huggingface.co/GAIR/daVinci-MagiHuman
- MagiCompiler:
  - https://github.com/SandAI-org/MagiCompiler
- Wan2.2:
  - https://github.com/Wan-Video/Wan2.2
- Turbo-VAED:
  - https://github.com/hustvl/Turbo-VAED

This branch is a compatibility fork for local use and testing. Upstream ownership, model ownership, and project credit remain with the original authors and maintainers.
