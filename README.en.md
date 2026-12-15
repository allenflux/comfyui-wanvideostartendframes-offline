# Wan Video Start End Frames

[简体中文](README.md) · English

## About

Generate a Wan video transition between two images with separate nodes for model loading, endpoint encoding, sampling, and decoding.

**Features**

- Independent model quantization and VAE precision settings
- CLIP encoding for endpoint images and adjustable video length
- Tiled VAE encoding and decoding

<details>
<summary>Supported options for common parameters</summary>

- [WanVideo Model Loader(SE)](docs-en/ports-01.md#node-3) · `attention_mode`  
  `sdpa` · `flash_attn_2` · `flash_attn_3` · `sageattn` · `spargeattn` · `spargeattn_tune`
- [WanVideo Model Loader(SE)](docs-en/ports-01.md#node-3) · `base_precision`  
  `fp32` · `bf16` · `fp16` · `fp16_fast`
- [Wan Video Sampler(SE)](docs-en/ports-01.md#node-1) · `scheduler`  
  `unipc` · `dpm++` · `dpm++_sde` · `euler`

</details>

<a name="catalog"></a>

[Browse all 5 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Generate a transition between two images</summary>

Nodes · [WanVideo Model Loader(SE)](docs-en/ports-01.md#node-3) · [WanVideo SEI Clip Encode](docs-en/ports-01.md#node-4) · [Wan Video Sampler(SE)](docs-en/ports-01.md#node-1) · [Wan Video SEI Decode](docs-en/ports-01.md#node-2)

![Generate a transition between two images (Chinese diagram)](docs-cn/art/workflow.svg)

![WanVideo Model Loader(SE) wiring diagram](docs-cn/art/node-003.svg)

</details>

## ComfyUI workflow

Start with [WanVideo Model Loader(SE)](docs-en/ports-01.md#node-3).

1. Load the video model and VAE.
2. Encode the first and last images.
3. Sample the transition clip.
4. Decode and inspect both endpoints.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-wanvideostartendframes-offline@1.0.6 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `WanVideo SEI Clip Encode`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
