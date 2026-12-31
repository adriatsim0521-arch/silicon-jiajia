---
name: jiajia-ai-watchdog
description: AI 用量看门狗（硅基嘉嘉）。让用户的 Agent 探测本机日志，现场搭建零依赖查账看板，并按需写入防烧钱守则。用于「查 AI 账单」「搭 AI 监控看板」「排查高耗能会话」。
---

# jiajia-ai-watchdog

不发写死的黑盒脚本，由你自己的 Agent 按以下 3 步现场搭建。

## 1. 探测本机日志（只读，存在的才统计）
- **Claude Code**: `~/.claude/projects/**/*.jsonl`
- **Codex CLI**: `~/.codex/sessions/**/*.jsonl`、`~/.codex/archived_sessions/**/*.jsonl`
- **Antigravity / Gemini**: `~/.gemini/antigravity/brain/*/.system_generated/logs/transcript.jsonl`
- 如有其他自定义 `.jsonl` 或 API 余额，征得用户同意后接入（密钥仅从环境变量读取，严禁明文写入）。

## 2. 生成零依赖查账脚本与单文件 HTML 看板
用纯标准库 Python 生成采集脚本与单文件 `watchdog_board.html`，**必须遵守以下去重规则**（否则费用会翻倍虚高）：
- **Claude Code**：只读 `type=="assistant"` 且含 `message.usage` 的行，**按 `message.id` 去重**（只留最后一条，防流式和续聊重复计数）。
- **Codex CLI**：读 `event_msg` (`token_count`)，**按 `total_token_usage.total_tokens` 单调递增去重**，取 `last_token_usage`；`input_tokens` 减去 `cached_input_tokens` 为未命中缓存输入。
- **Antigravity / Gemini**：只统计 `source=="MODEL"` 且 `type=="PLANNER_RESPONSE"`。

看板需包含 4 块视图：**总览与模型费用估算**（注明按公开单价估算）、**缓存命中率**、**高耗能/长会话排行**（标出 >100 轮的会话抓出“账单刺客”）、**按项目目录汇总**。生成后立即跑通并让用户打开核对。

## 3. 安装「防烧钱守则」（用户同意后再写入全局配置）
征得同意后，追加到用户对应工具的全局规则文件（如 `~/.claude/CLAUDE.md`、`~/.codex/AGENTS.md`、`~/.gemini/GEMINI.md`），不覆盖原有内容：

1. **接活先报模型**：每次新任务第一句说明当前模型与定位（规划/执行/验收），纯执行活主动提醒降级或派给轻量模型/脚本。
2. **代码能干的不用模型**：统计、清洗、批量处理优先写本地脚本。
3. **长会话刹车**：单会话接近或超过 200 轮时提醒「上下文已膨胀，建议带核心结论开新会话」。
4. **大额先确认**：预计高消耗任务（批量并发、长循环）先报预估并征得同意。
