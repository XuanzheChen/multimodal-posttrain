# AGENTS.md

本文件规定在本仓库（`multimodal-posttrain`）中协作时的目录约定与工作规范。

## 目录与产出约定

- **`runs/`（运行产物）**
  - 所有运行产物（评测与实验输出的 `.jsonl`、日志、预览图、中间结果等）统一放入 `runs/` 目录。
  - 不要将运行产物写入仓库根目录或源码目录。
- **`write4me/`（写给用户看的文档）**
  - 所有面向用户阅读的分析、汇报、复盘、解读和可视化内容，统一写入 `write4me/` 目录。
  - **命名格式严格为 `YYYYMMDD-{title}.html`**（例如 `20261228-diagnostic-summary.html`）。
  - `{title}` 使用简短、清晰、不含空格的标题（推荐英文小写连字符或中文短名）。
  - 与仓库内已有的 `results/` 区分：`results/` 是仓库中已有的 Markdown 基线记录，而专门写给用户看的内容一律放在 `write4me/`。
- **`temp/`（临时脚本）**
  - 所有临时性的脚本——包括诊断脚本、暂时绕行（workaround）脚本、探针式（probe）脚本等——统一放入 `temp/` 目录。
  - 不要将临时脚本混入 `scripts/`、`active_vision/` 或仓库根目录。
  - 若某个临时脚本需要长期复用或纳入正式流程，应先清理整理后再迁入 `scripts/` 或 `active_vision/`。

## Colab GPU 使用规范

- **默认 GPU**：若用户没有明确指定 GPU 型号，默认连接 **L4**。
- **连接后汇报**：每次通过 Colab 连上 GPU 后，必须向用户汇报所连接的 **GPU 类型、显存（VRAM）等信息**（如通过 `nvidia-smi`）。
- **执行完主动断连**：每次任务执行结束后（无论成功、失败或异常退出），都必须主动断开并释放 Colab 会话，避免空耗计算资源。
- **断连后汇报剩余算力**：每次断连完成后，必须查询（如 `colab usage`）并向用户汇报**剩余多少小时的计算资源**。
- 注：仓库内现有 `scripts/run_colab.py` 与 `scripts/run_diagnostic_colab.py` 目前仍硬编码 `--gpu T4`，且未自动打印断连后的剩余算力；实际调用或后续改造脚本时需遵循上述规范。

## 项目概览

- 研究目标：用 `crop_and_zoom` 研究小型视觉语言模型能否按需查看高清图像细节。
- 当前主干：已完成 V* Bench T4 基线，选定 **Qwen3-VL-4B-Instruct** 作为后训练主干。
- 工具协议：`<tool_call>{"name":"crop_and_zoom","arguments":{"bbox_2d":[x1,y1,x2,y2]}}</tool_call>`，坐标均以原图为基准，左上 `(0,0)`，右下 `(1000,1000)`。

## 仓库结构

| 路径 | 用途 |
| --- | --- |
| `active_vision/` | 核心源码（工具执行、episode、诊断数据构建与评测、Qwen/V* 适配） |
| `scripts/` | 正式可复用的运行脚本（如 `run_colab.py`、`run_diagnostic_colab.py`） |
| `tests/` | 本地单元测试（`unittest`） |
| `docs/` | 项目设计说明（如 `docs/zoom-diagnostics.md`） |
| `results/` | 仓库内已有的 Markdown 基线实验结果 |
| `data/diagnostic_v1/` | 本地生成的诊断集数据（已忽略） |
| `runs/` | 运行产物输出目录（已忽略） |
| `write4me/` | 面向用户的 HTML 文档目录，格式 `YYYYMMDD-{title}.html`（已忽略） |
| `temp/` | 临时诊断、绕行、探针脚本目录（按需创建，勿提交临时文件） |

## 常用命令

```powershell
# 运行本地单元测试（需要 Pillow）
python -m unittest discover -s tests -v

# 通过 Colab CLI 评测 V* Bench（产物写入 runs/）
python scripts/run_colab.py --output runs/vstar-t4-smoke-nf4.jsonl --per-category 1
python scripts/run_colab.py --output runs/vstar-t4-full-nf4.jsonl

# 离线复核评分（无需 GPU）
python -m active_vision.vstar --rescore runs/vstar-t4-full-nf4.jsonl
```

诊断集构建与详情见 `README.md` 和 `docs/zoom-diagnostics.md`。

## 注意事项

- `.gitignore` 当前已忽略 `__pycache__/`、`.venv/`、`/runs/`、`/data/diagnostic_v1/`、`/write4me/`；`temp/` 中的临时脚本也不应提交到 Git。
- 每次评测运行写入新的 `runs/*.jsonl` 文件，避免覆盖历史产物。
