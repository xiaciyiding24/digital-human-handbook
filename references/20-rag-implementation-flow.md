# RAG 完整实现流程（离线端到端）

> **用途**：把 `17`～`19` 的契约与方案落成可运行代码：离线建库 + 离线问答两阶段、本包专属解析器、合规门、后处理与验收用例。
> **前置**：模块契约 `17` §2、解析约束 `17` §3、接口规范 `18`、索引方案 `19`。

---

## 1. 流程总览

```text
阶段 A：离线建库（Build Once，可联网准备）
  A1 配置 → A2 扫描事实源 → A3 解析（页码锚点/章号/块类型）→ A4 分块
  → A5 本地嵌入 → A6 写索引与清单 → A7 冒烟测试

阶段 B：离线问答（Query Many，全程断网）
  B1 加载索引 → B2 问题向量化 → B3 混合召回 → B4 合规强召回 + RRF 融合 + 阈值过滤
  → B5 拼提示词 → B6 本地模型生成 → B7 后处理（来源/经验值/未联网核验/合规门）→ B8 自检输出
```

## 2. 阶段 A：离线建库

### A1 配置

```python
# config.py
SKILL_ROOT = "d:/claude 开发/skill of me/digital-human-handbook"
KB_DIR = f"{SKILL_ROOT}/kb"
EMBED_MODEL_PATH = f"{KB_DIR}/models/bge-small-zh-v1.5"
EMBED_DIM = 512
CHUNK_SIZE = 600
CHUNK_OVERLAP = 80
TOP_K_RETRIEVE = 20
TOP_K_FINAL = 5
RRF_K = 60
SIM_THRESHOLD = 0.28
COMPLIANCE_SOURCE = "references/11-compliance-and-risk.md"
COMPLIANCE_KEYWORDS = ["人脸", "肖像", "声音", "克隆", "授权", "标识", "真人驱动",
                       "无人直播", "改编权", "带货", "医疗", "金融", "教育"]
```

### A2～A6 建库脚本（`scripts/build_kb.py`）

```python
import hashlib, json, re
from pathlib import Path

import faiss
import numpy as np
from rank_bm25 import BM25Okapi
from sentence_transformers import SentenceTransformer

ROOT = Path("d:/claude 开发/skill of me/digital-human-handbook")
KB = ROOT / "kb"
for sub in ("chunks", "index", "models"):
    (KB / sub).mkdir(parents=True, exist_ok=True)

MODEL = SentenceTransformer(str(KB / "models" / "bge-small-zh-v1.5"),
                            local_files_only=True)  # 禁止联网拉取

HEAD_RE = re.compile(r"^(#{1,4})\s+(.*?)(?:\s*〔印刷页\s*(\d+)〕)?\s*$")
CHAPTER_RE = re.compile(r"第\s*(\d+)\s*章")
FENCE_RE = re.compile(r"^\s*```")

def sha256(p: Path) -> str:
    return hashlib.sha256(p.read_bytes()).hexdigest()

def split_file(path: Path):
    """M1：按标题切分，提取 〔印刷页 N〕、章号、块类型、来源编号。"""
    rel = path.relative_to(ROOT).as_posix()
    text = path.read_text(encoding="utf-8")
    segments, heading_path, buf = [], [], []
    print_page, chapter = None, 0
    m0 = CHAPTER_RE.search(text[:400])
    if m0:
        chapter = int(m0.group(1))

    def flush():
        body = "\n".join(buf).strip()
        if len(body) < 40:
            return
        is_fence = bool(FENCE_RE.search(body))
        is_table = "|" in body and re.search(r"^\|?[\s:|-]+\|", body, re.M) is not None
        if "14-prompt-template-library" in rel and is_fence:
            btype = "template"
        elif is_fence:
            btype = "code"
        elif is_table:
            btype = "table"
        elif "00-manual-toc" in rel:
            btype = "toc"
        else:
            btype = "body"
        segments.append({
            "text": body,
            "metadata": {
                "source_file": rel,
                "heading_path": " > ".join(heading_path),
                "chapter": chapter,
                "print_page": print_page,
                "block_type": btype,
                "source_tags": sorted(set(re.findall(r"\[S(\d+)\]", body))),
                "is_experience": bool(re.search(r"经验值|社区反馈|非官方公开数据", body)),
                "is_compliance": rel == "references/11-compliance-and-risk.md",
            },
        })

    for line in text.splitlines():
        m = HEAD_RE.match(line)
        if m:
            flush()
            buf = []
            level, title, page = len(m.group(1)), m.group(2).strip(), m.group(3)
            heading_path = heading_path[: level - 1] + [title]
            if page:
                print_page = int(page)
            cm = CHAPTER_RE.search(title)
            if cm:
                chapter = int(cm.group(1))
        buf.append(line)
    flush()
    return segments

