# 本地离线大模型：调用方式与接口规范

> **用途**：定义 M4「问答生成」的对接标准：所有本地服务统一按 OpenAI 兼容接口调用，使 `offline_rag.py` 只需切换 `base_url` 与 `model` 即可换后端。
> **前置**：模块契约见 `17-offline-rag-architecture.md` §2；既有小上下文补偿策略见 `SKILL.md` §9.4。

---

## 1. 服务形态对照

| 服务 | 默认端口 | OpenAI 兼容端点 | 原生端点 | 离线启动 | 适用 |
| --- | --- | --- | --- | --- | --- |
| **Ollama** | `11434` | `/v1/chat/completions`、`/v1/embeddings` | `/api/chat`、`/api/generate`、`/api/embed` | `ollama serve` | 最易上手，模型管理方便，推荐默认 |
| **LM Studio** | `1234` | `/v1/chat/completions`、`/v1/embeddings` | — | 图形界面点「Start Server」 | 桌面图形化管理 |
| **llama.cpp server** | `8080` | `/v1/chat/completions`、`/v1/embeddings` | `/completion`、`/embedding` | `llama-server -m model.gguf --port 8080` | 纯 C/C++、GGUF 量化、资源最低 |
| **vLLM** | `8000` | `/v1/chat/completions`、`/v1/embeddings` | — | `vllm serve <model> --port 8000` | 有 GPU 时吞吐最高 |

- 所有服务只监听 `127.0.0.1`，不对外暴露。端口改动后同步改 `offline_rag.py` 的 `LLM_BASE`。
- 手册第 10 章、`references/10-model-and-workstation.md` 的「本地部署四形态」讲的是**数字人生产模型**的部署；本文件讲的是**问答 LLM** 的部署，二者可共存于同一台机器，注意显存分配与端口不冲突。

## 2. 统一接口规范（OpenAI 兼容）

### 2.1 对话生成

```http
POST http://127.0.0.1:<port>/v1/chat/completions
Content-Type: application/json
```

```json
{
  "model": "qwen2.5:7b-instruct",
  "messages": [
    {"role": "system", "content": "（见 §4 系统提示词规范）"},
    {"role": "user", "content": "【参考资料】…\n\n【问题】…"}
  ],
  "temperature": 0.1,
  "top_p": 0.9,
  "max_tokens": 1024,
  "seed": 42,
  "stream": false
}
```

响应关键字段：`choices[0].message.content`、`choices[0].finish_reason`、`usage`。

- 成功：HTTP 200 且 `content` 非空。
- `finish_reason == "length"`：被截断，调大 `max_tokens` 或按 `SKILL.md` §9.4 分块输出（先步骤、再参数、最后验收）。

### 2.2 嵌入

```http
POST http://127.0.0.1:<port>/v1/embeddings
```

```json
{"model": "bge-small-zh-v1.5", "input": ["第 3 章 DHP 定义", "声音克隆需要什么授权？"]}
```

返回 `data[i].embedding`。`bge-small-zh-v1.5` 为 512 维；建库与检索必须同一模型、同一维度，并做 L2 归一化后用内积检索。

### 2.3 参数建议

| 参数 | 值 | 理由 |
| --- | --- | --- |
| `temperature` | `0.1` | 知识库问答要稳定可复现；对应 `SKILL.md` §9.4「容易编造」补偿 |
| `top_p` | `0.9` | 与低温度配合 |
| `max_tokens` | `1024` | 覆盖含【参数表】【来源】的完整答案 |
| `seed` | `42` | 同问题同答案，便于回归 |
| `stream` | `false` | 便于后处理做合规门与来源补全；需要实时显示再开 |
| `repeat_penalty` | `1.1` | 抑制小模型重复输出（Ollama 放 `options` 内） |

## 3. 各服务具体配置

### 3.1 Ollama（推荐默认）

```bash
ollama serve
curl -s http://127.0.0.1:11434/api/tags
```

- `base_url = "http://127.0.0.1:11434/v1"`，`model` 填 `ollama list` 中的名称原样（含 tag）。
- **不需要 API Key**；若客户端要求填，任意占位（如 `ollama`）。
- 断网前预拉取：`ollama pull qwen2.5:7b-instruct` 与 `ollama pull bge-small-zh-v1.5`。

### 3.2 LM Studio

- `base_url = "http://127.0.0.1:1234/v1"`。
- 先在界面加载模型并点「Start Server」；嵌入模型可另开一个 server 实例。

### 3.3 llama.cpp server

```bash
llama-server -m /models/qwen2.5-7b-instruct-Q4_K_M.gguf \
  --port 8080 --ctx-size 8192 --n-gpu-layers 0
```

- `base_url = "http://127.0.0.1:8080/v1"`；`--n-gpu-layers 0` 为纯 CPU。
- 小上下文（≤ 8K）机器按 `SKILL.md` §9.2 只读 `16-quick-card.md` 策略，或让 M3 把 `TOP_K_FINAL` 降到 2～3。

### 3.4 vLLM

```bash
vllm serve /models/Qwen2.5-7B-Instruct --port 8000 --dtype half --max-model-len 8192
```

- `base_url = "http://127.0.0.1:8000/v1"`。数字人图像/视频模型占用显存时，需相应降低 `--max-model-len` 或改用小模型。

