# Wan Video Start End Frames · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### WanVideoStartEndFrame

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Wan Video Sampler(SE)](ports-01.md#node-1) | `WanVideoSESampler` | 10 / 7 | `LATENT` |
| [Wan Video SEI Decode](ports-01.md#node-2) | `WanVideoSEDecode` | 9 / 0 | `IMAGE` |
| [WanVideo Model Loader(SE)](ports-01.md#node-3) | `WanVideoSEModelLoader` | 4 / 5 | `WANVIDEOMODEL` |
| [WanVideo SEI Clip Encode](ports-01.md#node-4) | `WanVideoSEImageClipEncode` | 7 / 7 | `WANVIDIMAGE_EMBEDS` |
| [WanVideo VAE Loader(SE)](ports-01.md#node-5) | `WanVideoSEVAELoader` | 1 / 1 | `WANVAE` |