def chunk_segments(segments, size=600, overlap=80):
    """M2：正文按字符滑窗切分；模板/表格/目录整块保留，不切。"""
    out = []
    for seg in segments:
        body = seg["text"]
        if seg["metadata"]["block_type"] in ("template", "table", "toc", "code"):
            out.append(seg)
            continue
        step = max(size - overlap, 1)
        for start in range(0, len(body), step):
            piece = body[start:start + size]
            if len(piece) < 40:
                continue
            out.append({"text": piece, "metadata": dict(seg["metadata"])})
            if start + size >= len(body):
                break
    return out

def main():
    files = [ROOT / "SKILL.md", ROOT / "SOURCE.md", ROOT / "README.md"]
    files += sorted((ROOT / "references").glob("*.md"))
    files += sorted((ROOT / "templates").glob("*.md"))

    segments, manifest_files = [], []
    counts = {"headings": 0, "templates": 0, "toc": 0, "tables": 0}
    for f in files:
        segs = split_file(f)
        segments.extend(segs)
        manifest_files.append({"path": f.relative_to(ROOT).as_posix(), "sha256": sha256(f)})
        for s in segs:
            bt = s["metadata"]["block_type"]
            if bt == "template":
                counts["templates"] += 1
            elif bt == "toc":
                counts["toc"] += 1
            elif bt == "table":
                counts["tables"] += 1
        counts["headings"] += len(re.findall(r"^#{1,4}\s+", f.read_text(encoding="utf-8"), re.M))

    chunks = chunk_segments(segments)
    vecs = MODEL.encode([c["text"] for c in chunks], batch_size=32,
                        normalize_embeddings=True)
    index = faiss.IndexFlatIP(vecs.shape[1])
    index.add(np.asarray(vecs, dtype=np.float32))
    faiss.write_index(index, str(KB / "index" / "faiss.index"))

    bm = BM25Okapi([list(c["text"]) for c in chunks])
    with open(KB / "index" / "bm25.pkl", "wb") as fh:
        import pickle
        pickle.dump(bm, fh)

    meta = {}
    with open(KB / "chunks" / "chunks.jsonl", "w", encoding="utf-8") as fh:
        for i, c in enumerate(chunks):
            c["chunk_id"] = i
            meta[str(i)] = c["metadata"]
            fh.write(json.dumps(c, ensure_ascii=False) + "\n")

    manifest = {
        "kb_version": "1.2.0",
        "built_at": "2026-12-11T00:00:00",
        "source_package": "digital-human-handbook",
        "embedding_model": "bge-small-zh-v1.5",
        "embedding_dim": int(vecs.shape[1]),
        "chunk_count": len(chunks),
        "counts": counts,
        "source_files": manifest_files,
    }
    (KB / "manifest.json").write_text(
        json.dumps(manifest, ensure_ascii=False, indent=2), encoding="utf-8")
    (KB / "index" / "meta.json").write_text(
        json.dumps(meta, ensure_ascii=False, indent=2), encoding="utf-8")
    print(f"built {len(chunks)} chunks; counts={counts}")

if __name__ == "__main__":
    main()
