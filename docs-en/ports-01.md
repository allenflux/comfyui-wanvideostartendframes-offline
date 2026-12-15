# Wan Video Start End Frames · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Wan Video Sampler(SE)](#node-1) | `WanVideoSESampler` | 10 / 7 | `LATENT` |
| [Wan Video SEI Decode](#node-2) | `WanVideoSEDecode` | 9 / 0 | `IMAGE` |
| [WanVideo Model Loader(SE)](#node-3) | `WanVideoSEModelLoader` | 4 / 5 | `WANVIDEOMODEL` |
| [WanVideo SEI Clip Encode](#node-4) | `WanVideoSEImageClipEncode` | 7 / 7 | `WANVIDIMAGE_EMBEDS` |
| [WanVideo VAE Loader(SE)](#node-5) | `WanVideoSEVAELoader` | 1 / 1 | `WANVAE` |

<a name="node-1"></a>

### Wan Video Sampler(SE)

Workflow ID `WanVideoSESampler` · Menu `WanVideoStartEndFrame`

![Wan Video Sampler(SE) · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `cfg` | `FLOAT` | 0.0 to 30.0 |
| Required | `force_offload` | `BOOLEAN` | Boolean |
| Required | `image_embeds` | `WANVIDIMAGE_EMBEDS` | — |
| Required | `model` | `WANVIDEOMODEL` | — |
| Required | `riflex_freq_index` | `INT` | 0 to 1000 |
| Required | `scheduler` | `COMBO` | Dropdown |
| Required | `seed` | `INT` | Integer |
| Required | `shift` | `FLOAT` | 0.0 to 1000.0 |
| Required | `steps` | `INT` | Integer |
| Required | `text_embeds` | `WANVIDEOTEXTEMBEDS` | — |
| Optional | `context_options` | `WANVIDCONTEXT` | — |
| Optional | `denoise_strength` | `FLOAT` | 0.0 to 1.0 |
| Optional | `feta_args` | `FETAARGS` | — |
| Optional | `flowedit_args` | `FLOWEDITARGS` | — |
| Optional | `samples` | `LATENT` | Latent samples |
| Optional | `slg_args` | `SLGARGS` | — |
| Optional | `teacache_args` | `TEACACHEARGS` | — |
| Output 1 | `samples` | `LATENT` | Latent samples |

<a name="node-2"></a>

### Wan Video SEI Decode

Workflow ID `WanVideoSEDecode` · Menu `WanVideoStartEndFrame`

![Wan Video SEI Decode · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `enable_vae_tiling` | `BOOLEAN` | Boolean |
| Required | `end` | `IMAGE` | Image batch |
| Required | `samples` | `LATENT` | Latent samples |
| Required | `start` | `IMAGE` | Image batch |
| Required | `tile_stride_x` | `INT` | 32 to 2048 |
| Required | `tile_stride_y` | `INT` | 32 to 2048 |
| Required | `tile_x` | `INT` | 64 to 2048 |
| Required | `tile_y` | `INT` | 64 to 2048 |
| Required | `vae` | `WANVAE` | — |
| Output 1 | `images` | `IMAGE` | Image batch |

<a name="node-3"></a>

### WanVideo Model Loader(SE)

Workflow ID `WanVideoSEModelLoader` · Menu `WanVideoStartEndFrame`

![WanVideo Model Loader(SE) · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `base_precision` | `COMBO` | Dropdown |
| Required | `load_device` | `COMBO` | Dropdown |
| Required | `model` | `COMBO` | Dropdown |
| Required | `quantization` | `COMBO` | Dropdown |
| Optional | `attention_mode` | `COMBO` | Dropdown |
| Optional | `block_swap_args` | `BLOCKSWAPARGS` | — |
| Optional | `compile_args` | `WANCOMPILEARGS` | — |
| Optional | `lora` | `WANVIDLORA` | — |
| Optional | `vram_management_args` | `VRAM_MANAGEMENTARGS` | — |
| Output 1 | `model` | `WANVIDEOMODEL` | — |

<a name="node-4"></a>

### WanVideo SEI Clip Encode

Workflow ID `WanVideoSEImageClipEncode` · Menu `WanVideoStartEndFrame`

![WanVideo SEI Clip Encode · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip_vision` | `CLIP_VISION` | — |
| Required | `end` | `IMAGE` | Image batch |
| Required | `generation_height` | `INT` | 64 to 29048 |
| Required | `generation_width` | `INT` | 64 to 2048 |
| Required | `num_frames` | `INT` | 1 to 10000 |
| Required | `start` | `IMAGE` | Image batch |
| Required | `vae` | `WANVAE` | — |
| Optional | `adjust_resolution` | `BOOLEAN` | Boolean |
| Optional | `clip_embed_strength` | `FLOAT` | 0.0 to 10.0 |
| Optional | `end_frame_weight` | `FLOAT` | 0.0 to 10.0 |
| Optional | `force_offload` | `BOOLEAN` | Boolean |
| Optional | `latent_strength` | `FLOAT` | 0.0 to 10.0 |
| Optional | `noise_aug_strength` | `FLOAT` | 0.0 to 10.0 |
| Optional | `start_frame_weight` | `FLOAT` | 0.0 to 10.0 |
| Output 1 | `image_embeds` | `WANVIDIMAGE_EMBEDS` | — |

<a name="node-5"></a>

### WanVideo VAE Loader(SE)

Workflow ID `WanVideoSEVAELoader` · Menu `WanVideoStartEndFrame`

![WanVideo VAE Loader(SE) · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model_name` | `COMBO` | Dropdown |
| Optional | `precision` | `COMBO` | `fp16` / `fp32` / `bf16` |
| Output 1 | `vae` | `WANVAE` | — |

[Node index](nodes.md)
