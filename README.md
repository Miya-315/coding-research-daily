# 长程 Coding 前沿日报（coding-research-daily）

一个「AI 自动研究情报系统」：每天定时检索长程 coding 方向的最新论文、博客和模型发版动态，生成结构化日报并展示在网页卡片上。

## 系统组成

```
┌────────────┐   每天 9:00    ┌──────────────┐   artifact   ┌────────────┐
│  定时任务   │ ─────────────▶ │  后台研究代理  │ ───────────▶ │  网页卡片   │
│ (cron 9:00)│                │ (联网检索+筛选)│  (Binding)   │ (看板/嵌入) │
└────────────┘                └──────┬───────┘              └────────────┘
                                     │ 同时归档
                                     ▼
                              briefing/YYYY-MM-DD.md
```

每期日报包含三个板块：

1. **前沿精选（3 条）**——长程 coding agent / SWE 类任务 / program benchmark / 代码 LLM 的 data 与 RL，优先前沿 AI 实验室（OpenAI、Anthropic、DeepMind、DeepSeek、Kimi、Qwen 等）官方出品
2. **基础必读（2 篇）**——DeepSeek / Kimi / GLM / Qwen 等经典 tech report 与奠基性工作，按学习路径循序渐进推送，自动查重不重复
3. **新发版模型追踪**——国内外知名实验室新模型发版时，总结版本亮点与主要发力方向

## 目录结构

```
├── widget/index.html        # 日报网页卡片（三板块标签页 + 折叠展开）
├── automation/prompt.md     # 定时任务完整 prompt（可直接复用）
├── briefing/                # 2026-11-14 至今的全部日报归档
└── LICENSE                  # MIT
```

## 如何在自己的 Kimi Work 上部署

1. 把 `briefing/` 放到你的工作区（用于基础必读查重）
2. 新建一个定时任务（每天早上，例如 9:00），执行代理的 prompt 直接用 [`automation/prompt.md`](automation/prompt.md) 的内容，结果类型选 artifact
3. 新建一个网页小组件，把 [`widget/index.html`](widget/index.html) 作为页面，slot `main` 绑定第 2 步的任务输出
4. （可选）把卡片放到看板上

卡片设计要点：

- 三板块标签页切换，条目点击展开摘要与原文链接
- 链接点击走宿主 `DaimonCanvas.openLink`——小组件跑在沙箱 iframe 里，普通 `<a target="_blank">` 会被拦截
- 深浅色主题自适应，跟随系统

## 设计经验（踩过的坑）

- **RL 选题的精力分配**：数据（含 verifier/reward 信号）> infra > 算法 > 架构。日报选题按这个权重排序
- **前沿优先实验室官方工作**：散篇 arXiv 噪声大，tech report 和官方博客的信息密度高得多
- **宁缺毋滥**：每个板块允许留空，不硬凑——「本期无新发版模型」比错误信息好
- **归档即查重**：基础必读系列靠翻 `briefing/` 历史归档避免重复推送，形成连续学习路径

## 免责声明

日报内容完全由 AI 代理自动检索和生成，链接与摘要可能存在错误，重要信息请核对原文。归档内容仅代表生成当日的检索结果。