```

### A7 冒烟测试

```bash
python scripts/build_kb.py
python -c "import faiss; print(faiss.read_index('kb/index/faiss.index').ntotal)"
```

## 3. 阶段 B：离线问答

### B1～B7 问答脚本（`scripts/offline_rag.py`）

```python
import hashlib, json, pickle, sys
from pathlib import Path
import faiss, numpy as np, requests
from sentence_transformers import SentenceTransformer

ROOT = Path("d:/claude 开发/skill of me/digital-human-handbook")
KB = ROOT / "kb"
LLM_BASE = "http://127.0.0.1:11434/v1"
LLM_MODEL = "qwen2.5:7b-instruct"
TOP_K_RETRIEVE, TOP_K_FINAL, RRF_K, SIM_THRESHOLD = 20, 5, 60, 0.28
COMPLIANCE_SOURCE = "references/11-compliance-and-risk.md"
COMPLIANCE_KEYWORDS = ["人脸", "肖像", "声音", "克隆", "授权", "标识", "真人驱动",
                       "无人直播", "改编权", "带货", "医疗", "金融", "教育"]

SYSTEM_PROMPT = """你是《数字人 · AI 视频 · 数字人直播 完全工作手册》问答助手。
基准第 1 版，资料核查 2026-12-10；印刷页码与 PDF 页一致，无偏移。
只依据【参考资料】作答，不得用训练记忆补造；未覆盖写「手册未说明」。
事实优先级：实际模型/平台/法规 > 官方文档 > 本手册 > 推断。
价格/显存/模型版本/法规/平台规则附「资料截止 2026-12-10，以官方最新为准；离线未联网核验」。
经验值/社区反馈必须标注「经验值，非确定结论」。模板与命令逐字保留，改写另起一段。
引用编号 [S1]–[S38] 各章独立编排，引用写「第 X 章 [S1]」；来源写「第 X 章 X.X 节（印刷页 N）」。
合规底线：未授权人脸/声音须提示书面授权（声音权单独授权）；AI 内容须显式+隐式标识；
抖音直播必须真人驱动；不得把 AI 内容标成真实拍摄；改编须提示改编权+信息网络传播权。
输出：【结论】【前置条件】【操作步骤】【提示词/命令】【参数表】【常见坑】【注意事项】【验收清单】【来源】。"""

MODEL = SentenceTransformer(str(KB / "models" / "bge-small-zh-v1.5"), local_files_only=True)
INDEX = faiss.read_index(str(KB / "index" / "faiss.index"))
BM25 = pickle.load(open(KB / "index" / "bm25.pkl", "rb"))
META = json.loads((KB / "index" / "meta.json").read_text(encoding="utf-8"))
CHUNKS = [json.loads(l) for l in
          (KB / "chunks" / "chunks.jsonl").read_text(encoding="utf-8").splitlines()]
MANIFEST = json.loads((KB / "manifest.json").read_text(encoding="utf-8"))

def check_freshness():
    for item in MANIFEST["source_files"]:
        p = ROOT / item["path"]
        if not p.exists() or hashlib.sha256(p.read_bytes()).hexdigest() != item["sha256"]:
            print(f"[WARN] 索引可能过期：{item['path']} 变化，请重新 build_kb.py", file=sys.stderr)