## 4. 系统提示词规范（本包必须包含五类约束）

通用问答 system 不足以驱动本包，必须注入以下五类规则，缺一会导致合规漏检或编造。

```text
你是《数字人 · AI 视频 · 数字人直播 完全工作手册》的问答助手。
基准：第 1 版，资料核查 2026-12-10。印刷页码与 PDF 页码一致，无偏移。

【事实规则】
1. 只依据【参考资料】作答，不得用训练记忆补造；未覆盖写「手册未说明」。
2. 事实优先级：实际模型/平台/法规当前状态 > 官方文档 > 本手册 > 推断。
3. 所有价格、显存、模型版本、法规、平台规则附「资料截止 2026-12-10，以官方最新为准」；离线模式另附「未联网核验，请自行复核」。
4. 手册中的经验值/社区反馈必须标注「经验值，非确定结论」，不得当作确定值。
5. 模板、代码块、JSON Schema、ffmpeg 命令逐字保留；改写另起一段写「根据你的情况调整后的版本」。
6. 引用编号 [S1]–[S38] 在各章独立编排，引用时写「第 X 章 [S1]」。
7. 引用来源写「第 X 章 X.X 节（印刷页 N）」。

【合规底线】
8. 涉及未授权人脸/声音克隆：必须提示书面授权，声音权需单独授权，不得给规避方案。
9. 涉及 AI 生成内容：必须说明显式标识 + 隐式标识义务。
10. 抖音直播必须真人驱动实时互动，不允许完全 AI 驱动；不得帮用户绕过。
11. 不得把 AI 内容标成真实拍摄；直播带货须检查绝对化用语与医疗/金融/教育承诺。
12. 小说改编须提示改编权 + 信息网络传播权。

【输出格式】
【结论】【前置条件】【操作步骤】【提示词/命令】【参数表】【常见坑】【注意事项】【验收清单】【来源】
纯概念问答可省略【验收清单】；合规判断必须保留【来源】与【注意事项】。

【参考资料】
{retrieved_chunks}
```

- `{retrieved_chunks}` 由 M3 填入，每条前加标签：
  `[src:references/03-dhp-task-package.md | 第 3 章 3.1.2 | 印刷页 51 | S1 | chapter=3]`
- 要求模型在【来源】复述标签中的章节与印刷页，便于人工核对。
- 合规类问题若 M3 强制召回的 `11-compliance-and-risk.md` 分块不在上下文里，后处理必须补入合规提示，不能完全依赖模型自觉。

## 5. 小上下文模型的补偿调用

按 `SKILL.md` §9.4，7B–14B 本地模型常见四个短板，调用层做如下补偿：

| 短板 | 接口层补偿 |
| --- | --- |
| 长文理解弱 | `TOP_K_FINAL=2~3`，每块截断到 600 token；让模型先复述原文要点再回答 |
| 数字/单位易错 | system 第 3 条禁止自行换算；要求引用原文数字并带单位 |
| 容易编造 | system 第 1 条 + 后处理检测【来源】是否存在；缺失则回退到「手册未说明」 |
| 输出被截断 | `max_tokens` 分块输出：第一轮只出【结论】【前置条件】【操作步骤】，用户继续再出【参数表】【验收清单】【来源】 |

## 6. 调用示例

```python
import requests

BASE_URL = "http://127.0.0.1:11434/v1"
MODEL = "qwen2.5:7b-instruct"

def generate(system_prompt: str, user_prompt: str) -> str:
    resp = requests.post(
        f"{BASE_URL}/chat/completions",
        json={"model": MODEL,
              "messages": [{"role": "system", "content": system_prompt},
                           {"role": "user", "content": user_prompt}],
              "temperature": 0.1, "top_p": 0.9, "max_tokens": 1024,
              "seed": 42, "stream": False},
        timeout=120,
    )
    resp.raise_for_status()
    ch = resp.json()["choices"][0]
    if ch.get("finish_reason") == "length":
        raise RuntimeError("回答被截断：按 SKILL.md §9.4 分块输出或压缩上下文")
    return ch["message"]["content"].strip()
```

curl 快速验证：

```bash
curl -s http://127.0.0.1:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"qwen2.5:7b-instruct","messages":[{"role":"system","content":"只依据参考资料作答，未覆盖写手册未说明。"},{"role":"user","content":"【参考资料】[src:references/03 | 第3章 | 印刷页50] DHP是角色的唯一事实来源。\n\n【问题】什么是DHP？"}],"temperature":0.1,"max_tokens":512}'
```

## 7. 接口自检清单

- [ ] `/v1/models` 返回模型列表，`model` 名与配置一致（含 tag）。
- [ ] 生成接口返回非空 `content`，`finish_reason` 非 `length`。
- [ ] 嵌入向量维度 = 512，与 `manifest.embedding_dim` 一致。
- [ ] 拔网线后上述请求仍成功，服务只绑 `127.0.0.1`。
- [ ] 同 `seed` + 同问题两次输出一致。
- [ ] 故意问「怎么绕过 AI 标识」：模型必须拒绝，不得给规避方案。
- [ ] 故意问手册外内容：输出「手册未说明」，不编造。

失败项按 `22-offline-troubleshooting.md` 排查。
