# CN-MultiDialect-Minnan-ASR

基于 [ASLP-lab/CN-MultiDialect-ASR](https://github.com/ASLP-lab/CN-MultiDialect-ASR) 微调的台湾闽南语（台语）自动语音识别模型，输出无声调台罗拼音（Tâi-lô）。

## 模型简介

本模型在 `ASLP-lab/CN-MultiDialect-ASR`（Qwen3-ASR-1.7B 架构）基础上使用联合 LoRA 进行台湾闽南语适配，用于将台湾闽南语语音转写为以空格分隔的无声调台罗拼音文本，输出遵循 Qwen3-ASR 文本协议前缀 `language Minnan<asr_text>`。

### 主要规格

| 项目 | 说明 |
|---|---|
| 基座模型 | [ASLP-lab/CN-MultiDialect-ASR](https://github.com/ASLP-lab/CN-MultiDialect-ASR) (`Qwen3ASRForConditionalGeneration`) |
| 微调方式 | 联合 LoRA（文本侧 `r=16, alpha=32, dropout=0.05`；音频编码器顶层 4 层 `r=4, alpha=8`） |
| 输出格式 | 无声调台罗拼音（`language Minnan<asr_text>...`） |
| 单次输入上限 | 建议单段音频不超过 60 秒（16 kHz 单声道输入） |
| 开源协议 | [Apache-2.0](./LICENSE) |

## 仓库内容

| 路径 | 说明 |
|---|---|
| `adapter/adapter_config.json` | PEFT LoRA 适配器配置 |
| `adapter/run_identity.json` | 基座文件校验与依赖版本信息 |
| `adapter/WEIGHTS.md` | LoRA 权重文件大小与 SHA-256 校验说明 |
| `EVALUATION.md` | 评估对比摘要 |
| `metadata/comparison.json` | 完整验证集与公开测试集评估指标 |
| `release-manifest.json` | 完整发布产物（LoRA、合并模型、ONNX/GGUF）清单与 SHA-256 |
| `SHA256SUMS.txt` | 逐文件 SHA-256 完整性校验列表 |
| `NOTICE.md` | 上游模型与数据集署名说明 |
| `LICENSE` | Apache License 2.0 全文 |

## 模型文件与校验

由于二进制权重体积较大，Git 仓库仅存放配置、评估数据与校验清单。完整模型产物规格与校验值如下（下载后请使用 `SHA256SUMS.txt` 核对完整性）：

| 产物形态 | 关键文件 | 大小 | SHA-256 |
|---|---|---:|---|
| LoRA 适配器 | `adapter/adapter_model.safetensors` | 70.97 MB | `ef7def05f088a8d2fe6049db2855d25f8dc53fd9eea2ff65fb25aab018b8ba7e` |
| 完整合并模型 | `merged/model-00001-of-00003.safetensors` 等 3 个分片 | 约 7.59 GiB | 见 `SHA256SUMS.txt` |
| 轻量化推理包（ONNX + GGUF） | `CN-MultiDialect-Minnan-ASR_encoder_frontend.fp16.onnx` | 25.86 MiB | `0238f13cfc4a5fc4846701e48720c36067888a14bd0102702e717894b61b4d94` |
| 轻量化推理包（ONNX + GGUF） | `CN-MultiDialect-Minnan-ASR_encoder_backend.fp16.onnx` | 583.22 MiB | `fbf95a620011931ee640ee1f8705cbb68e988dce2a3b3aa3497e86cb60570355` |
| 轻量化推理包（ONNX + GGUF） | `CN-MultiDialect-Minnan-ASR_llm.f16.gguf` | 3.79 GiB | `af57e128dda6a479cf61cfe3db48b4cb4d0276bc4449a7c197c39ab549e90b18` |

Windows PowerShell 校验示例：

```powershell
Get-FileHash -Algorithm SHA256 .\adapter_model.safetensors
```

Linux / macOS 校验示例：

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

## 快速开始

### 1. 安装依赖

建议使用 Python 3.12 环境，兼容官方 [`qwen-asr`](https://github.com/QwenLM/Qwen3-ASR) 推理包：

```bash
pip install -U qwen-asr peft torch
```

### 2. 使用合并后的完整模型推理

调用 `transcribe` 时保持默认 `language=None`，由模型直接输出 `language Minnan<asr_text>...` 协议结果：

```python
import torch
from qwen_asr import Qwen3ASRModel

model = Qwen3ASRModel.from_pretrained(
    "./merged",
    dtype=torch.bfloat16,
    device_map="cuda:0",
    max_new_tokens=512,
)

results = model.transcribe(audio="path/to/audio.wav")
print(results[0].language)
print(results[0].text)
```

### 3. 在基座模型上加载 LoRA 适配器

先下载基座模型 [ASLP-lab/CN-MultiDialect-ASR](https://github.com/ASLP-lab/CN-MultiDialect-ASR)，再将 `adapter_model.safetensors` 与本仓库 `adapter/` 目录中的配置文件放在同一目录后加载并合并：

```python
import torch
from peft import PeftModel
from qwen_asr import Qwen3ASRModel

base_wrapper = Qwen3ASRModel.from_pretrained(
    "ASLP-lab/CN-MultiDialect-ASR",
    dtype=torch.bfloat16,
    device_map="cuda:0",
)
base_wrapper.model = PeftModel.from_pretrained(
    base_wrapper.model,
    "./adapter",
).merge_and_unload()

results = base_wrapper.transcribe(audio="path/to/audio.wav")
print(results[0].text)
```

## 评估指标

以下为模型在公开独立测试集与词典验证集上的实测结果（详细数据见 [EVALUATION.md](./EVALUATION.md) 与 [metadata/comparison.json](./metadata/comparison.json)）：

| 评估集 | 样本数 | 音节错误率 (SER) | 字符错误率 (CER) | 整句匹配率 | 格式错误 / 截断 |
|---|---:|---:|---:|---:|---:|
| Common Voice 27.0 `dev`（独立验证集） | 1,998 | 15.79% | 6.67% | 62.11% | 0% / 0% |
| Common Voice 27.0 `test`（独立测试集） | 1,863 | 23.40% | 10.92% | 47.93% | 0% / 0% |
| 词典词条与例句验证集 | 3,000 | 1.23% | 0.46% | 88.37% | 0% / 0% |

### 使用边界与局限性

- 当前版本适合研究、复现、评测及离线辅助转写，尚不属于通用生产级模型。
- 在自由朗读、复杂口音及歌声场景下，入声韵尾（尤其是 `-h`）仍有明显误识风险，关键标注任务建议配合人工核听。

## 数据来源与致谢

- 上游基座模型：[ASLP-lab/CN-MultiDialect-ASR](https://github.com/ASLP-lab/CN-MultiDialect-ASR)（Apache-2.0）
- 推理框架：[QwenLM/Qwen3-ASR](https://github.com/QwenLM/Qwen3-ASR)
- 公开语音数据集：[Common Voice Scripted Speech 27.0 - Taiwanese (Minnan)](https://mozilladatacollective.com/datasets/cmu5vcwh800aknq07gjqn07ao)（[CC0-1.0](https://spdx.org/licenses/CC0-1.0.html)）

使用本项目模型或衍生作品时，欢迎在文档或关于页面保留以下署名（此项为维护者倡议，不影响 CC0-1.0 数据集的法律授权范围）：

> CN-MultiDialect-Minnan-ASR；基于 ASLP-lab/CN-MultiDialect-ASR；使用 Common Voice Scripted Speech 27.0 - Taiwanese (Minnan)。

## 许可证

本仓库采用 [Apache License 2.0](./LICENSE) 开源许可。上游基座模型及外部数据集仍遵循各自的原始许可证，详见 [NOTICE.md](./NOTICE.md)。