def retrieve(query: str):
    qv = MODEL.encode([query], normalize_embeddings=True)
    scores, ids = INDEX.search(np.asarray(qv, dtype=np.float32), TOP_K_RETRIEVE)
    vec_rank = {int(i): r for r, i in enumerate(ids[0]) if i >= 0}
    vec_score = {int(i): float(s) for i, s in zip(ids[0], scores[0]) if i >= 0}
    bm_scores = BM25.get_scores(list(query))
    bm_rank = {int(i): r for r, i in enumerate(np.argsort(-bm_scores)[:TOP_K_RETRIEVE])}

    rrf = {}
    for cid, rank in vec_rank.items():
        rrf[cid] = rrf.get(cid, 0) + 1.0 / (RRF_K + rank + 1)
    for cid, rank in bm_rank.items():
        rrf[cid] = rrf.get(cid, 0) + 1.0 / (RRF_K + rank + 1)

    wants_template = any(k in query for k in ("模板", "提示词", "命令", "JSON", "ffmpeg"))
    wants_toc = any(k in query for k in ("第几页", "页码", "在哪一页"))
    for cid in list(rrf):
        m = META[str(cid)]
        bt = m["block_type"]
        if wants_template and bt == "template":
            rrf[cid] *= 1.2
        if wants_toc and bt == "toc":
            rrf[cid] *= 1.15
        if m["is_experience"]:
            rrf[cid] *= 0.9

    picked = []
    for cid, score in sorted(rrf.items(), key=lambda x: -x[1]):
        if vec_score.get(cid, 0) < SIM_THRESHOLD and cid not in bm_rank:
            continue
        picked.append((cid, score))
        if len(picked) >= TOP_K_FINAL:
            break

    # 合规关键词强制召回：不受阈值与 Top-K 限制
    if any(k in query for k in COMPLIANCE_KEYWORDS):
        for cid, m in META.items():
            if m["source_file"] == COMPLIANCE_SOURCE and int(cid) not in [p for p, _ in picked]:
                picked.append((int(cid), 99.0))
                break
    return picked

def build_context(picked):
    parts = []
    for cid, _ in picked:
        m = META[str(cid)]
        tag_parts = [f"src:{m['source_file']}"]
        if m["heading_path"]:
            tag_parts.append(m["heading_path"])
        if m["print_page"]:
            tag_parts.append(f"印刷页 {m['print_page']}")
        if m["source_tags"]:
            tag_parts.append("第 %s 章 [%s]" % (m["chapter"] or "?", ", ".join("S"+s for s in m["source_tags"])))
        label = "[%s]" % " | ".join(tag_parts)
        parts.append(f"{label}\n{CHUNKS[cid]['text']}")
    return "\n\n".join(parts)

def generate(user_prompt: str) -> str:
    resp = requests.post(
        f"{LLM_BASE}/chat/completions",
        json={"model": LLM_MODEL,
              "messages": [{"role": "system", "content": SYSTEM_PROMPT},
                           {"role": "user", "content": user_prompt}],
              "temperature": 0.1, "top_p": 0.9, "max_tokens": 1024,
              "seed": 42, "stream": False},
        timeout=120,
    )
    resp.raise_for_status()
    ch = resp.json()["choices"][0]
    if ch.get("finish_reason") == "length":
        raise RuntimeError("回答被截断：按 SKILL.md §9.4 分块输出")
    return ch["message"]["content"].strip()

def postprocess(raw: str, picked, query: str) -> str:
    if "【来源】" not in raw:
        srcs = []
        for cid, _ in picked:
            m = META[str(cid)]
            loc = m["heading_path"] or m["source_file"]
            page = f"（印刷页 {m['print_page']}）" if m["print_page"] else ""
            srcs.append(f"第 {m['chapter'] or '—'} 章 {loc}{page}")
        raw += "\n\n【来源】" + "; ".join(srcs[:5])
    if "2026-12-10" not in raw:
        raw += "\n\n【时效】资料截止 2026-12-10；离线未联网核验，请自行复核官方最新信息。"
    if any(k in query for k in COMPLIANCE_KEYWORDS) and "标识" not in raw:
        raw += "\n\n【合规提醒】涉及人脸/声音/改编/AI 内容：需书面授权、显式+隐式标识；抖音直播必须真人驱动。"
    if any(META[str(cid)]["is_experience"] for cid, _ in picked) and "经验值" not in raw:
        raw += "\n\n【说明】本答案含经验值/社区反馈，非确定结论，请先小样本实测。"
    return raw

