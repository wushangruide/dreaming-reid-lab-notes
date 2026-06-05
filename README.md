# Dreaming ReID Lab Notes

这是一个用于记录 **Dreaming for ReID** 研究过程的实验日记仓库。

目标不是保存完整代码、模型权重或数据集，而是每天把关键实验、设计判断、结果和下一步计划沉淀下来。README 会保留最新进展，详细日记放在 `diaries/`。

## 今日记录：2026-06-05

今天完成了第一版可运行的 Dreaming baseline 探索，核心方向从“直接修复 ReID 结果”收敛为更保守、更可验证的：

> Dreaming Visual Triage：系统空闲时，用独立的视觉语言模型复核 ReID 的高风险结果，先发现可疑样本，而不是直接改数据库。

### 1. Torchreid 与 Market1501 基线

本地已安装并验证 Torchreid：

```text
Torchreid path: C:\codex\dreaming\deep-person-reid
Virtual env:    C:\codex\dreaming\.venv
PyTorch:        torch 2.12.0+cu126
GPU:            NVIDIA GeForce RTX 4090 Laptop GPU
Dataset:        Market1501
```

Market1501 可以被 Torchreid 正常加载：

```text
train    | 751 ids | 12936 images | 6 cameras
query    | 750 ids | 3368 images  | 6 cameras
gallery  | 751 ids | 15913 images | 6 cameras
```

两组 OSNet baseline：

```text
ImageNet pretrained OSNet:
mAP 4.0%, Rank-1 13.6%, Rank-5 25.7%, Rank-10 33.0%, Rank-20 40.3%

Market1501 ReID pretrained OSNet:
mAP 82.6%, Rank-1 94.4%, Rank-5 97.8%, Rank-10 98.6%, Rank-20 99.2%
```

### 2. Result-Memory Dreaming

Torchreid 本身没有在线数据库或 identity memory。它主要是 dataset、dataloader、feature tensor 和 query-gallery evaluation。

因此第一版 Dreaming memory 先做一件最小可验证的事：

> 把 ReID 评估过程中原本会被丢弃的 query ranking 结果保存下来，形成 Result Memory。

新增脚本：

```text
tools/dreaming_result_memory.py
tools/dreaming_report.py
```

强 ReID baseline 的自洽结果：

```text
num_queries: 3368
rank1_correct: 3180
rank1_wrong: 188
3180 + 188 = 3368
```

错误类型：

```text
near_miss_top5:    115
recoverable_top10: 26
recoverable_top20: 21
hard_failure:      26
```

Insight：

- 188 个 rank-1 错误中，162 个正确身份仍在 top-20 内。
- 115 个错误的正确身份在 top-5 内。
- 59 个错误的正确身份就在 rank-2。
- 这说明强 ReID 模型的大量错误不是彻底失败，而是排序或视觉混淆问题。
- 但仅靠 top-k 统计或 similarity voting 不能作为真正 repair，因为它没有引入新的证据，只是在重复利用 ReID 模型自己的相似度。

### 3. VLM Dreaming Visual Triage

我们放弃“文字统计直接修复”的方向，改为让 VLM 介入做视觉语义复核。

VLM 的角色不是判断“是不是同一个人”，而是判断：

```text
query 和 rank-1 candidate 是否存在明显视觉属性冲突？
```

新增脚本：

```text
tools/vlm_triage_cases.py
tools/vlm_triage_openai.py
tools/vlm_triage_report.py
```

采样设置：

```text
100 cases total
50 rank-1 wrong
50 rank-1 correct
```

使用过的 VLM 后端：

```text
Provider: SiliconFlow
Model:    Qwen/Qwen3.6-35B-A3B
```

VLM triage 结果：

```text
top1_plausible:   79
top1_conflicted:  21

conflict_precision:        85.71%
conflict_recall_on_wrong:  36.00%
false_conflict_rate:        6.00%
uncertain_rate:             0.00%
```

Insight：

- VLM 不适合直接做身份修复。
- VLM 适合作为保守的可疑结果发现器。
- 当 VLM 标记 `top1_conflicted` 时，多数确实是 ReID rank-1 错误。
- 当前召回不高，但误伤较低，适合进入人工复核、低置信标记或 conservative repair suggestion。
- Dreaming 的核心价值应来自独立证据通道，而不是 ReID similarity 的二次统计。

## 下一步 To-Do

1. 人工查看 `top1_conflicted` 的典型成功案例和误伤案例。
2. 优化 VLM prompt，让模型更愿意输出 `uncertain`，并避免身份判断措辞。
3. 将 VLM triage 从 100 个样本扩展到全部 188 个 rank-1 错误，并加入更多正确样本测试误伤。
4. 设计 Conservative Repair Suggestion：只生成建议，不直接修改数据库。
5. 建立 Dreaming Memory：保存 suspicious cases、confusion pairs、background/junk gallery pid `0`。
6. 轮换已经暴露过的 API key，后续只通过环境变量使用。

## 仓库结构

```text
README.md                  # 最新研究记录和核心结论
diaries/                   # 每日完整日记
experiments/               # 实验索引与结果摘要
docs/                      # 接口、设计和方法说明
```

## 原则

本项目遵循 Karpathy-style coding guideline：

- 先明确假设，再实现。
- 只做最小可验证改动。
- 不把统计启发式包装成可靠修复。
- 每一步都要能被实验结果验证。
