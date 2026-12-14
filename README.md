<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="Wan Video Start End Frames · 在两张关键画面之间生成过渡视频"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a></p>

用两张关键画面定义 Wan 视频的起点和终点。按模型与 VAE 加载、首尾图像编码、采样、解码的顺序连接，生成两幅画面之间的过渡。

## 使用示例

![加载视频模型和解码器 → 编码起点与终点图像 → 采样生成过渡片段 → 解码检查首尾画面](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.6**　·　**5** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-wanvideostartendframes-offline@1.0.6 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Wan Video Sampler(SE)**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Wan Video Sampler(SE)](docs-cn/ports-01.md#node-1) | `WanVideoSESampler` | 10 / 7 | `LATENT` |
| [Wan Video SEI Decode](docs-cn/ports-01.md#node-2) | `WanVideoSEDecode` | 9 / 0 | `IMAGE` |
| [WanVideo Model Loader(SE)](docs-cn/ports-01.md#node-3) | `WanVideoSEModelLoader` | 4 / 5 | `WANVIDEOMODEL` |
| [WanVideo SEI Clip Encode](docs-cn/ports-01.md#node-4) | `WanVideoSEImageClipEncode` | 7 / 7 | `WANVIDIMAGE_EMBEDS` |
| [WanVideo VAE Loader(SE)](docs-cn/ports-01.md#node-5) | `WanVideoSEVAELoader` | 1 / 1 | `WANVAE` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