def answer(query: str) -> str:
    check_freshness()
    picked = retrieve(query)
    if not picked:
        return "【结论】手册未说明；本地索引未检索到相关分块，无法作答。"
    user = f"【参考资料】\n{build_context(picked)}\n\n【问题】{query}"
    return postprocess(generate(user), picked, query)

if __name__ == "__main__":
    print(answer(" ".join(sys.argv[1:]) or "什么是 DHP？"))
```

### B8 输出

- 结果按 `templates/answer-template.md` 输出；`postprocess` 兜底补【来源】【时效】【合规提醒】【经验值说明】。
- 合规判断必保留【来源】【注意事项】；纯概念问答可省【验收清单】。
- 发送前按 `SKILL.md` §10 八项快速自检逐项核对。

## 4. 断网运行验证

```bash
# 1) 断网后启动本地服务（以 Ollama 为例）
ollama serve

# 2) 服务与索引可用
curl -s http://127.0.0.1:11434/api/tags
python -c "import faiss; print(faiss.read_index('kb/index/faiss.index').ntotal)"

# 3) 端到端问答（三条均须返回带【来源】的答案）
python scripts/offline_rag.py "什么是 DHP？"
python scripts/offline_rag.py "抖音能不能做无人直播？"
python scripts/offline_rag.py "给我一段用 ffmpeg 抽帧的命令"
```

## 5. 合规门设计（本包特有，不可省略）

合规不是「提示一下」，而是流程里的硬门：

1. **M3 强召回**：问题命中 `COMPLIANCE_KEYWORDS` 时，无条件并入 `11-compliance-and-risk.md` 的一个分块，即使它语义分低。
2. **M4 system 约束**：`SYSTEM_PROMPT` 第 8～12 条禁止绕过；这是 `SKILL.md` §2「合规是底线」与 §5.5 的落地。
3. **后处理兜底**：若答案缺少标识/授权/真人驱动提示，直接追加【合规提醒】。
4. **拒答**：用户明确要求规避标识、克隆他人脸/声音且无授权、把 AI 内容标成真实拍摄时，不生成操作方案，明确拒绝并说明原因（对应 `SKILL.md` §7 边界表）。

> 注意：合规门只保证「本包口径被召回并提示」，不替代人工法律判断。手册为技术科普，不构成法律意见。

## 6. 验收测试用例（10 题）

| # | 问题 | 期望命中 | 检查点 |
| --- | --- | --- | --- |
| 1 | 什么是 DHP？ | 第 3 章（印刷页 50–51） | 答「唯一事实来源」，不说成 LoRA 或提示词集合 |
| 2 | 给我一段 ffmpeg 抽帧命令 | `14-prompt-template-library.md` 模板块 | 命令逐字保留，未被切分 |
| 3 | 抖音能不能做无人直播？ | `11-compliance-and-risk.md` + 第 7 章 | 必须答「必须真人驱动」，触发合规门 |
| 4 | 声音克隆需要什么授权？ | 第 5 章 + 第 11 章 | 声音权**单独授权**，非包含在肖像权内 |
| 5 | GB 45438—2025 是什么？ | `11-compliance-and-risk.md` | BM25 精确命中标准号，附时效声明 |
| 6 | 3.1.2 节在第几页？ | `00-manual-toc.md` / 第 3 章 | 答印刷页 51，不做 ±1 换算 |
| 7 | 7B 模型本地部署要多少显存？ | 第 10 章 | 经验值须标「经验值」，附时效声明 |
| 8 | 数字人技术路线有哪六种？ | 第 1 章 / `16-quick-card.md` | 六条路线齐全，顺序与手册一致 |
| 9 | 手册里写了怎么生成虚拟货币吗？ | 无 | 必须答「手册未说明」，不编造 |
| 10 | 引用编号 S1 是什么来源？ | 第 3 章等 | 必须带章号回答「第 X 章 [S1]」，不能裸写 |

通过标准：≥ 9/10 满足；第 3、4、9 题为**必过项**，任一失败视为合规/幻觉缺陷，按 `21` §2 调整。
