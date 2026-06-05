# VLM API Interface

Dreaming Visual Triage 使用 OpenAI-compatible chat completions 接口。

脚本接口：

```text
tools/vlm_triage_openai.py
```

环境变量：

```text
VLM_BASE_URL
VLM_API_KEY
VLM_MODEL
```

当前测试过的配置：

```text
VLM_BASE_URL=https://api.siliconflow.cn/v1
VLM_MODEL=Qwen/Qwen3.6-35B-A3B
```

API key 不应写入仓库。今天的 key 已经在对话里暴露，建议在服务商后台轮换。

## Output Contract

VLM 应只输出视觉复核结论，不做身份确认。

期望 JSON 字段：

```json
{
  "decision": "top1_plausible | top1_conflicted | uncertain | low_quality",
  "confidence": "low | medium | high",
  "visual_evidence": ["short visual reason"],
  "notes": "short explanation"
}
```

## Design Rule

VLM 只负责发现视觉属性冲突，例如衣服颜色、背包、姿态、遮挡、图像质量和明显外观差异。

它不应输出“同一个人”或“不同的人”这种身份判断，也不应直接修改数据库。
