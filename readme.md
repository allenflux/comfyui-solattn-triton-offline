# SolAttn triton

给单个模型启用基于 Triton 的 Sol-Attn 稀疏注意力。可用探测节点检查模型块，再指定需要保留稠密计算的层，比较不同设置下的速度与画面细节。

[节点索引](#catalog)　·　[打包说明](PACKAGING.md)　·　[许可协议](LICENSE)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["载入待测试模型"] --> B["探测注意力模块"] --> C["指定保留稠密计算的层"] --> D["固定种子比较耗时"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.0.4**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-solattn-triton-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Patch Sol-Attn**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Patch Sol-Attn](#node-1) | `SolAttnPatch` | 13 / 1 | `MODEL` |
| [Sol-Attn Block Probe](#node-2) | `SolAttnBlockProbe` | 1 / 0 | `MODEL` |

<a name="node-1"></a>

### Patch Sol-Attn

工作流标识 `SolAttnPatch`　·　菜单 `sol_attn`

```mermaid
flowchart LR
    N["Patch Sol-Attn"]
    A["model · MODEL<br/>tau · FLOAT<br/>start_percent · FLOAT<br/>end_percent · FLOAT<br/>另有 9 项"] -->|必填| N
    B["tau_profile · STRING"] -->|可选| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

<a name="node-2"></a>

### Sol-Attn Block Probe

工作流标识 `SolAttnBlockProbe`　·　菜单 `sol_attn`

```mermaid
flowchart LR
    N["Sol-Attn Block Probe"]
    A["model · MODEL"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="original"></a>

## 原版说明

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
