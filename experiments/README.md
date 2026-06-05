# Experiments

## 2026-06-05

主题：Dreaming for ReID 第一版 baseline。

### Baselines

```text
ImageNet pretrained OSNet:
mAP 4.0%, Rank-1 13.6%

Market1501 ReID pretrained OSNet:
mAP 82.6%, Rank-1 94.4%
```

### Result Memory

```text
queries: 3368
rank1_correct: 3180
rank1_wrong: 188
```

错误结构：

```text
near_miss_top5: 115
recoverable_top10: 26
recoverable_top20: 21
hard_failure: 26
```

### VLM Visual Triage

```text
sampled cases: 100
wrong cases: 50
correct cases: 50

top1_conflicted: 21
top1_plausible: 79
```

```text
conflict_precision: 85.71%
conflict_recall_on_wrong: 36.00%
false_conflict_rate_on_correct: 6.00%
```

### Main Insight

VLM triage is useful as a conservative suspicious-case detector, not as a direct identity repair mechanism.
