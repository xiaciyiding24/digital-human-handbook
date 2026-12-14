# 离线运行问题处理：依赖缺失、权限不足与模型加载失败

> **用途**：处理模式 B（本地 RAG）最常见的三类阻塞及索引问题，给出诊断顺序与兜底方案。
> **前置**：先核对 `17` §4 六项闭环清单；模式 A（纯文本零依赖）无需本文件，除非连本地文件都读不到。

---

## 1. 诊断总顺序

```text
① 闭环清单缺项？→ 回 17 §4 补齐（事实源/解析/嵌入/生成/依赖/索引）
② Python 依赖能 import？→ §2
③ 本地服务能监听端口？→ §3
④ 模型能加载与推理？→ §4
⑤ 索引能加载与召回？→ §5
⑥ 检索质量不达标？→ 转 21 §2
⑦ 仍失败 → 用 20 §4 三条命令做最小复现并收集日志
```

一次只改一个变量，改完立即重跑最小用例；不要同时换模型、换端口、重建索引。

## 2. 依赖缺失

### 2.1 离线安装 Python wheel

无网络时不能在线 `pip install`，须在联网机器预下载：

```bash
# 联网机器：按目标环境版本与架构下载全部依赖
pip download faiss-cpu numpy rank_bm25 requests sentence-transformers \
    -d ./wheels --platform win_amd64 --python-version 3.11 --only-binary=:all:

# 拷贝 wheels 目录到离线机器后
pip install --no-index --find-links=./wheels \
    faiss-cpu numpy rank_bm25 requests sentence-transformers
```

- **版本对齐**：`--python-version` / `--platform` 必须与离线机器一致（CPython 版本、32/64 位）。
- **依赖树要全**：`sentence-transformers` 依赖 `torch`、`transformers`、`huggingface-hub`；确认 wheels 目录包含全部 `.whl`。
- **更省事**：联网机器用 `venv` 建好环境，整个目录压缩拷到离线机器解压即用（注意内含绝对路径的脚本需重设 `SKILL_ROOT`）。
- **无 pip**：用便携版 Python（如 WinPython）连 site-packages 一起拷贝。

### 2.2 常见 import 报错

| 报错 | 原因 | 处理 |
| --- | --- | --- |
| `ModuleNotFoundError: faiss` | 未装或架构不匹配 | 确认 wheel 为对应平台，重装 |
| `ImportError: DLL load failed`（Windows） | 缺 VC++ 运行库 | 联网机器下载 `vc_redist.x64.exe` 离线安装 |
| `torch` 与 CUDA 冲突 | 装了 GPU 版但无显卡 | 离线下载 CPU 版 torch wheel 重装 |
| `huggingface_hub` 尝试联网 | 漏了 `local_files_only=True` | 补上参数；确认 `kb/models/` 权重存在 |
| `ConnectionError` 于建库阶段 | 嵌入模型未本地化 | 联网阶段预下载模型到 `kb/models/`，建库时只给本地路径 |

### 2.3 兜底：退回模式 A（纯文本零依赖）

若离线机器完全无法部署 Python 依赖：

- 用 `SKILL.md` §9 的模式 A：按 §5.1 路由表打开对应 `references/*.md`，用标题与 `〔印刷页 N〕` 定点 grep。
- ≤ 8K 上下文只读 `references/16-quick-card.md`；8K–32K 读 `00-handbook-map.md` + 一个章节文件。
- 这不满足「完整 RAG」，但在无依赖环境下能保证离线问答可用；如实告知用户当前是模式 A。

## 3. 权限不足

### 3.1 端口与防火墙

- 服务只绑 `127.0.0.1`，不绑 `0.0.0.0`。若误绑外网地址，立即改回。
- Windows Defender 首次可能拦截：在「允许应用通过防火墙」放行 `ollama.exe` / `llama-server.exe` 的**专用网络**，不要开放公用网络。
- 端口占用：改服务端口（如 `OLLAMA_HOST=127.0.0.1:11435`）并同步改 `offline_rag.py` 的 `LLM_BASE`；低于 1024 的端口可能需管理员权限，保持默认端口即可。
- 单位禁止任何监听端口时：改用进程内调用或命名管道，不提权、不关安全软件。

### 3.2 文件读写权限

| 位置 | 需要 | 常见错误 | 处理 |
| --- | --- | --- | --- |
| `kb/index/`、`kb/chunks/` | 建库时写、运行时读 | `PermissionError` | 确保对 Skill 目录有写权限；不要放 `C:\Program Files` 等受限目录 |
| `kb/models/` | 读 | 模型加载失败 | 确认权重未设为只读隐藏 |
| 技能目录整体 | 读 | 解析不到事实源 | 压缩包是否完整解压（含 `references/`） |

