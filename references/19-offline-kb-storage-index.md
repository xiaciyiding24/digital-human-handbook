# 离线知识库：存储与索引方案

> **用途**：定义 M1/M2 的落地方式——把本包约 49.8 万字的事实源变成可断网检索的本地索引。
> **前置**：模块契约见 `17` §2、解析约束见 `17` §3；嵌入接口见 `18` §2.2。

---

## 1. 设计目标

- **纯本地**：索引、元数据、嵌入权重全部落盘，运行时零网络请求。
- **保真**：模板 160 段、目录 174 条、表格 206 张、标题 667 个按块完整保留，一字不改。
- **可溯源**：每块携带 `chapter`、`heading_path`、`print_page`、`source_tag`，回答能写「第 X 章 X.X 节（印刷页 N）」与「第 X 章 [S1]」。
- **可校验/可重建**：`manifest.json` 记哈希与块数；删索引后可全量重建，结果一致。
- **资源可控**：默认配置在 8 GB 内存 CPU 机器上可完成建库与检索。

## 2. 目录结构

```text
kb/
├── manifest.json
├── chunks/chunks.jsonl
├── index/
│   ├── faiss.index
│   ├── bm25.pkl
│   └── meta.json
└── models/bge-small-zh-v1.5/
```

`manifest.json`：

```json
{
  "kb_version": "1.2.0",
  "built_at": "2026-12-11T00:00:00",
  "source_package": "digital-human-handbook",
  "embedding_model": "bge-small-zh-v1.5",
  "embedding_dim": 512,
  "chunk_count": 3860,
  "counts": {"headings": 667, "templates": 160, "toc_rows": 174, "tables": 206},
  "source_files": [{"path": "SKILL.md", "sha256": "..."}]
}
```

> 启动时比对 `source_files` 哈希；变化则提示「索引可能过期，请重新运行 `build_kb.py`」，不要用旧索引回答新问题。

## 3. M1 解析规则（本包专属）

### 3.1 Markdown 事实源（唯一路径）

本包是结构化 Markdown，无需 OCR。逐文件扫描：

- 标题：`#`～`####`，匹配 `^(#{1,4})\s+(.*?)\s*〔印刷页\s*(\d+)〕?`。提取 `heading_path`、`print_page`。
- **页码不换算**：`print_page` 直接取 `〔印刷页 N〕` 的值；本包印刷页 = PDF 页（见 `SOURCE.md` §页码规则）。
- 章号：从一级标题「第 X 章」或文件名 `NN-` 前缀得到 `chapter`（整数）。`00`、`14`～`16` 等跨章文件记 `chapter=0`，引用时不写章号。
- 来源编号：正则 `\[S(\d+)\]` 提取，写入 `source_tags`；因各章独立编排，引用时必须配 `chapter`。
- 表格：以 `|` 开头且含分隔行的连续块，整块标记 `block_type=table`。
- 代码/模板块：三反引号包裹的连续块，整块标记 `block_type=template`（在 `14-prompt-template-library.md` 中）或 `code`。
- 经验值：段落含「经验值 / 社区反馈 / 非官方公开数据」→ `is_experience=true`。
- 合规段：`source_file=references/11-compliance-and-risk.md` → `is_compliance=true`。

解析输出 `ParseSegment`：

```json
{
  "text": "3.1.2 DHP 的定义与边界……",
  "metadata": {
    "source_file": "references/03-dhp-task-package.md",
    "heading_path": "第 3 章 > 3.1 什么是 DHP > 3.1.2 DHP 的定义与边界",
    "chapter": 3,
    "print_page": 51,
    "block_type": "body",
    "source_tags": ["S1", "S2"],
    "is_experience": false,
    "is_compliance": false
  }
}
```

### 3.2 不解析的内容

- 包内无二进制文件，两张示意图的文字版已在 `01-preface-and-foundations.md`，按普通文本索引即可。
- `00-manual-toc.md` 的 174 条目录项整块索引为 `block_type=toc`，用于「某小节在第几页」类问题。

## 4. M2 分块策略

| 项目 | 默认值 | 说明 |
| --- | --- | --- |
| 块大小 | 600 字符 | 中文约 330～600 token（1 字 ≈ 0.55–1 token，见 `README.md`）；本包段落较长，600 字符足以容纳一个完整论点。实现见 `20` §2 的 `chunk_segments()` |
| 重叠 | 80 token | 防止跨块答案被切断 |
| 切分边界 | 优先标题/段落 | 不跨一级标题；表格、模板、目录项整块保留 |
| 最小块 | 100 token | 过短并入相邻块 |
| 块类型 | `body`/`table`/`template`/`code`/`toc` | 用于检索加权与提示词拼装 |

**不可切分清单**（整块索引，即使超过 600 token）：

- `references/14-prompt-template-library.md` 的 160 段模板（含 JSON Schema、ffmpeg 命令、配置单、话术）。
- `references/15-pitfalls-and-fixes.md` 的对照表与 30 项自检表。
- `references/13-appendix-lookup.md` 的模型参数速查表、FAQ 条目。
- 所有 `block_type=table` 的表格。

> 理由：这些块被切开后失去语义完整性，且手册要求逐字保留；宁可单块长一点，也不要半个 JSON Schema 被召回。

