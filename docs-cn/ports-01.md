# Wan Video Start End Frames · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Wan Video Sampler(SE)](#node-1) | `WanVideoSESampler` | 10 / 7 | `LATENT` |
| [Wan Video SEI Decode](#node-2) | `WanVideoSEDecode` | 9 / 0 | `IMAGE` |
| [WanVideo Model Loader(SE)](#node-3) | `WanVideoSEModelLoader` | 4 / 5 | `WANVIDEOMODEL` |
| [WanVideo SEI Clip Encode](#node-4) | `WanVideoSEImageClipEncode` | 7 / 7 | `WANVIDIMAGE_EMBEDS` |
| [WanVideo VAE Loader(SE)](#node-5) | `WanVideoSEVAELoader` | 1 / 1 | `WANVAE` |

<a name="node-1"></a>

### Wan Video Sampler(SE)

工作流标识 `WanVideoSESampler`　·　菜单 `WanVideoStartEndFrame`

![Wan Video Sampler(SE) · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 30.0 |
| 必填 | `force_offload` | `BOOLEAN` | 布尔值 |
| 必填 | `image_embeds` | `WANVIDIMAGE_EMBEDS` | — |
| 必填 | `model` | `WANVIDEOMODEL` | — |
| 必填 | `riflex_freq_index` | `INT` | 0 ～ 1000 |
| 必填 | `scheduler` | `COMBO` | 下拉选项 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `shift` | `FLOAT` | 0.0 ～ 1000.0 |
| 必填 | `steps` | `INT` | 整数 |
| 必填 | `text_embeds` | `WANVIDEOTEXTEMBEDS` | — |
| 可选 | `context_options` | `WANVIDCONTEXT` | — |
| 可选 | `denoise_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `feta_args` | `FETAARGS` | — |
| 可选 | `flowedit_args` | `FLOWEDITARGS` | — |
| 可选 | `samples` | `LATENT` | 潜空间样本 |
| 可选 | `slg_args` | `SLGARGS` | — |
| 可选 | `teacache_args` | `TEACACHEARGS` | — |
| 输出 1 | `samples` | `LATENT` | 潜空间样本 |

<a name="node-2"></a>

### Wan Video SEI Decode

工作流标识 `WanVideoSEDecode`　·　菜单 `WanVideoStartEndFrame`

![Wan Video SEI Decode · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `enable_vae_tiling` | `BOOLEAN` | 布尔值 |
| 必填 | `end` | `IMAGE` | 图像批次 |
| 必填 | `samples` | `LATENT` | 潜空间样本 |
| 必填 | `start` | `IMAGE` | 图像批次 |
| 必填 | `tile_stride_x` | `INT` | 32 ～ 2048 |
| 必填 | `tile_stride_y` | `INT` | 32 ～ 2048 |
| 必填 | `tile_x` | `INT` | 64 ～ 2048 |
| 必填 | `tile_y` | `INT` | 64 ～ 2048 |
| 必填 | `vae` | `WANVAE` | — |
| 输出 1 | `images` | `IMAGE` | 图像批次 |

<a name="node-3"></a>

### WanVideo Model Loader(SE)

工作流标识 `WanVideoSEModelLoader`　·　菜单 `WanVideoStartEndFrame`

![WanVideo Model Loader(SE) · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `base_precision` | `COMBO` | 下拉选项 |
| 必填 | `load_device` | `COMBO` | 下拉选项 |
| 必填 | `model` | `COMBO` | 下拉选项 |
| 必填 | `quantization` | `COMBO` | 下拉选项 |
| 可选 | `attention_mode` | `COMBO` | 下拉选项 |
| 可选 | `block_swap_args` | `BLOCKSWAPARGS` | — |
| 可选 | `compile_args` | `WANCOMPILEARGS` | — |
| 可选 | `lora` | `WANVIDLORA` | — |
| 可选 | `vram_management_args` | `VRAM_MANAGEMENTARGS` | — |
| 输出 1 | `model` | `WANVIDEOMODEL` | — |

<a name="node-4"></a>

### WanVideo SEI Clip Encode

工作流标识 `WanVideoSEImageClipEncode`　·　菜单 `WanVideoStartEndFrame`

![WanVideo SEI Clip Encode · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip_vision` | `CLIP_VISION` | — |
| 必填 | `end` | `IMAGE` | 图像批次 |
| 必填 | `generation_height` | `INT` | 64 ～ 29048 |
| 必填 | `generation_width` | `INT` | 64 ～ 2048 |
| 必填 | `num_frames` | `INT` | 1 ～ 10000 |
| 必填 | `start` | `IMAGE` | 图像批次 |
| 必填 | `vae` | `WANVAE` | — |
| 可选 | `adjust_resolution` | `BOOLEAN` | 布尔值 |
| 可选 | `clip_embed_strength` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `end_frame_weight` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `force_offload` | `BOOLEAN` | 布尔值 |
| 可选 | `latent_strength` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `noise_aug_strength` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `start_frame_weight` | `FLOAT` | 0.0 ～ 10.0 |
| 输出 1 | `image_embeds` | `WANVIDIMAGE_EMBEDS` | — |

<a name="node-5"></a>

### WanVideo VAE Loader(SE)

工作流标识 `WanVideoSEVAELoader`　·　菜单 `WanVideoStartEndFrame`

![WanVideo VAE Loader(SE) · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 可选 | `precision` | `COMBO` | `fp16` / `fp32` / `bf16` |
| 输出 1 | `vae` | `WANVAE` | — |

[返回节点索引](../README.md#catalog)
