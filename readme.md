# SolAttn Triton

简体中文 · [English](README.en.md)

## 简介

给单个模型启用基于 Triton 的 Sol-Attn 稀疏注意力。

**主要功能**

- 通过探测模型层生成稀疏注意力配置
- 用 `dense_blocks` 指定保留完整注意力的层
- 按采样进度和最小词元数限定优化范围

<a name="catalog"></a>

[查看全部 2 个节点及接线图](#ports)

## 示例

<details>
<summary>按模型层测试稀疏注意力</summary>

相关节点　[Sol-Attn Block Probe](#node-2) · [Patch Sol-Attn](#node-1)

![按模型层测试稀疏注意力](docs-cn/art/workflow.svg)

![Sol-Attn Block Probe 接线图](docs-cn/art/node-002.svg)

</details>

## ComfyUI 工作流

在画布上添加 [Sol-Attn Block Probe](#node-2)。

先探测模型中的注意力模块，再指定哪些层保留稠密计算。用同一组提示词和种子重复采样，比较稀疏计算对耗时与画面细节的影响。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-solattn-triton-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Patch Sol-Attn`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>Patch Sol-Attn</summary>

工作流标识 `SolAttnPatch`　·　菜单 `sol_attn`

![Patch Sol-Attn · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `tau` | `FLOAT` | 0.0 ～ 4.0 |
| 必填 | `start_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `min_tokens` | `INT` | 0 ～ 1048576 |
| 必填 | `int8_qk` | `BOOLEAN` | 布尔值 |
| 必填 | `sink_conditioning` | `COMBO` | 下拉选项 |
| 必填 | `morton` | `BOOLEAN` | 布尔值 |
| 必填 | `morton_curve` | `COMBO` | 下拉选项 |
| 必填 | `int8_pv` | `BOOLEAN` | 布尔值 |
| 必填 | `verbose` | `BOOLEAN` | 布尔值 |
| 必填 | `use_tma` | `BOOLEAN` | 布尔值 |
| 必填 | `dense_blocks` | `STRING` | 文本 |
| 可选 | `tau_profile` | `STRING` | 接线输入 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

</details>

<a name="node-2"></a>

<details>
<summary>Sol-Attn Block Probe</summary>

工作流标识 `SolAttnBlockProbe`　·　菜单 `sol_attn`

![Sol-Attn Block Probe · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-solattn-triton-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-SolAttn_triton](https://github.com/kijai/ComfyUI-SolAttn_triton.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