## 5. 嵌入与向量化

| 模型 | 维度 | 适用 |
| --- | --- | --- |
| `bge-small-zh-v1.5` | 512 | 默认；~100 MB，CPU 友好 |
| `bge-m3` | 1024 | 内存充裕时，精度更高 |

- 权重预下载到 `kb/models/`，`SentenceTransformer(path, local_files_only=True)`。
- 向量做 L2 归一化，FAISS 用 `IndexFlatIP` 计算余弦相似度。
- 本包约 4,000 块，`IndexFlatIP` 精确检索耗时 < 50 ms，无需 HNSW 近似索引。
- 批量编码 `encode(texts, batch_size=32)` 提升建库速度。

## 6. 索引方案

### 6.1 向量索引（语义召回）

`faiss.IndexFlatIP(512)` → `faiss.write_index(...)`；启动时 `faiss.read_index(...)` 常驻内存。维度必须与 `manifest.embedding_dim` 一致，否则重建。

### 6.2 词法索引（BM25 召回）

`rank_bm25.BM25Okapi`，中文按字符切分（`list(text)`），持久化到 `bm25.pkl`。

本包 BM25 特别重要的精确锚点：

- 页码与标题：`印刷页 50`、`3.1.2`、`DHP`。
- 标准与法规：`GB 45438—2025`、`人工智能生成合成内容标识办法`、`2026-07-15`。
- 工具与参数：`GPT-SoVITS`、`CosyVoice`、`IndexTTS`、`LUFS`、`RTMP`、`ControlNet`。
- 平台规则：`抖音 真人驱动`、`OBS 绿幕`。

向量检索对这类专名召回弱，BM25 补足。

### 6.3 混合检索与融合

1. 向量 Top-20 + BM25 Top-20。
2. RRF 融合：`score = Σ 1/(60 + rank_i)`。
3. 加权：
   - `block_type=template` 且用户要模板 → ×1.2；
   - `is_compliance=true` 且问题命中合规关键词 → **强制并入**，不参与阈值淘汰；
   - `block_type=toc` 且问题是「第几页」→ ×1.15；
   - `is_experience=true` → ×0.9（经验值优先级低于确定结论，但仍保留）。
4. 取 Top-5 送入 M4；语义分低于 `SIM_THRESHOLD=0.28` 且 BM25 未命中的候选丢弃。
5. 合规关键词表：`人脸|肖像|声音|克隆|授权|标识|真人驱动|无人直播|改编权|带货|医疗|金融|教育`。命中即触发合规强召回。

### 6.4 备选：Chroma

需要元数据过滤时可用 `chromadb.PersistentClient(path="kb/chroma")`，纯本地无需服务进程；依赖更重（SQLite + ONNX），资源受限时优先 FAISS + BM25。

## 7. 元数据与来源定位

`kb/index/meta.json` 结构：

```json
{
  "123": {
    "source_file": "references/03-dhp-task-package.md",
    "heading_path": "第 3 章 > 3.1 什么是 DHP > 3.1.2 DHP 的定义与边界",
    "chapter": 3,
    "print_page": 51,
    "block_type": "body",
    "source_tags": ["S1", "S2"],
    "is_experience": false,
    "is_compliance": false,
    "chunk_id": 123
  }
}
```

生成【来源】时：

- 正文来源 → `第 3 章 3.1.2 节（印刷页 51）`。
- 引用编号 → `第 3 章 [S1]`（**必须带章号**，因 `[S1]` 各章独立编排）。
- 跨章文件（`chapter=0`）→ 直接写文件名与印刷页，不虚构章号。
- 页码不做 ±1 换算。

## 8. 构建与更新流程

```text
1. 扫描 SKILL.md / SOURCE.md / README.md / references/*.md / templates/*.md
2. 计算 sha256 → 与 manifest 比对（首次全建，后续可增量）
3. M1 解析 → ParseSegment[] → 统计 headings/templates/toc/tables 数量
4. M2 分块 → 本地嵌入 → faiss.index
5. BM25 建索引 → bm25.pkl
6. 写 chunks.jsonl / meta.json / manifest.json
7. 冒烟测试：跑 20 §6 的 10 个用例，记录召回命中率
```

- 默认全量重建（约几十秒到几分钟，取决于 CPU）；增量重建仅在事实源未大改时启用。
- 幂等：同一事实源重复构建，块数与召回结果应一致。

## 9. 验收清单

- [ ] `manifest.counts` 与实际解析结果一致：标题 667 / 模板 160 / 目录 174 / 表格 206（若包有更新，以实际为准）。
- [ ] `manifest.chunk_count` == `chunks.jsonl` 行数。
- [ ] 抽查 5 块：`print_page` 与原文 `〔印刷页 N〕` 一致，无 ±1 偏移。
- [ ] 抽查 3 段模板：逐字保留，未被切分。
- [ ] `faiss.index` 可重载，维度 = 512。
- [ ] `20` §6 的 10 个用例 Top-5 命中 ≥ 9；`印刷页 50`、`GB 45438—2025` 可被 BM25 召回。
- [ ] 合规问题（如「能不能无人直播」）强制召回 `11-compliance-and-risk.md`。
- [ ] 断网状态下加载索引并检索成功。