- 建议把包放在用户目录（如 `D:/claude 开发/skill of me/` 或 `%USERPROFILE%` 下），避开 UAC 虚拟化写入。
- 只读介质（光盘/只读共享）无法建索引；先复制到可写磁盘跑 `build_kb.py`。
- 只读文件系统下若只需问答：把 `kb/` 整体复制到可写临时目录，或修改脚本指向只读索引（运行时只读不写，通常可行）。

## 4. 模型加载失败

### 4.1 模型未就绪

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `/api/tags` 为空或模型名不对 | 断网前未 pull | 联网阶段 `ollama pull qwen2.5:7b-instruct`、`ollama pull bge-small-zh-v1.5` |
| `model not found` | `LLM_MODEL` 名与本地不一致 | 用 `ollama list` 输出原样填写（含 tag 与大小写） |
| llama.cpp 打不开 GGUF | 路径错或文件不完整 | 核对 `-m` 路径，重新下载并校验文件大小 |
| 嵌入模型加载失败 | 未下载到 `kb/models/` | 下载 `bge-small-zh-v1.5` 到该目录；确认 `local_files_only=True` |
| 维度不匹配报错 | 换过嵌入模型未重建索引 | 删除 `kb/index/`，重跑 `build_kb.py`，同步更新 `manifest.embedding_dim` |

### 4.2 资源不足

- **内存不足/进程被杀**：换 3B Q4 或更低量化；关闭其他程序。注意数字人图像/视频模型也占显存。
- **显存不足（vLLM/GPU）**：降 `--max-model-len`、换小模型、改 dtype。
- **ctx 超限**：`--ctx-size 8192`，减小 `TOP_K_FINAL`，或截断正文块（模板块不得截断）。

### 4.3 服务未启动 / 超时

```bash
curl -s http://127.0.0.1:11434/api/tags
netstat -ano | findstr :11434
```

- 服务未启动：前台运行 `ollama serve` 看日志。
- 请求超时：`offline_rag.py` 中 `timeout=120` 可调到 `300`；CPU 推理慢属正常。若一直超时，检查模型是否过大或机器负载过高。
- 首次加载慢：权重首次装载需数十秒，加载后常驻，后续会快。

### 4.4 输出异常

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `finish_reason == "length"` | `max_tokens` 小或上下文过长 | 调大到 1024；按 `SKILL.md` §9.4 分块输出 |
| 中文不通顺 | 模型中文能力弱 | 换 Qwen / GLM 等中文模型 |
| 答案重复啰嗦 | 缺重复惩罚 | 加 `repeat_penalty=1.1` |
| 编造手册外内容 | system 约束不足或阈值过低 | 转 `21` §2.2、§2.3 |
| 合规题没有提示 | 合规强召回未触发 | 检查 `COMPLIANCE_KEYWORDS` 是否覆盖提问用词；确认 `11-compliance-and-risk.md` 已入索引 |
| 【来源】缺失 | 后处理未执行 | 检查 `postprocess()` 是否调用；确认 `meta.json` 存在 |
| 页码差 1 | 误用了别的技能的 PDF 偏移规则 | 本包印刷页 = PDF 页，**不做任何换算** |
| `[S1]` 没带章号 | 模型忽略约束 | 在 system 强化，并在后处理检测裸 `[S` |

## 5. 索引问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `faiss.index` 读取失败 | 文件缺失/损坏或维度不符 | 重跑 `build_kb.py`；确认维度 512 |
| 索引过期警告 | 事实源被修改 | 重新建库；不要在过期索引上评估准确性 |
| 检索结果为空 | 阈值过高或 BM25 未加载 | 降到 `0.25`；确认 `bm25.pkl` 存在 |
| 模板被切半 | 分块逻辑切了 `template` 块 | 检查 `chunk_segments()` 的不可切分清单（`19` §4） |
| 页码锚点提取为 None | 标题格式变化 | 检查 `HEAD_RE` 是否仍匹配 `〔印刷页 N〕` |
| 统计数量对不上 | 包内容更新 | 以实际为准，更新 `manifest.counts`，不要硬编码旧数字 |

## 6. 最小复现与反馈

排查无果时用 `20` §4 三条命令做最小复现，并收集：

- 操作系统与架构、Python 版本、内存与显卡。
- 本地服务名称、模型名、量化等级、端口。
- `kb/manifest.json` 内容（隐去敏感路径）。
- 完整报错 traceback 与发生环节（建库 / 检索 / 生成 / 后处理）。
- 已尝试的排查步骤与结果。

反馈前检查日志与配置中是否含个人信息或内部路径，必要时脱敏（沿用手册对反馈材料的要求）。
