# Wan Video Start End Frames

简体中文 · [English](README.en.md)

## 简介

用两张关键画面定义 Wan 视频的起点和终点。

**主要功能**

- 独立配置模型量化方式和 VAE 精度
- 首尾图像支持 CLIP 编码，可指定生成帧数
- 支持分块处理 VAE 编解码任务

<details>
<summary>常用参数的可选值</summary>

- [WanVideo Model Loader(SE)](docs-cn/ports-01.md#node-3) · `attention_mode`  
  `sdpa` · `flash_attn_2` · `flash_attn_3` · `sageattn` · `spargeattn` · `spargeattn_tune`
- [WanVideo Model Loader(SE)](docs-cn/ports-01.md#node-3) · `base_precision`  
  `fp32` · `bf16` · `fp16` · `fp16_fast`
- [Wan Video Sampler(SE)](docs-cn/ports-01.md#node-1) · `scheduler`  
  `unipc` · `dpm++` · `dpm++_sde` · `euler`

</details>

<a name="catalog"></a>

[查看全部 5 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>在两张图片之间生成过渡</summary>

相关节点　[WanVideo Model Loader(SE)](docs-cn/ports-01.md#node-3) · [WanVideo SEI Clip Encode](docs-cn/ports-01.md#node-4) · [Wan Video Sampler(SE)](docs-cn/ports-01.md#node-1) · [Wan Video SEI Decode](docs-cn/ports-01.md#node-2)

![在两张图片之间生成过渡](docs-cn/art/workflow.svg)

![WanVideo Model Loader(SE) 接线图](docs-cn/art/node-003.svg)

</details>

## ComfyUI 工作流

在画布上添加 [WanVideo Model Loader(SE)](docs-cn/ports-01.md#node-3)。

载入视频模型和解码器，将两张图片编码为起止画面条件。先生成一段较短的过渡，检查首尾画面的构图与色彩，再调整中间帧数。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-wanvideostartendframes-offline@1.0.6 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `WanVideo SEI Clip Encode`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-wanvideostartendframes-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-WanVideoStartEndFrames](https://github.com/raindrop313/ComfyUI-WanVideoStartEndFrames) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`14` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `1` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
