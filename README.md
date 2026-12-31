# 数字人 AI 视频与直播手册助手 · Skill 包

<a id="top"></a>

![封面：数字人视频 与直播手册 — Digital Human Video & Livestream Handbook](assets/cover.png)

> **中文** · 数字人 AI 视频与直播手册：13 章、206 张对照表、160 段模板，选型、克隆、TTS、六条生产线、直播与合规，可离线
>
> **English** · Digital-human video and livestreaming handbook: 13 chapters, 206 tables, 160 templates — selection, cloning, TTS, 6 production lines, livestreaming, compliance, offline

**Start here / 从这里开始** · [⚡ Quickstart / 30 秒上手](#quickstart) · [English](#english) · [Download ZIP / 下载](https://github.com/xiaciyiding24/digital-human-handbook/releases/latest/download/digital-human-handbook.zip) · [All 30 Skills / 全部合集](https://github.com/xiaciyiding24/xiaciyiding24)

**中文** · [English](#english)

---

<!-- quickstart:start -->
## ⚡ 30 秒上手 · 30-second quickstart

**1. 让 Agent 自己装（推荐）**：把本仓库链接发给支持 `SKILL.md` 的 Agent（Claude Code / Codex / WorkBuddy 等），直接说：

> 帮我安装这个 Skill：https://github.com/xiaciyiding24/digital-human-handbook。阅读 SKILL.md 后，用数字人手册助手，帮我选择数字人技术路线，并列出开始制作前的检查清单。

**Let your Agent install it (English)**: send this repo URL to a `SKILL.md`-compatible Agent and say:

> Install this skill: https://github.com/xiaciyiding24/digital-human-handbook. Read SKILL.md and help me with my first task.

**2. 下载 ZIP / Download ZIP**

[![Download ZIP](https://img.shields.io/badge/Download_ZIP-2ea44f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/xiaciyiding24/digital-human-handbook/releases/latest/download/digital-human-handbook.zip) [![All 30 Skills](https://img.shields.io/badge/All_30_Skills-0969da?style=for-the-badge&logo=github&logoColor=white)](https://github.com/xiaciyiding24/xiaciyiding24)

⭐ [喜欢就点个 Star / Star this repo](https://github.com/xiaciyiding24/digital-human-handbook/stargazers) — 你的 Star 会帮助更多人发现这个 Skill。/ Your star helps more people discover it.

解压后，把仓库根目录（`SKILL.md` 所在处）放进 Agent 的 Skills 目录；也可以从命令行安装：

```bash
# 一条命令安装（推荐，自动识别 SKILL.md）/ one-command install via skills CLI
npx skills@latest add xiaciyiding24/digital-human-handbook
# 或者 / or clone the repo
git clone https://github.com/xiaciyiding24/digital-human-handbook.git
```

**English**: unzip the download and put the repository root (where `SKILL.md` lives) into your Agent’s skills directory, or run the git clone command above.

**环境 / Requires**：plain text · zero dependencies · works offline · [完整说明 / Docs ↓](#english) · [回到顶部 / Top ↑](#top)
<!-- quickstart:end -->

---
把《数字人 · AI 视频 · AI 短剧 · 数字人直播 —— 完全工作手册》（第 1 版，2026 年 12 月）做成可查询、可执行的生产知识库。

- **13 章全文无损转录**：3013 个正文段落、206 张对照表（7202 个单元格）、1647 个代码段落（1454 行有效内容）、55 个提示框、667 个标题、174 条目录条目、194 条编号来源全部保留，自动化核对缺失为 0。
- **印刷页码锚点**：每个标题后标注「〔印刷页 N〕」，用手册自身目录页的 174 条页码反查，174/174 一致，可直接引用「第 X 章 X.X 节（印刷页 N）」。
- **跨章汇总**：160 段可复制模板块按用途分组；各章常见坑、30 项剧本自检、10 大风险应急汇总成一张修法表。

## 覆盖范围

| 阶段 | 内容 | 文件 |
| --- | --- | --- |
| 认知与选型 | 六条技术路线、视频 vs 直播、能力边界、三档预算、决策树 | `references/01-preface-and-foundations.md` |
| 资产 | 拍摄规范、抽帧、人脸打分、三视图、服装配方、人设卡、音频清洗、`assets.json` | `references/02-asset-extraction.md` |
| 任务包 | DHP 定义、JSON Schema 逐字段、主提示词、分模块提示词、一致性控制 | `references/03-dhp-task-package.md` |
| 场景 | 场景卡、背景六段式、16 套场景模板、转场、NPC 卡、Scene Bible、直播间布景 | `references/04-scene-prompts.md` |
| 声音 | 音色/韵律/情绪、四条路线、录音规范、GPT-SoVITS / CosyVoice / IndexTTS、后处理链 | `references/05-voice-and-tts.md` |
| 视频 | 六条生产线、口播 12 步、商业与开源工具、半身全身手势、去假技巧、成本核算 | `references/06-video-production.md` |
| 直播 | 形态选型、平台合规、延迟预算、互动链路、三层应变、开播 SOP、指标复盘 | `references/07-live-streaming.md` |
| 短剧（文本） | 选品拆解、改编方法论、分集大纲、分镜表、五个提示词模板、30 项自检 | `references/08-novel-to-short-drama.md` |
| 短剧（制作） | 12 道工序、分镜提示词、一致性工程、模型对比、配音音效、批量化、质量分级 | `references/09-ai-short-drama-pipeline.md` |
| 选型与硬件 | 模型清单、本地部署四形态、三档配置单、显存账、TCO、采购避坑 | `references/10-model-and-workstation.md` |
| 合规 | 四部法律、标识办法与国标、拟人化互动办法、直播电商办法、平台规则、授权链、10 大风险 | `references/11-compliance-and-risk.md` |
| 落地 | 三档预算、30/60/90 天行动表、团队分工、KPI、五条死法 | `references/12-execution-roadmap.md` |
| 速查 | 术语表、模型参数速查、工具索引、模板总索引、常见问题 40 问 | `references/13-appendix-lookup.md` |

## 目录结构

```
digital-human-handbook/
├── SKILL.md                              # 主入口：frontmatter、意图路由、六步流程、合规自检
├── SOURCE.md                             # 来源、时效基准、页码规则、整理方法与边界
├── README.md                             # 本文件
├── references/
│   ├── 00-handbook-map.md                # 全书地图：基准、章节路由、阅读路径、技术路线、决策树、预算、技术栈、合规红线
│   ├── 00-manual-toc.md                  # 手册原目录 174 条（标题 → 印刷页）
│   ├── 01-preface-and-foundations.md     # 前言 + 第 1 章
│   ├── 02-asset-extraction.md            # 第 2 章
│   ├── 03-dhp-task-package.md            # 第 3 章
│   ├── 04-scene-prompts.md               # 第 4 章
│   ├── 05-voice-and-tts.md               # 第 5 章
│   ├── 06-video-production.md            # 第 6 章
│   ├── 07-live-streaming.md              # 第 7 章
│   ├── 08-novel-to-short-drama.md        # 第 8 章
│   ├── 09-ai-short-drama-pipeline.md     # 第 9 章
│   ├── 10-model-and-workstation.md       # 第 10 章
│   ├── 11-compliance-and-risk.md         # 第 11 章
│   ├── 12-execution-roadmap.md           # 第 12 章
│   ├── 13-appendix-lookup.md             # 第 13 章
│   ├── 14-prompt-template-library.md     # 全书模板块汇总（160 段）
│   ├── 15-pitfalls-and-fixes.md          # 坑位 / 失败案例 / 自检表 / 风险应急
│   ├── 16-quick-card.md                  # 一页速查卡（离线 / 小上下文专用）
│   ├── 17-offline-rag-architecture.md    # 四模块契约：职责/输入输出/运行约束、两种离线模式
│   ├── 18-local-model-interface.md       # 本地模型接口规范、系统提示词、小上下文补偿
│   ├── 19-offline-kb-storage-index.md    # 离线存储与索引：解析、分块、嵌入、FAISS/BM25
│   ├── 20-rag-implementation-flow.md     # RAG 完整流程、合规硬门、10 个验收用例
│   ├── 21-offline-optimization.md        # 准确性 / 速度 / 资源优化目标
│   └── 22-offline-troubleshooting.md     # 依赖 / 权限 / 模型加载问题处理
├── templates/
│   ├── answer-template.md                # 标准回答模板 + 按意图裁剪规则
│   └── production-brief-template.md      # 立项简报、拍摄任务书、交付清单、开播自查、复盘表
├── kb/                                   # （模式 B 首次准备时生成）离线索引与本地嵌入权重
│   ├── manifest.json
│   ├── chunks/chunks.jsonl
│   ├── index/{faiss.index,bm25.pkl,meta.json}
│   └── models/bge-small-zh-v1.5/
├── scripts/                              # （模式 B 首次准备时生成）build_kb.py / offline_rag.py
└── （纯文本包，不含二进制文件；手册 2 张示意图已转录为文字版，见 references/01 的「两张图看懂全书」）
```

## 用法

1. **快速定位**：先读 `references/00-handbook-map.md`，按「意图 → 文件路由」表找到目标章节。
2. **取操作步骤**：打开对应章节文件，按小节号与「〔印刷页 N〕」定位；步骤、参数表、命令都在原文里。
3. **取可复制模板**：到 `references/14-prompt-template-library.md`，按用途分组查找，模板逐字保留。
4. **排障**：到 `references/15-pitfalls-and-fixes.md`，按「现象 → 原因 → 修法 → 验证」定位。
5. **合规**：涉及人脸、声音、改编、AI 标识、直播真人驱动时，必须并读 `references/11-compliance-and-risk.md`。

## 离线与本地大模型

本包**纯文本、零依赖**：没有脚本、没有二进制、不联网、不需要任何外部工具。任何能读本地文件并按 `SKILL.md` 执行的模型都可以用，包括 Ollama / LM Studio / vLLM / llama.cpp 部署的 Qwen、DeepSeek、GLM、Llama 等。

**两种离线模式**：

- **模式 A（默认，零依赖）**：即下述按上下文分级读文件的方式，不需要 `kb/` 与 `scripts/`。
- **模式 B（本地 RAG，v1.2 新增）**：四模块流水线（文档解析 → 知识库构建 → 语义检索 → 问答生成），FAISS + BM25 索引落盘，本地模型经 OpenAI 兼容接口生成，含合规硬门与逐字模板保护。运行时零网络（仅 `127.0.0.1`）；依赖与模型权重须在联网阶段预置。模块契约见 `references/17`，完整实现见 `references/20`，排障见 `references/22`。

全文约 49.8 万字（≈ 277–498K tokens），**不能一次全读**，按上下文分级加载：

| 上下文 | 怎么读 |
| --- | --- |
| ≤ 8K | 只读 `references/16-quick-card.md`（约 2.3–4.3K tokens） |
| 8K–32K | 读 `references/00-handbook-map.md` 定位，再读**一个**目标章节 |
| 32K–128K | map + 1–2 个章节；模板库按「模板 N」定点取 |
| ≥ 128K | 可整章群加载（如第 8+9 章） |

省上下文的技巧：每个标题都带「〔印刷页 N〕」，可按标题行定位后只读该小节；表格与代码块自包含，可单独摘取。

离线时的边界：无法联网核验，价格/显存/法规/平台规则只能引用包内 2026-12-10 的数据，回答须声明「未联网核验，请自行复核官方最新信息」；包内没有的内容一律回「手册未说明」，不得用训练记忆补造。

完整策略见 `SKILL.md` §9「离线与本地大模型使用」。

## 使用约定

- 手册所有价格、显存、模型版本、法规条款、平台规则均核查于 **2026-12-10**，引用时必须附「以官方最新信息为准」。
- 包内部分数值为**经验值或社区反馈**，非官方公开数据，不得当作确定值；执行前建议小样本实测。
- 引用编号 `[S1]`–`[S38]` 在**各章内独立编排**，同一编号在不同章指向不同来源，引用来源必须写明章号。
- 模板与代码块一律逐字保留；需要改写时另起一段写「根据你的情况调整后的版本」，不要覆盖原文。
- 手册为技术科普与方法参考，不构成法律意见、投资建议或对任何平台的官方解释。

详细来源与整理说明见 `SOURCE.md`。
## English

**Complete digital-human AI-video & livestreaming handbook assistant.** A queryable, executable production knowledge base: 13 chapters, 206 comparison tables and 160 copy-paste template blocks (data as of Dec 2026). Covers technology selection, extracting face/three-view/wardrobe/voice assets from real footage, DHP task packs, TTS & voice cloning, six talking-head production lines, Douyin/Kuaishou/Bilibili livestream architecture with latency budgets, novel-to-short-drama adaptation, local-deployment hardware sizing, and AI-content labeling compliance. Pure text, zero dependencies, fully offline (Ollama/LM Studio/vLLM/llama.cpp friendly), with an optional offline RAG mode.

<p align="right"><sub><a href="#top">↑ 中文 / Back to top</a></sub></p>

---



## 使用边界 / Usage boundaries

- **中文**：请先阅读 `SKILL.md` 与仓库内的 `references/`；核验输入、来源、假设与输出，再用于实际决策。涉及外部发送、提交、付款、投资或隐私数据时，最终操作由用户确认。
- **English**: Read `SKILL.md` and the repository references first. Verify inputs, sources, assumptions and outputs before acting. For external messages, submissions, payments, investments or private data, the user should make the final decision.

## License / 许可

MIT License © 2026 xiaciyiding24 · 可自由使用、复制、修改、合并、发布、分发、再许可及销售，须保留版权与许可声明。见 [LICENSE](LICENSE)。

<p align="right"><sub><a href="#top">↑ 中文 / Back to top</a></sub></p>
