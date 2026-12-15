# SolAttn Triton

[简体中文](readme.md) · English

## About

Apply Triton sparse attention to a model and keep selected blocks dense. A probe identifies the blocks available for tuning.

**Features**

- Block profiling for sparse attention
- Full attention on selected blocks with `dense_blocks`
- Activation limits based on sampling progress and token count

<a name="catalog"></a>

[Browse all 2 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Test sparse attention on selected blocks</summary>

Nodes · [Sol-Attn Block Probe](#node-2) · [Patch Sol-Attn](#node-1)

![Test sparse attention on selected blocks (Chinese diagram)](docs-cn/art/workflow.svg)

![Sol-Attn Block Probe wiring diagram](docs-cn/art/node-002.svg)

</details>

## ComfyUI workflow

Start with [Sol-Attn Block Probe](#node-2).

1. Load the model under test.
2. Inspect its attention blocks.
3. Choose which blocks stay dense.
4. Compare runtimes with a fixed seed.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-solattn-triton-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Patch Sol-Attn`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>Patch Sol-Attn</summary>

Workflow ID `SolAttnPatch` · Menu `sol_attn`

![Patch Sol-Attn · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `tau` | `FLOAT` | 0.0 to 4.0 |
| Required | `start_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `min_tokens` | `INT` | 0 to 1048576 |
| Required | `int8_qk` | `BOOLEAN` | Boolean |
| Required | `sink_conditioning` | `COMBO` | Dropdown |
| Required | `morton` | `BOOLEAN` | Boolean |
| Required | `morton_curve` | `COMBO` | Dropdown |
| Required | `int8_pv` | `BOOLEAN` | Boolean |
| Required | `verbose` | `BOOLEAN` | Boolean |
| Required | `use_tma` | `BOOLEAN` | Boolean |
| Required | `dense_blocks` | `STRING` | Text |
| Optional | `tau_profile` | `STRING` | Connected input |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

</details>

<a name="node-2"></a>

<details>
<summary>Sol-Attn Block Probe</summary>

Workflow ID `SolAttnBlockProbe` · Menu `sol_attn`

![Sol-Attn Block Probe · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](readme.md#original)
