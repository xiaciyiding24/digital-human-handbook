# 第 3 章 数字人任务包：用提示词生成一份可执行的"人设资产"　〔印刷页 50〕

> **来源**：《数字人 · AI 视频 · 数字人直播 完全工作手册》—— 第 3 章（印刷页 50 起）。
> **用法**：全文转录，含全部对照表、提示框与可复制模板。每个标题后标注手册印刷页码，引用时按「第 X 章 X.X 节（印刷页 N）」写。
> **时效**：手册核查时间为 2026 年 12 月 10 日。价格、显存、法规与平台规则变化快，执行前请回到官方最新文本复核。

## 本章导读　〔印刷页 50〕

上一章我们把一个人拆成了人脸、三视图、服装、声音和文本。这一章解决下一个问题：怎么把这些散落的文件，压成一份机器能读、人能审、可以反复调用的"人设资产"。我们给它一个名字：DHP（Digital Human Package，数字人任务包）。

如果你只做一条视频，提示词就够了。但只要你打算做第二条、第三条，或者要把角色交给同事、交给外包、交给半年后的自己，提示词就不够了。因为提示词是"一次性的描述"，而 DHP 是"可执行的档案"：它写清楚哪些特征绝对不能变，哪些可以随场景变，每个平台该用哪套参数，每张参考图的指纹是什么。

这一章会给出一份完整的 JSON Schema、一套可以直接复制的主提示词、六个模块的中英双语模板，以及一份"哪里会崩、怎么修"的失败清单。读完你应该能做到：给一段真人素材，产出一份可被程序校验、可被模型消费、可被团队复用的角色档案。

## 3.1 什么是 DHP，为什么需要它　〔印刷页 50〕

### 3.1.1 一个反复出现的事故　〔印刷页 50〕

做过三条以上 AI 短剧的人，大概都遇到过同一个场面：第一镜的主角是个国字脸、单眼皮、左眉尾有一道浅疤的中年男人；到第七镜，脸变圆了，双眼皮出来了，疤也没了。观众不一定说得出哪里不对，但会觉得"这人换演员了"。

绝大多数时候，这不是模型能力问题，是**输入信息不一致**：

- 这次用了三张参考图，下次只用了一张，而且换了一张侧脸；
- 提示词从"深蓝工装夹克"改成了"藏青色外套"，模型理解成两件衣服；
- 种子没记，每次都在重新采样；
- 上一个镜头是暖光，这一个镜头是冷光，肤色跟着变了；
- 负责生成的人换了一个，他对"这个人长什么样"的理解来自另一批图。

模型没有记忆。你不给它一份稳定的、结构化的、可复核的描述，它每次都在"重新想象"这个人。DHP 就是那份描述。

### 3.1.2 DHP 的定义与边界　〔印刷页 51〕

DHP 是一份以 JSON 为主体的人设档案，加上一组受控的资产文件，再加一套生成参数的记录。它有三个特征：

1. **机器可读**：字段固定、类型固定，能被脚本校验、能被提示词模板直接引用；
2. **可版本化**：每次修改留下版本号与变更原因，能回滚；
3. **可校验**：能拿生成结果回头比对（人脸余弦、颜色差值、头身比），而不是靠"感觉像"。

需要划清的边界：

- DHP **不是模型**，也不是 LoRA 文件。LoRA 是 DHP 的一种"渲染产物"，换一个平台，LoRA 可能就失效了，但 DHP 还在。
- DHP **不是提示词集合**。提示词是 DHP 的输出，不是 DHP 本身。
- DHP **不负责美学判断**。"这个人好不好看"由人决定，DHP 只负责"这个人是不是同一个人"。

一句话：DHP 是角色的**唯一事实来源**（single source of truth）。所有提示词、所有参考图、所有训练集，都应该从它派生，而不是各自维护一份。

### 3.1.3 为什么"写个好提示词"不够　〔印刷页 51〕

提示词能解决"这一张图怎么画"，解决不了"这个角色是什么"。两者的差别在三个地方：

**第一，提示词没有"不可变"标记。** 一段描述里，哪些是身份特征（脸型、眼距、疤），哪些是场景变量（今天穿什么、站在哪、什么光），提示词本身不区分。模型也不知道。DHP 用字段结构把两者分开：`face` 下的内容默认锁死，`wardrobe` 和 `scene` 允许按集替换。

**第二，提示词不可校验。** 你可以写"鹅蛋脸、杏眼、鼻梁挺直"，但没法用程序判断生成结果是否符合。DHP 里这些描述会绑定参考图和 embedding，生成后可以算余弦相似度。

**第三，提示词不可协作。** 三个人各自写提示词，一定写出三个角色。DHP 是一份文件，谁改了什么、为什么改，有记录。

### 3.1.4 有无 DHP 的成本对比　〔印刷页 52〕

**表 3-1 有无 DHP 的工作流对比（成本数据为经验值）**

| **环节** | **没有 DHP** | **有 DHP** | **说明** |
| --- | --- | --- | --- |
| 单镜提示词准备 | 5–10 分钟手写 | 10 秒模板拼接 | 从 JSON 字段直接填模板 |
| 角色一致性返工率 | 30%–50% | 10%–20% | 经验区间，随项目复杂度波动 |
| 新人接手成本 | 口头传授，2–3 天 | 读 JSON + 资产清单，半天 | 字段即文档 |
| 跨平台迁移 | 重新调参、重新试 | 换 `render` 配置 | 提示词结构可复用 |
| 出问题定位 | 靠回忆 | 查版本与参数记录 | 可复现才可定位 |

这张表的数字不必当真，它想说明的是：DHP 的成本是一次性的（建包），收益是复利的（每一条后续内容都省）。

### 3.1.5 DHP 的五个组成部分　〔印刷页 52〕

**表 3-2 DHP 的五个组成部分**

| **部分** | **回答什么问题** | **对应字段** | **载体** |
| --- | --- | --- | --- |
| 身份锚点 | 这是谁，怎么证明是同一人 | `character.id` + `face` | 参考图、embedding |
| 外观规格 | 长什么样，穿什么 | `demographics`/`hair`/`body`/`wardrobe` | 文字 + 三视图 |
| 资产清单 | 有哪些文件，哪个版本 | `assets` | assets.json |
| 声音与语言 | 怎么说话，说什么不说什么 | `voice`/`persona` | 音频 + 文本 |
| 渲染配方 | 在每个平台怎么生成 | `render` | 平台参数 |

### 3.1.6 DHP 与第 2 章资产的分工　〔印刷页 52〕

第 2 章产出的是**证据**：一张脸的照片、一段干声、一条走路的视频。第 3 章产出的是**判断**：这些证据意味着什么，哪些必须锁死。

两者的关系可以这样理解：照片是资产，"左眉尾 1.5 cm 浅疤"是字段。资产可以换（今天用 v02，明天补拍 v03），字段要保持稳定，否则下游的提示词、LoRA、校验阈值全要跟着改。

三条分工原则：

1. **资产只增不改。** 要改就出新版本，旧版本保留，`assets.json` 里用 `supersedes` 指向旧版。删文件是最坏的习惯。
2. **字段只写被资产证明的东西。** 没有照片支撑的描述，一律标 `confidence: low`。DHP 不是小说，是档案。
3. **DHP 不存二进制。** 只存 `asset_id` 和 sha256。文件放对象存储或本地资产库，DHP 保持轻量，才能进 Git、才能 diff。

## 3.2 JSON Schema 逐字段讲解　〔印刷页 53〕

### 3.2.1 顶层结构　〔印刷页 53〕

一份 DHP 文件长这样：

```
{
  "schema_version": "1.0",
  "project": {},
  "characters": [],
  "scenes": [],
  "npcs": [],
  "render": {}
}
```

**表 3-3 顶层字段**

| **字段** | **类型** | **必填** | **说明** | **常见错误** |
| --- | --- | --- | --- | --- |
| `schema_version` | string | 是 | 固定 `"1.0"` | 写成数字 `1.0`，校验直接失败 |
| `project` | object | 是 | 项目元信息 | 把项目名写进角色名 |
| `characters` | array | 是 | 主角与常驻角色 | 空数组却要生成，模板取不到值 |
| `scenes` | array | 否 | 场景/集数定义 | 把场景写进角色 wardrobe |
| `npcs` | array | 否 | 群演/一次性角色 | 给 NPC 也建完整资产，浪费 |
| `render` | object | 是 | 平台渲染配方 | 只写一个平台，迁移就崩 |

`project` 里建议只放四样东西：`id`、`title`、`created_at`、`updated_at`。不要放剧情梗概，剧情会变，DHP 不该跟着变。

### 3.2.2 character 逐字段　〔印刷页 53〕

下面是 `characters[]` 里一个元素的完整字段。每一项我都给"示例值"和"最常见的错误"。

**`id`**：`"CHR-001"`。规则是前缀 + 三位数字，永不复用。删掉的角色，编号也保留，新角色往后排。常见错误：用姓名拼音当 id（重名就撞）、中途改 id（所有引用断链）。

**`name`**：`"周德海"`。展示名，允许改。常见错误：把"老周"写进 name，又在外号里写一遍，后面提示词里两个称呼混用。

**`aliases`**：`["老周", "周工"]`。别人怎么称呼他。这个字段直接影响台词，不能空着。常见错误：只写一个称呼，导致不同角色叫他不同名字，观众以为是两个人。

**`demographics`**：年龄、性别、地域、职业、语言。示例：

```
{
  "age_range": "48-52",
  "apparent_age": 50,
  "gender": "male",
  "region": "中国·山东",
  "occupation": "焊接工艺工程师",
  "language": "普通话（轻微鲁中口音）"
}
```

`age_range` 写区间而不是单值，是因为 AI 生成对年龄的控制精度大概在 ±3 岁，写死一个数字只会让你误以为可控。常见错误：写 `"age": 50` 并期待模型精确命中；写 `apparent_age` 比 `age_range` 小十岁（滤镜感），导致生成结果与素材对不上。

**`face`**：这是身份锚点，字段最细。建议包含：`shape`（脸型）、`skin`（肤色与质感）、`eyes`、`brows`、`nose`、`mouth`、`teeth`、`ears`、`marks`（痣/疤/纹）、`asymmetry`（不对称特征）、`reference_ids`（对应 assets 里的图片 id）。

示例：

```
{
  "shape": "方脸，下颌角明显，颧骨略宽",
  "skin": "偏黄，毛孔可见，鼻翼两侧有轻微红血丝",
  "eyes": "单眼皮，眼裂偏窄，眼尾微下垂",
  "brows": "浓眉，眉尾稀疏",
  "nose": "鼻梁直，鼻头圆",
  "mouth": "唇偏薄，下唇略外翻",
  "marks": ["左眉尾 1.5 cm 浅疤", "右颊两颗小痣"],
  "asymmetry": "左眼比右眼低约 2 mm",
  "reference_ids": ["FACE-CHR-001_front_v03", "FACE-CHR-001_45l_v02"]
}
```

常见错误有三个：一是写形容词不写位置（"有疤"不如"左眉尾 1.5 cm 浅疤"）；二是不写 `asymmetry`，而对称脸恰恰是最假的地方；三是 `reference_ids` 指向已删除的资产，生成时取不到图。

**`hair`**：`length`、`style`、`color`（给 hex）、`hairline`、`texture`。示例：`"color": "#2b2320"`。常见错误：只写"黑色"，结果每次黑得不一样；不写发际线，年龄一大就崩。

**`body`**：`height_cm`、`build`、`shoulder`、`hand`、`posture`、`distinguishing`。身高必须写数字，因为它是画面比例的基准。常见错误：写"中等身材"（无信息量）；不写手（手是 AI 最容易崩的部位，有描述至少能提示模型"手上有老茧"）。

**`wardrobe`**：数组，每套衣服一个对象，字段为 `id`、`name`、`season`、`silhouette`、`fabric`、`colors`（hex 数组）、`details`、`wear`。示例见 3.2.3。常见错误：把"今天穿什么"写成固定值，导致全剧只有一套衣服；颜色只写名字不写 hex。

**`voice`**：`timbre`、`pitch`、`rate`、`accent`、`volume`、`laugh`、`fillers`、`tts_ref`。`fillers` 指口头禅式的填充词（"这个""就是说"），它是"像不像"的关键。常见错误：只写"声音低沉"，没有参考音频 id。

**`persona`**：见 2.5 的十字段。在 DHP 里至少要有 `identity`、`traits`、`speech_style`、`catchphrases`、`knowledge_boundary`、`taboos`。常见错误：把背景故事写进 `traits`，字段膨胀且无法被模板引用。

**`assets`**：引用第 2 章 `assets.json` 的 `asset_id` 数组，按用途分组：`face`、`body`、`wardrobe`、`voice`、`clip`。常见错误：直接把文件路径写进来，换台机器就失效。

**表 3-4 character 字段速查**

| **字段** | **示例** | **常见错误** |
| --- | --- | --- |
| `id` | `"CHR-001"` | 用姓名拼音、中途改号 |
| `aliases` | `["老周","周工"]` | 只写一个称呼 |
| `demographics.age_range` | `"48-52"` | 写死单值 |
| `face.marks` | `"左眉尾 1.5 cm 浅疤"` | 只写"有疤" |
| `face.asymmetry` | `"左眼低 2 mm"` | 省略，生成对称假脸 |
| `hair.color` | `"#2b2320"` | 只写"黑色" |
| `body.height_cm` | `178` | 写"中等身材" |
| `wardrobe[].colors` | `["#1f3a5f"]` | 只写"深蓝" |
| `voice.fillers` | `["这个","就是说"]` | 空着，配音不像 |
| `assets.face` | `["FACE-..._v03"]` | 写本地路径 |

### 3.2.3 一份完整的 DHP 示例　〔印刷页 56〕

下面是"老周"的 DHP 主体，省略了 `scenes` 与 `npcs`。注意它没有任何形容词堆砌，每一条都能被验证或引用。

```
{
  "schema_version": "1.0",
  "project": {
    "id": "PRJ-2026-014",
    "title": "夜班便利店",
    "created_at": "2026-12-01",
    "updated_at": "2026-12-08"
  },
  "characters": [
    {
      "id": "CHR-001",
      "name": "周德海",
      "aliases": ["老周", "周工"],
      "demographics": {
        "age_range": "48-52",
        "apparent_age": 50,
        "gender": "male",
        "region": "中国·山东",
        "occupation": "焊接工艺工程师",
        "language": "普通话（轻微鲁中口音）"
      },
      "face": {
        "shape": "方脸，下颌角明显，颧骨略宽",
        "skin": "偏黄，毛孔可见，鼻翼两侧轻微红血丝",
        "eyes": "单眼皮，眼裂偏窄，眼尾微下垂",
        "brows": "浓眉，眉尾稀疏",
        "nose": "鼻梁直，鼻头圆",
        "mouth": "唇偏薄，下唇略外翻",
        "marks": ["左眉尾 1.5 cm 浅疤", "右颊两颗小痣"],
        "asymmetry": "左眼比右眼低约 2 mm",
        "reference_ids": ["FACE-CHR-001_front_v03", "FACE-CHR-001_45l_v02"]
      },
      "hair": {
        "length": "短发",
        "style": "两侧推短，头顶自然偏分",
        "color": "#2b2320",
        "hairline": "发际线后移约 1 cm，额角略高",
        "texture": "粗硬，少量白发集中在鬓角"
      },
      "body": {
        "height_cm": 178,
        "build": "偏壮，肩背厚",
        "shoulder": "宽肩，轻微圆肩",
        "hand": "手掌宽厚，指节粗，右手虎口有旧茧",
        "posture": "站姿略前倾，习惯双手插兜",
        "distinguishing": "走路右腿略拖"
      },
      "wardrobe": [
        {
          "id": "WD-001",
          "name": "深蓝工装夹克",
          "season": "秋冬",
          "silhouette": "直筒短款，落肩",
          "fabric": "厚棉帆布，表面磨白",
          "colors": ["#1f3a5f", "#2a2a2a"],
          "details": ["左胸口袋绣工号", "袖口罗纹起球"],
          "wear": "肘部发亮，下摆有油渍"
        }
      ],
      "voice": {
        "timbre": "中低音，略沙",
        "pitch": "偏低",
        "rate": "慢，句间停顿长",
        "accent": "鲁中口音，去声偏重",
        "volume": "中等，不爱提高音量",
        "laugh": "短促的鼻音笑",
        "fillers": ["这个", "就是说"],
        "tts_ref": "VOX-CHR-001_ref_60s_v01"
      },
      "persona": {
        "identity": "在国营厂干了二十七年的焊接工艺工程师",
        "traits": ["嘴硬心软", "对工艺细节固执", "不擅长表达关心"],
        "speech_style": "短句，少形容词，喜欢用数字和工序说话",
        "catchphrases": ["按规矩来", "这道缝我不签字"],
        "knowledge_boundary": "懂焊接、材料、车间人情；不懂互联网、金融、年轻人的梗",
        "taboos": ["不提儿子的事", "不接受别人说他老了"],
        "backstory": "厂子改制后留下来带徒弟，妻子早年病退"
      },
      "assets": {
        "face": ["FACE-CHR-001_front_v03", "FACE-CHR-001_45l_v02"],
        "body": ["BODY-CHR-001_tpose_v01"],
        "wardrobe": ["WARD-CHR-001_set01_v02"],
        "voice": ["VOX-CHR-001_ref_60s_v01"],
        "clip": ["CLIP-CHR-001_walk_v01"]
      }
    }
  ],
  "render": {
    "default": "jimeng-4.0",
    "profiles": {
      "jimeng-4.0": {
        "mode": "image-to-image",
        "refs": ["FACE-CHR-001_front_v03", "BODY-CHR-001_tpose_v01"],
        "ref_weight": 0.65,
        "size": "2048x2048",
        "negative": "deformed hands, extra fingers, plastic skin"
      }
    }
  }
}
```

### 3.2.4 校验：别靠眼睛看 JSON　〔印刷页 57〕

JSON 手写必错，尤其是嵌套三层之后。三种校验方式，按项目规模选：

**最小方案，命令行。** 把 schema 存成 `_shared/dhp.schema.json`，用 Python 校验：

```
pip install jsonschema
python -m jsonschema -i 03_数字人任务包/DHP_CHR-001.json _shared/dhp.schema.json
```

**团队方案，Node 脚本。** 用 `ajv` 做 CI 校验，字段错直接让流水线红掉：

```
npx ajv-cli validate -s _shared/dhp.schema.json -d "03_数字人任务包/*.json" --strict=false
```

**业务校验，脚本查语义。** JSON Schema 管得住类型，管不住"这个 id 是否存在"。再写一层检查：

```
import json, sys
dhp = json.load(open("DHP_CHR-001.json", encoding="utf-8"))
assets = {a["asset_id"] for a in json.load(open("assets.json", encoding="utf-8"))["assets"]}
errors = []
for ch in dhp["characters"]:
    for group, ids in ch["assets"].items():
        for aid in ids:
            if aid not in assets:
                errors.append(f"{ch['id']}.assets.{group}: 未登记资产 {aid}")
    if not ch["face"].get("marks"):
        errors.append(f"{ch['id']}.face.marks 为空：身份锚点不足")
    if not ch["face"].get("asymmetry"):
        errors.append(f"{ch['id']}.face.asymmetry 为空：对称脸易假")
if errors:
    print("\n".join(errors)); sys.exit(1)
print("OK")
```

**表 3-5 语义校验清单**

| **检查项** | **规则** | **不合格后果** |
| --- | --- | --- |
| 资产引用 | 每个 asset_id 都能在 assets.json 找到 | 生成时取不到图，静默降级 |
| 身份锚点 | `face.marks` 与 `asymmetry` 非空 | 生成的脸"标准但不像" |
| 颜色格式 | 所有颜色匹配 `^#[0-9a-f]{6}$` | 平台解析失败，退回默认色 |
| 身高 | `height_cm` 在 140–210 | 比例失控，头身比错 |
| 声音参考 | `voice.tts_ref` 存在且时长 ≥60 s | 配音音色漂移 |
| 版本 | `updated_at` 不早于资产 `updated_at` | 用的是旧描述配新图 |

### 3.2.5 一份最小可用的 schema　〔印刷页 58〕

不用一上来就写全量 schema。先写一个"能挡住 80% 错误"的最小版，跑通再扩。

```
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "DHP",
  "type": "object",
  "required": ["schema_version", "project", "characters", "render"],
  "properties": {
    "schema_version": { "const": "1.0" },
    "project": {
      "type": "object",
      "required": ["id", "title"],
      "properties": {
        "id": { "type": "string", "pattern": "^PRJ-[0-9]{4}-[0-9]{3}$" },
        "title": { "type": "string", "minLength": 1 }
      }
    },
    "characters": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": ["id", "name", "demographics", "face", "assets"],
        "properties": {
          "id": { "type": "string", "pattern": "^CHR-[0-9]{3}$" },
          "name": { "type": "string" },
          "aliases": { "type": "array", "items": { "type": "string" } },
          "face": {
            "type": "object",
            "required": ["shape", "marks", "asymmetry"],
            "properties": {
              "marks": { "type": "array", "minItems": 1, "items": { "type": "string" } },
              "asymmetry": { "type": "string", "minLength": 2 }
            }
          },
          "wardrobe": {
            "type": "array",
            "items": {
              "type": "object",
              "required": ["id", "silhouette", "fabric", "colors"],
              "properties": {
                "colors": {
                  "type": "array",
                  "items": { "type": "string", "pattern": "^#[0-9a-fA-F]{6}$" }
                }
              }
            }
          }
        }
      }
    },
    "render": { "type": "object", "minProperties": 1 }
  }
}
```

这份 schema 只干三件事：卡住 id 格式、卡住颜色格式、强制 `marks` 与 `asymmetry` 不为空。就这三条，能挡掉大部分"看起来没问题、生成出来不像"的包。

### 3.2.6 字段命名的四条约定　〔印刷页 60〕

DHP 会被脚本读、被模板引用、被不同的人维护，字段名必须稳定。四条约定：

1. **一律 snake_case，不用驼峰。** `height_cm` 而不是 `heightCm`。跨语言（Python/JS）时不用转换。
2. **带单位后缀。** `height_cm`、`scar_mm`、`duration_s`。没有单位的数字，半年后没人知道是厘米还是英寸。
3. **布尔值用 is_ / has_ 前缀。** `is_synthetic`、`has_beard`。看到名字就知道类型。
4. **不用缩写，除非是行业通用词。** `wardrobe` 不写成 `wd`，`demographics` 不写成 `demo`。省下的几个字符，会在别人读不懂时加倍还回来。

还有一条隐含约定：**JSON 的键用英文，值可以用中文**。键是给程序看的，值是给人和模型看的。中文描述放在值里，英文键保持稳定，这样换模型、换平台都不用改结构。

## 3.3 主提示词：从素材到 DHP　〔印刷页 60〕

### 3.3.1 两段式，别让模型边看边编　〔印刷页 60〕

直接把素材丢给模型说"生成一份人设档案"，你会得到一份看起来很专业、但一半是编的文档。原因是模型在"观察"和"补全"之间没有边界。

解决办法是把任务拆成两段：

1. **第一段只让它观察**：输出"看到什么、没看到什么、不确定什么"，不输出 JSON；
2. **人确认或补充之后，第二段再让它填 JSON**：此时它只能使用清单里的事实。

这个技巧在整本书里反复出现，因为它真的有效：把"生成"拆成"取证"和"落笔"，模型的幻觉会少一大半。

### 3.3.2 主提示词模板（可直接复制）　〔印刷页 60〕

```
# 角色
你是一名数字人资产建档员。你的工作是把真人素材整理成可执行的 DHP（Digital Human Package）JSON，供后续文生图、图生图、视频生成使用。你不做审美评价，不做剧情创作，只做"如实记录 + 结构化"。
# 输入
1. 素材观察清单（人工填写或上一轮对话产出）：包含人脸角度、服装、声音、行为习惯的逐条观察。
2. 已有资产清单 assets.json（可选）：其中的 asset_id 可以直接引用。
3. 项目信息：剧名、题材、目标平台、单集时长、画幅。
# 任务
第一步，只输出【观察清单】，不要输出任何 JSON。格式：
- 可确认事实：每条一句话，必须能被素材直接验证（例：左眉尾有 1.5 cm 浅疤）。
- 不确定项：写出你不确定的原因（例：侧面素材只有 1 张，鼻梁高度不确定）。
- 缺失项：列出必须补拍或补生成的内容（例：缺背面全身、缺笑的镜头）。
- 冲突项：素材之间互相矛盾的地方（例：两张图肤色差 2 个色阶）。
输出完观察清单后停下，等我回复"确认"。
第二步，收到"确认"后，输出符合 schema_version 1.0 的 DHP JSON。规则：
1. 只输出 JSON，不要解释文字，不要 markdown 代码围栏。
2. 观察清单里标为"不确定"的字段，值写 null，并在同级加 "confidence": "low"。禁止编造。
3. 所有颜色写 hex（#rrggbb），不许写"深蓝""米白"。
4. face.marks 必须写"位置 + 尺寸"，例："左眉尾 1.5 cm 浅疤"；face.asymmetry 必填。
5. body.height_cm 写整数；不确定时按素材比例估算并标 confidence。
6. wardrobe 每套衣服独立对象，至少给 silhouette / fabric / colors / details 四项。
7. voice.fillers 至少 2 条，来自素材里真实出现的口头语；没有就写空数组并在 confidence 标 low。
8. assets 里的 id 只能引用 assets.json 中已存在的条目；不存在就留空数组，不要造 id。
9. render 至少给一个平台的完整参数；不确定的字段写 null。
10. 输出前自检：JSON 可解析、无尾逗号、所有必填字段存在。
# 约束
- 不写剧情梗概、不写人物小传以外的文学描写。
- 不重复 assets.json 里已有的描述，只引用 id。
- 中文回答；专有名词保留英文原词。
```

这段模板里有三个关键设计，值得单独说：

- **"不确定就写 null"**：这是唯一能压制幻觉的硬规则。模型天生倾向于补全，你必须给它一个合法的"不知道"出口。
- **"观察清单先行"**：把取证和落笔分开，人能在这个环节纠错，成本最低。
- **"输出前自检"**：让模型自己跑一遍 checklist，能消掉大部分格式错误（尾逗号、漏字段）。

### 3.3.3 一段真实输出（节选）　〔印刷页 61〕

第一次输出的观察清单，大概是这样：

```
【观察清单】
可确认事实：
- 男性，目测 48–52 岁，方脸，下颌角明显。
- 左眉尾有一道约 1.5 cm 的浅色疤，右颊两颗小痣。
- 短发，两侧推短，鬓角有少量白发。
- 常穿深蓝工装夹克，左胸口袋有工号刺绣，袖口罗纹起球。
- 语速慢，句间停顿长，说话时习惯先说"这个"。
不确定项：
- 身高：素材为坐姿与半身，按肩宽估算 175–180 cm，confidence: low。
- 鼻梁高度：侧面素材仅 1 张且逆光，无法确认。
缺失项：
- 缺背面全身，无法确认夹克背部图案。
- 缺笑的表情素材，嘴角形态不确定。
冲突项：
- 两张正面图肤色差约 2 个色阶，疑为不同光位，需统一。
```

确认之后输出的 JSON，就是 3.2.3 那份。注意 `body.height_cm` 写的是 178，同时在 `confidence` 里标了 low——这是"估算但标注"，比假装精确诚实。

### 3.3.4 参数与常见错误　〔印刷页 62〕

**表 3-6 主提示词的参数建议**

| **参数** | **建议值** | **原因** |
| --- | --- | --- |
| temperature | 0.2–0.4 | 建档要稳定，不要创意 |
| top_p | 0.9 | 保留少量表达多样性 |
| 输出格式 | JSON mode / 结构化输出 | 避免围栏与解释文字 |
| 单次输入图片 | ≤10 张 | 超过后模型对后几张的注意力明显下降 |
| 分块策略 | 先 face/hair/body，再 wardrobe，再 persona | 一次生成太长会漏字段 |

**表 3-7 常见错误与修法**

| **现象** | **原因** | **修法** |
| --- | --- | --- |
| JSON 带 markdown 围栏 | 模型默认排版习惯 | 提示词里明确"不要代码围栏"，或直接用 JSON mode |
| 字段名自己发明 | schema 没给全 | 把 schema 的关键字段清单贴进提示词 |
| 颜色写成"深蓝" | 没给格式约束 | 加"所有颜色必须 #rrggbb" |
| 年龄写死 50 | 没给区间概念 | 要求 `age_range` 与 `apparent_age` 分开 |
| assets 里造 id | 没给已有清单 | 附 assets.json 的 id 列表，或要求空数组 |
| 一次生成 8k token 后截断 | 输出上限 | 分块生成，每块单独校验后合并 |

### 3.3.5 从 DHP 到执行任务单　〔印刷页 63〕

DHP 回答"这个人是谁"，任务单回答"这一镜要什么"。两者分开，是因为角色只有一个，镜头有几百个。

一条任务单长这样：

```
{
  "job_id": "JOB-EP01-S007",
  "character_id": "CHR-001",
  "wardrobe_id": "WD-001",
  "scene_id": "SCN-003",
  "shot": "medium shot, 85mm, chest height",
  "action": "把焊枪放回架子上，转身",
  "emotion": "压着怒气，但没发作",
  "platform": "jimeng-4.0",
  "seed": 1827334
}
```

一集 60 个镜头，就是 60 条任务单。好处有三个：可以批量排队生成、失败可以按 `job_id` 单独重跑、成本可以按镜头核算。更重要的是，任务单里没有一句"描述长相"的话——长相全部来自 DHP，这才是它该待的地方。

模板里还有一处设计值得说：**规则用中文写，字段名用英文写**。规则是给模型理解任务用的，用中文更准；字段名是给程序解析用的，用英文更稳。两者混在一起写（比如规则里也写英文），国产模型的理解会打折；字段名写成中文，校验脚本又会对不上。

## 3.4 分模块提示词（中英双语）　〔印刷页 63〕

主提示词负责"整包"，分模块提示词负责"补细节"。实际工作中，你很少一次就把整包填满，更多是：先建包 → 发现 `face` 太粗 → 单独跑面部模块 → 发现 `wardrobe` 缺细节 → 单独跑服装模块。

每个模块都有一份中文版和一份英文版。中文版用于国产模型（即梦、可灵、通义、豆包），英文版用于 Midjourney、FLUX、SD 系。两版的字段结构必须一致，否则合并时会打架。

### 3.4.1 面部描述模板　〔印刷页 63〕

中文版，适合即梦/可灵的图生图，或让国产大模型整理面部字段：

```
你是人脸特征记录员。我给你 3–6 张同一个人的人脸照片（正面、左右 45 度、侧面）。
任务：只描述可见特征，不做美化，不推测年龄以外的信息。按以下字段输出 JSON：
face_shape（脸型与下颌线）、skin（肤色、质感、瑕疵）、eyes（眼型、眼皮、眼距、眼尾走向）、brows（浓淡、形状、眉尾）、nose（鼻梁、鼻头、鼻翼）、mouth（唇厚、唇形、嘴角）、teeth（可见时描述）、ears（贴脑/外扩）、marks（痣、疤、纹，必须写位置+尺寸）、asymmetry（左右不对称处，必须写）、reference_ids（对应图片文件名）。
规则：
1. 每条描述必须在照片里能找到依据；找不到写 null。
2. 禁止使用"精致""高级""有气质"这类评价词。
3. marks 与 asymmetry 不允许为空；确实没有就写"无明显特征"，但要说明检查过。
4. 最后附一段 60 词以内的英文 prompt，用于图生图复现这张脸。
```

English version, for Midjourney / FLUX / SD:

```
You are a facial-feature archivist. Input: 3-6 photos of the same person (front, 45-degree left and right, profile).
Output JSON with these keys: face_shape, skin, eyes, brows, nose, mouth, teeth, ears, marks (each with location and size), asymmetry (required), reference_ids.
Rules:
- Describe only what is visible. Use null when unsure.
- No evaluative words (elegant, refined, charismatic). Physical facts only.
- marks and asymmetry must not be empty; if truly absent, write "none observed" and state that it was checked.
- End with one English image prompt under 60 words that reproduces this face, written as comma-separated tags.
```

### 3.4.2 三视图模板　〔印刷页 64〕

中文版，用于生成或校验角色三视图：

```
任务：为一个已建档角色生成三视图（正面、侧面、背面），用于后续图生图和一致性校验。
输入：角色正面参考图 1 张 + face/hair/body/wardrobe 字段（JSON）。
输出要求：
1. 三条独立的生成提示词，分别对应 front view / side view / back view。
2. 三条提示词共享同一段"身份描述"（脸型、五官、发型、身高、体型），只在视角句上不同。
3. 每条提示词必须包含：全身、站立、自然姿势（A-pose）、纯灰背景、均匀柔光、无遮挡、无配饰遮挡面部。
4. 明确写出"同一角色、同一服装、同一发型"，并禁止出现第二个人。
5. 附一段验收标准：三张图的头身比误差 <5%，同一部位颜色差值 ΔE <5，面部 ArcFace 余弦 ≥0.5。
```

English version:

```
Task: produce a character turnaround (front, side, back) for an archived character, to be used for image-to-image and consistency checks.
Input: one front reference photo plus face / hair / body / wardrobe JSON fields.
Output:
1. Three separate prompts: front view, side view, back view.
2. All three share one identical "identity block" (face shape, features, hair, height, build); only the view sentence changes.
3. Each prompt must specify: full body, standing, natural A-pose, plain gray background, even soft light, no occlusion, no accessories covering the face.
4. State explicitly "same character, same outfit, same hairstyle" and forbid a second person.
5. Append acceptance criteria: head-to-body ratio error under 5%, color difference ΔE under 5 per region, ArcFace cosine at least 0.5.
```

### 3.4.3 服装模板　〔印刷页 65〕

中文版：

```
你是服装道具记录员。输入：某个角色的一套服装照片（正面、背面、侧面、领口/袖口/下摆/鞋的特写）。
按"服装配方"五要素输出 JSON：
1. 版型：廓形（直筒/H型/X型）、长度、肩线、袖型、领型。
2. 材质：主面料、辅料、克重感、光泽度、垂坠感、是否有弹力。
3. 颜色：每个色块给 hex，主色不超过 3 个；说明是纯色、条纹还是印花。
4. 工艺：缝线、口袋、拉链、纽扣、刺绣、包边、做旧方式。
5. 磨损：起球、磨白、油渍、破洞、褪色，写位置和程度。
规则：
- 不确定的材质写"疑似"，并说明依据（反光、褶皱形态）。
- 必须给一段 80 词以内的英文 prompt，包含 silhouette / fabric / color hex / details / wear 五项。
- 禁止写品牌名，除非素材里能清楚看到且有授权。
```

English version:

```
You are a costume archivist. Input: photos of one outfit (front, back, side, plus close-ups of collar, cuff, hem, shoes).
Output JSON following the five-part costume recipe:
1. Silhouette: cut, length, shoulder line, sleeve type, collar type.
2. Fabric: main material, trim, weight, sheen, drape, stretch.
3. Color: hex for every color block, three main colors maximum; state solid, striped or printed.
4. Construction: stitching, pockets, zippers, buttons, embroidery, binding, distressing method.
5. Wear: pilling, fading, stains, tears — with location and severity.
Rules:
- Mark uncertain materials as "possibly" and give the visual evidence.
- Provide one English prompt under 80 words covering silhouette, fabric, color hex, details and wear.
- No brand names unless clearly visible and licensed.
```

### 3.4.4 细节模板　〔印刷页 65〕

中文版：

```
任务：为角色补齐六类细节特写描述——手、发、配饰、鞋、纹理、伤痕。
输入：角色已有 face/hair/body/wardrobe 字段 + 若干特写图。
输出：每条细节一句话，格式为"部位 + 可见特征 + 成因"。
示例：右手虎口有 2 cm 旧茧，长期握焊枪形成；左手无名指有一圈浅色压痕，戴戒指留下的。
规则：
1. 每条都必须能对应到一张参考图；对应不上的标注"待补拍"。
2. 手部至少 3 条（指节、指甲、茧/疤）；发部至少 2 条（发际线、发质）。
3. 最后给一段英文微距提示词，用于生成手部或配饰特写。
```

English version:

```
Task: fill in six categories of detail for a character — hands, hair, accessories, shoes, textures, scars.
Input: existing face / hair / body / wardrobe fields plus close-up photos.
Output: one sentence per detail, in the form "body part + visible feature + cause".
Example: "A 2 cm callus on the right palm base, from years of holding a welding torch."
Rules:
1. Every detail must map to a reference photo; unmapped items get flagged "needs shoot".
2. At least three hand details (knuckles, nails, callus or scar) and two hair details (hairline, texture).
3. End with one English macro prompt for hand or accessory close-ups.
```

### 3.4.5 声音描述模板　〔印刷页 66〕

中文版：

```
你是配音导演。输入：一段 60 秒以上的角色干声（已去伴奏、去混响），以及角色人设卡。
输出 JSON：
timbre（音色：明亮/浑厚/沙哑/清冷）、pitch（相对音高）、rate（字/分钟，估算）、accent（地域口音与程度）、volume（习惯音量）、laugh（笑声类型）、fillers（口头填充词，至少 2 条，必须来自音频）、pauses（句间停顿习惯）、emotion_range（能演的情绪区间）、tts_ref（参考音频文件名）。
规则：
1. 每条描述都要能指向音频里的具体片段（给时间码）。
2. 不写"有磁性""好听"这类评价。
3. 最后给一段可直接用于 TTS 的中文指令，包含：音色、语速、停顿、口音、情绪基调。
```

English version:

```
You are a voice director. Input: 60+ seconds of clean dry vocal (no music, no reverb) plus the character sheet.
Output JSON: timbre, pitch, rate (words per minute, estimated), accent (region and strength), volume, laugh, fillers (at least two, taken from the audio), pauses, emotion_range, tts_ref (reference audio filename).
Rules:
1. Every description must point to a specific timestamp in the audio.
2. No evaluative words such as "magnetic" or "pleasant".
3. End with a TTS-ready instruction covering timbre, rate, pauses, accent and emotional baseline.
```

### 3.4.6 人设模板　〔印刷页 67〕

中文版：

```
你是角色设定师。输入：角色的身份、年龄、职业、地域、一段真实说话录音或逐字稿。
输出十字段人设卡 JSON：
identity（一句话身份）、age（年龄与年代感）、occupation（职业与专业程度）、personality（3–5 个性格词，每个配一个行为证据）、values（价值观，写他在冲突时会怎么选）、speech_style（句长、用词习惯、是否用比喻）、catchphrases（3 条以上口头禅，必须像人话）、knowledge_boundary（懂什么、不懂什么，各举两例）、taboos（不能提的话题、不能做的事）、backstory（三句话以内，只写影响性格的事件）。
规则：
1. 每条性格词必须有行为证据，禁止只有形容词。
2. 口头禅要能直接放进台词，不要写成格言。
3. knowledge_boundary 必须写"不懂什么"，这是防出戏的关键。
4. 最后写 3 句该角色会说的台词和 1 句他绝不会说的话。
```

English version:

```
You are a character designer. Input: identity, age, occupation, region, and a real speech sample or transcript.
Output a ten-field persona JSON: identity, age, occupation, personality (3-5 traits, each with behavioral evidence), values (how they choose under conflict), speech_style (sentence length, diction, metaphor use), catchphrases (at least three, sounding like real speech), knowledge_boundary (what they know and do not know, two examples each), taboos, backstory (three sentences maximum, only events that shaped them).
Rules:
1. Every trait needs behavioral evidence, not adjectives alone.
2. Catchphrases must be speakable lines, not aphorisms.
3. knowledge_boundary must state what they do NOT know — this is what prevents out-of-character writing.
4. End with three lines this character would say and one line they never would.
```

### 3.4.7 六个模块怎么拼　〔印刷页 67〕

六个模块不是并列的，有先后：

1. **面部**先做，它是身份锚点，后面的模板都要引用；
2. **发型与身体**跟着做，它们决定比例；
3. **服装**在身体之后，因为版型要合身；
4. **细节**在服装之后，特写要落在具体部位上；
5. **声音**独立，但要在人设之前，因为音色会影响性格判断；
6. **人设**最后做，它要吸收前面所有观察。

顺序反了会怎样？先写人设、再做面部，模型会拿"性格"去猜长相——"固执的人应该有方下巴"，于是它给你一个符合刻板印象的脸，而不是本人。

合并时的三条规则：冲突字段以"有资产证据"的为准；颜色统一取 hex，不保留中文色名；`marks` 取并集，宁多勿漏。

## 3.5 文生图 / 图生图提示词写法　〔印刷页 68〕

### 3.5.1 九段结构公式　〔印刷页 68〕

不管是哪个平台，一条能稳定复现的提示词，都可以拆成九段。顺序不是玄学，是因为多数模型的注意力从前往后衰减：把身份特征放前面，把风格放后面。

**表 3-8 提示词九段结构**

| **段** | **写什么** | **取自 DHP** | **常见错误** |
| --- | --- | --- | --- |
| 1 主体 | 谁、几个、在做什么 | `character.id` + 动作 | 一上来写风格，人物被风格吃掉 |
| 2 外貌 | 脸型、五官、发型、年龄感、疤痕 | `face`/`hair` | 写"帅哥/美女"，模型自由发挥 |
| 3 服装 | 版型、材质、颜色 hex、工艺、磨损 | `wardrobe` | 只写颜色，材质丢失 |
| 4 镜头 | 景别、焦段、机位高度、景深 | `render` | 不写焦段，脸型被广角拉变形 |
| 5 光线 | 光位、色温、软硬、对比度 | `scene` + `render` | 冷暖混写，肤色飘 |
| 6 材质 | 皮肤质感、布料纹理、金属反光 | `face.skin`/`fabric` | 写"真实感"，得到塑料脸 |
| 7 风格 | 写实/胶片/剧照/三维 | `render.style` | 风格词过多，互相打架 |
| 8 画质 | 分辨率、锐度、噪点、压缩感 | `render.quality` | 堆"8K/大师作品"，无实际作用 |
| 9 负面 | 要避免的崩坏 | 固定模板 + 角色特例 | 负面写太长，把正常特征也排除 |

一个把九段落到实处的例子（老周，中景，车间）：

```
Chinese man, 50 years old, square face with a defined jaw, narrow single eyelids,
thin lips, a 1.5 cm pale scar at the tail of the left eyebrow, two small moles on
the right cheek, short black hair (#2b2320) cropped at the sides with gray at the
temples, 178 cm, broad shoulders, wearing a faded navy work jacket (#1f3a5f) in
heavy cotton canvas, chest pocket with embroidered work number, ribbed cuffs
pilled, elbows shiny with wear, standing in a welding workshop, medium shot,
85mm lens, chest-height camera, shallow depth of field, single warm key light
from the left at 3200K, soft fill, visible skin pores and fabric weave, documentary
still, natural color, 4k, negative: deformed hands, extra fingers, plastic skin,
smooth airbrushed face, symmetric eyes, text, watermark
```

注意几个细节：身高、疤痕尺寸、hex 色值、焦段、色温，都是"可验证的量"，不是形容词。模型的稳定性来自这些量。

### 3.5.2 用脚本拼提示词，别手抄　〔印刷页 69〕

手抄提示词一定会漏字段。写个二十行的脚本，从 DHP 直接拼：

```
import json
FACE_EN = {
    "方脸": "square face with a defined jaw",
    "单眼皮": "narrow single eyelids",
}
def build_prompt(dhp, char_id, scene, wardrobe_id=None):
    ch = next(c for c in dhp["characters"] if c["id"] == char_id)
    f, h, b = ch["face"], ch["hair"], ch["body"]
    wd = next(w for w in ch["wardrobe"] if w["id"] == wardrobe_id) if wardrobe_id else ch["wardrobe"][0]
    identity = ", ".join([
        f"{ch['demographics'].get('region','')} {ch['demographics']['gender']}, apparent age {ch['demographics']['apparent_age']}",
        f["shape"], f["eyes"], f["mouth"],
        f"scar: {f['marks'][0]}" if f.get("marks") else "",
        f"hair {h['color']}, {h['style']}",
        f"{b['height_cm']} cm, {b['build']}",
    ]).strip(", ")
    costume = f"wearing {wd['name']} in {wd['fabric']}, colors {' and '.join(wd['colors'][:2])}"
    shot = scene.get("shot", "medium shot, 85mm lens, chest-height camera")
    light = scene.get("light", "single soft key light from the left, 3200K, soft fill")
    quality = "visible skin pores and fabric weave, documentary still, natural color, 4k"
    negative = "deformed hands, extra fingers, plastic skin, smooth airbrushed face, symmetric eyes, text, watermark"
    return f"{identity}, {costume}, {shot}, {light}, {quality}, negative: {negative}"
```

这段代码不完美（`costume` 那行只取了第一个颜色，`shot` 依赖 scene 字段存在），但它示范了正确的工作方式：**DHP 是数据源，提示词是渲染结果**。改一次 JSON，所有镜头的提示词一起更新。

### 3.5.3 平台差异与适配　〔印刷页 70〕

不同平台的"身份控制"能力差别很大，同一份 DHP 要出不同的配方。以下参数以 2026-12 各平台公开文档为准，平台更新很快，用前请复核。

**表 3-9 主流平台适配对照（核查日期 2026-12-10）**

| **平台** | **参考图输入** | **身份控制手段** | **语言** | **适配要点** |
| --- | --- | --- | --- | --- |
| 即梦 4.0 | 单次最多 10 张 [S13] | 多图参考组合/迁移/替换；一次最多 15 张关联组图 [S13] | 中文优先 | 中文描述直给，hex 与尺寸照写；组图适合一次出多角度 |
| 可灵 4.0 | 多图参考（Omni Reference）[S15] | 跨参考一致性较强；支持 4K/1080p、21:9 [S15] | 中英皆可 | 视频与图共用一套描述；注意口型同步场景 |
| Midjourney V7 | `--oref` 单张参考图 [S16] | `--oref` + `--ow`（0–1000），2 倍 GPU 时间 [S16] | 英文 | 参考图只吃一张，选最正的正面；V8.1 Alpha 暂不支持 oref，需退回 V7 或 V6 的 `--cref` [S16] |
| FLUX.2 | 最多 10 张参考图 [S14] | 多参考保身份、hex 精确控色、结构化提示 [S14] | 英文为主 | 适合把 DHP 字段直接写成 JSON 风格提示 |
| SD / ComfyUI | 取决于插件 | LoRA + ControlNet + IP-Adapter 组合 [S18][S19] | 英文 tag | 可控性最高，维护成本也最高 |

三点补充：

- **即梦的组图能力**适合"一次出三视图"。你不需要分别生成三张再对齐，直接要一组关联图，比例和服装天然一致 [S13]。
- **FLUX.2 的结构化提示**（把 subject/background/camera 写成 JSON）和 DHP 的思路最接近，字段几乎可以一一映射 [S14]。
- **Midjourney 的坑最多**：`--cref` 在 V6 时代是角色一致性的主力，V7 改成 `--oref`，且只接受一张图、耗时翻倍；V8.1 Alpha 又不支持 `--oref` [S16]。所以 Midjourney 只适合做"风格探索"，不适合做"角色量产地"。这句判断来自社区整理，非官方文档，请自行验证 [S16]。

### 3.5.4 负面提示词　〔印刷页 70〕

负面提示词不是越长越好。写太长，模型会把"正常特征"也当成要排除的东西（比如写了 `old`，结果把皱纹全抹了）。建议分两层：

**基础层（所有角色共用）**：

```
deformed hands, extra fingers, missing fingers, fused fingers, plastic skin,
smooth airbrushed face, symmetric eyes, cross-eyed, distorted ears, text,
watermark, logo, jpeg artifacts, oversaturated, harsh HDR
```

**角色层（按 DHP 特例追加）**：

```
no scar removal, no beard, no earring, no modern clothing, no smiling teeth
```

角色层的作用是防"美化"：模型天生喜欢把脸修干净、把牙修白，而老周的疤和烟渍牙恰恰是身份特征。**你越在意的一致性细节，越要写进负面**。

### 3.5.5 中文模型与英文模型的语序差异　〔印刷页 71〕

同一个 DHP，喂给中文模型和英文模型，写法要换：

- 中文模型（即梦、可灵、通义）吃"短句 + 名词堆叠"，例如"方脸，单眼皮，左眉尾浅疤，深蓝工装夹克，车间，中景，暖光"。它不需要完整语法，但需要**关键词密度**。
- 英文模型（MJ、FLUX、SD）吃"逗号分隔的标签串"，语序影响权重：越靠前权重越高。所以身份描述必须在最前面，风格词放最后。
- 不要把中文长句直接机翻成英文。中文的"他有一张饱经风霜的脸"翻过去是 `a weather-beaten face`，模型只会给你一张"沧桑感"的脸，不是老周的脸。要翻的是**特征**，不是**感受**。

### 3.5.6 提示词审校五问　〔印刷页 71〕

写完一条提示词，发出去之前问自己五个问题：

1. **身份段在前 30 个词内吗？** 不是的话，把它剪切到最前面。模型的注意力从前往后衰减，这是最便宜的一次优化。
2. **有没有用形容词代替特征？** "沧桑"不是特征，"眼角三道鱼尾纹、颧骨处晒斑"才是。
3. **光位和色温写了吗？** 没写，模型就随机给一个，然后你会在合成阶段发现怎么调都不对。
4. **负面词有没有把特征也排除？** 写了 `old`，皱纹就没了；写了 `scar`，疤就没了。负面词要精确到"不要修掉"的程度。
5. **换平台后哪些词会失效？** `--oref`、`--cw` 这类是平台私有语法，换平台必须删；中文关键词在英文模型里会衰减，要转成英文标签。

五问过完，再生成。养成习惯后，一次通过率会明显上升。

### 3.5.7 提示词的版本管理　〔印刷页 72〕

提示词会改，改了要能回溯。不要把提示词存在聊天记录里，按文件管：

```
03_数字人任务包/
  prompts/
    CHR-001/
      face_v01.txt
      face_v02.txt        # 加了左眉尾疤的位置
      wardrobe_WD-001_v01.txt
      scene_SCN-003_v01.txt
  prompt_log.md
```

版本号两位，只增不改。`prompt_log.md` 每条记五行：日期、对应 `job_id`、平台与模型版本、关键参数（参考图、权重、seed）、结果评级（A/B/C）。三个月后回头查"为什么这一镜的脸不对"，这五行能救命。

一条经验：**提示词的改动要和 DHP 的改动分开记**。改 DHP 是改"这个人是谁"，改提示词是改"这一镜怎么拍"。混在一起，出了问题分不清是设定错还是写法错。

## 3.6 一致性控制：让模型认人　〔印刷页 72〕

提示词管"像不像"，一致性手段管"是不是同一个"。按成本从低到高，有五层。

### 3.6.1 参考图：最便宜也最容易做错　〔印刷页 72〕

参考图不是越多越好，是**越对越好**。三条原则：

1. **一张正脸打底**。正面、平视、均匀光、无遮挡、无美颜。这张图决定 60% 的相似度。
2. **补角度不补数量**。左右 45 度各一张，比十张正面有用。模型需要的是"这个角度长什么样"，不是"这个人的十种表情"。
3. **参考图之间要一致**。如果你给的三张图里，一张是美颜相机、一张是单反、一张是截图，模型会学到三张不同的脸。

**表 3-10 参考图配比建议**

| **用途** | **正面** | **45 度** | **侧面** | **全身** | **总数** |
| --- | --- | --- | --- | --- | --- |
| 单张图生图 | 1 | 1 | 0–1 | 0 | 2–3 |
| 多图参考（即梦/FLUX） | 1–2 | 2 | 1 | 1 | 5–6 |
| LoRA 训练 | 8–12 | 4–6 | 2–4 | 3–5 | 20–25 |

超过 10 张时，多数平台的注意力会明显下降；与其堆 20 张，不如精选 6 张 [S13][S14]。

还有一条常被忽略：**上传顺序也有权重**。多数平台按顺序分配注意力，第一张影响最大。所以永远把最标准的那张正脸放第一张，不要按拍摄时间排。

### 3.6.2 Seed：记，但别迷信　〔印刷页 73〕

Seed 只保证"同一个平台、同一个模型版本、同一组参数、同一个分辨率"下可复现。换平台、换分辨率、改提示词里任何一个词，seed 都不再是同一个意思。

正确用法：

- 把 seed 写进 `render.profiles.<platform>.seed`，和提示词一起版本化；
- 用 seed 做"微调对比"：固定 seed，只改一个变量，看差异来自哪里；
- 不要用 seed 做"身份控制"：它不是身份，只是噪声起点。

### 3.6.3 角色 LoRA：唯一能"学会"一张脸的方法　〔印刷页 73〕

参考图和提示词都是"每次重新描述"，LoRA 是"把这张脸压进模型权重"。代价是要训练，收益是跨提示词、跨场景的稳定。

**数据量。** 角色 LoRA 的经验值是 15–30 张高质量图，多数成功案例落在这个区间；服装 LoRA 15–25 张多角度多光线；画风 LoRA 20–40 张 [S17]。低于 10 张容易过拟合（只会摆训练集里的姿势），高于 40 张边际收益递减。

**图片要求。** 训练器一般要求单次 10–100 张、短边 ≥512 px、长宽比不超过 3:1 [S17]。实操建议 1024 px 短边，统一构图，去掉背景干扰。

**打标结构。** 这是最容易做错的一步。推荐四段式 [S17]：

```
角色名, 固定特征, 微调词, [弹性元素]
```

- 角色名：一个不常见的触发词，如 `zhoudh`，不要用 `man`；
- 固定特征：脸型、疤、发型、体型，**每张图都写**；
- 微调词：光线、景别、情绪，帮助模型分离变量；
- 弹性元素：用方括号标出会变的东西（`[navy jacket]`、`[workshop]`），训练时随机丢弃一部分。

关键原则：**只标固定特征，不标会变的服装、姿势、背景**。你标了"深蓝夹克"，模型就会把夹克和脸绑在一起，以后换衣服脸也变。

**训练参数（kohya-ss/sd-scripts 系）**：`network_dim 32`、`network_alpha 16`、学习率 1e-4、batch size 1–2、10–20 epoch。基础训练约 50 分钟，进阶配置 2–6 小时 [S17][S20]。参数不是圣旨，先跑 10 epoch 看效果，不够再加。

**验收。** 训完不要只看 loss。生成 20 张不同角度、不同光线的图，用 InsightFace 算 ArcFace 余弦：

```
import cv2, numpy as np
from insightface.app import FaceAnalysis
app = FaceAnalysis(name="buffalo_l", providers=["CPUExecutionProvider"])
app.prepare(ctx_id=0, det_size=(640, 640))
def emb(path):
    img = cv2.imread(path)
    faces = app.get(img)
    if not faces:
        return None
    return max(faces, key=lambda f: (f.bbox[2]-f.bbox[0])*(f.bbox[3]-f.bbox[1])).normed_embedding
ref = emb("FACE-CHR-001_front_v03.png")
scores = []
for i in range(1, 21):
    e = emb(f"lora_test_{i:02d}.png")
    if e is not None:
        scores.append(float(np.dot(ref, e)))
print(f"n={len(scores)} mean={np.mean(scores):.3f} min={np.min(scores):.3f}")
print("PASS" if np.mean(scores) >= 0.55 and np.min(scores) >= 0.40 else "FAIL")
```

**表 3-11 人脸一致性阈值（ArcFace，buffalo_l）[S2]**

| **指标** | **合格** | **优秀** | **说明** |
| --- | --- | --- | --- |
| 平均余弦 | ≥0.55 | ≥0.65 | 20 张测试图的均值 |
| 最低余弦 | ≥0.40 | ≥0.50 | 防止个别角度完全崩 |
| 同人判定 | >0.40 | — | 经验阈值，跨种族/年龄会漂移 |

注意：余弦只测"是不是同一张脸"，测不了"像不像真人"。一个塑料感很强的脸，余弦也可以很高。所以还要人眼过一遍。

### 3.6.4 ControlNet：管姿势和构图，不管脸　〔印刷页 75〕

ControlNet 解决的是"我要这个姿势/这个构图"，不是"我要这张脸"。

- **OpenPose**：给一张骨架图，生成的图会复现这个姿势。适合"同一个动作换角度""舞蹈/打斗的分镜"。SD 1.5 下常用 512×512 训练，实际生成建议 768 以上并开 highres fix [S18]。
- **Depth**：给一张深度图，控制前后景关系和体积感。适合"人物在复杂场景里的位置"。
- **组合**：OpenPose + Depth + IP-Adapter（人脸）是常见三件套 [S18][S19]。

常见错误：骨架图里手部关键点缺失，生成的手一定崩；深度图对比度太低，模型读不出前后关系。

### 3.6.5 首帧一致：视频场景的关键　〔印刷页 75〕

视频生成的一致性，80% 取决于首帧。做法很简单：

1. 用定妆图（正面、标准光）生成首帧；
2. 图生视频，运动幅度调小，让模型"少想象"；
3. 镜头运动写清楚（推/拉/摇/移），不要写"自由发挥"；
4. 每个镜头都从同一张定妆图出发，而不是从上一镜的末帧出发——末帧已经累积了误差。

可灵 4.0 的 Omni Reference 支持多参考、跨参考一致性更强 [S15]，适合多镜头短剧；但它仍然是"参考"，不是"锁定"，每镜结束还是要抽帧比对。

### 3.6.6 多视角一致性检查　〔印刷页 75〕

生成完一组图，别靠眼睛。跑一遍自动检查：

```
import itertools, numpy as np
def cos(a, b):
    return float(np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b) + 1e-9))
embs = {p: emb(p) for p in paths}
bad = []
for (p1, e1), (p2, e2) in itertools.combinations(embs.items(), 2):
    if e1 is None or e2 is None:
        bad.append((p1, p2, "no face")); continue
    c = cos(e1, e2)
    if c < 0.45:
        bad.append((p1, p2, round(c, 3)))
print("pairs checked:", len(list(itertools.combinations(paths, 2))))
print("suspect pairs:", bad[:10])
```

除了人脸，还要检查三样：**头身比**（同一角色在不同图里的身高比例）、**服装主色**（取色算 ΔE）、**发际线位置**（相对眉心的比例）。这三样崩了，人脸再像也不对。

**表 3-12 一致性手段对比**

| **手段** | **成本** | **效果** | **维护** | **适用** |
| --- | --- | --- | --- | --- |
| 参考图 | 低 | 中 | 低 | 单张图、快速试 |
| Seed 固定 | 极低 | 低 | 低 | 同平台微调对比 |
| 提示词模板 | 低 | 中 | 中 | 全流程基础 |
| 角色 LoRA | 高 | 高 | 中 | 系列内容、IP 化 |
| ControlNet | 中 | 中（管姿势） | 中 | 分镜、动作复现 |
| IP-Adapter | 中 | 中高（免训练） | 低 | 快速换脸、SD 生态 |
| 首帧一致 | 低 | 高（视频） | 低 | 所有视频生成 |

### 3.6.7 一致性预算：什么项目上什么手段　〔印刷页 76〕

一致性是有成本的。三条镜头的宣传片，不值得训 LoRA；一百条镜头的系列剧，不训 LoRA 会累死。

- **单条视频，3 镜以内**：参考图 + 提示词模板足够。把 DHP 的 `face` 段固定，每镜只换动作和景别。
- **系列短剧，10–50 镜**：加"首帧一致 + 抽帧校验"。每个镜头从同一张定妆图出发，生成后抽帧算余弦，低于阈值的重跑。
- **IP 化，100 镜以上或跨季**：上角色 LoRA + ControlNet + 资产库。LoRA 保证脸，ControlNet 保证姿势和构图，资产库保证服装和道具不漂。
- **多角色同框**：每个角色单独一条 LoRA 容易互相污染，改用 IP-Adapter 或分区提示（regional prompt），并接受"同框时一致性略降"的现实。

LoRA 的训练成本，按经验是 1–3 小时（含素材整理、打标、试训），外加 20–30 张精选图 [S17]。具体时长取决于显卡与训练器，需以本机实测为准。

### 3.6.8 过拟合的三个信号　〔印刷页 77〕

LoRA 训完，除了看余弦，还要看它有没有"学过头"。三个信号：

1. **只会训练集里的姿势。** 换个角度、换个景别就崩，说明它记住的是"照片"而不是"脸"。修法：减 epoch，增加训练集里的角度多样性。
2. **不写角色名也出现该角色。** 生成别的角色时，脸自动往训练角色上靠。这叫"污染"，说明触发词权重过高、训练步数过多。修法：降低学习率，缩短训练，打标时确保每张图都有触发词。
3. **服装、背景和脸绑死。** 换件衣服脸就变，说明打标时把服装和场景写进了固定特征。修法：重打标，只保留脸、发型、体型，服装用方括号标为可变元素 [S17]。

辅助手段：`network_dropout` 设 0.05–0.1，训练时随机丢弃一部分节点，能明显缓解过拟合；但 dropout 太高会让脸"糊"，需要试。

## 3.7 失败案例与修法　〔印刷页 77〕

下面十条，是我在实际项目里踩过或见过最多的。按"现象—原因—修法—验证"写，因为只告诉你"要写好提示词"没有用，你得知道崩的时候先改哪一处。

**表 3-13 十类典型失败速查**

| **#** | **现象** | **根因** | **第一优先修法** | **验证** |
| --- | --- | --- | --- | --- |
| 1 | 同一角色，第二镜换脸 | 参考图换了 / 提示词措辞变了 | 固定参考图 + 固定身份段 | ArcFace 余弦 |
| 2 | 服装每镜颜色不同 | 只写颜色名，没写 hex | 颜色 hex + 材质 + 版型三件套 | 取色算 ΔE |
| 3 | 手崩（六指、融指） | 手部占比小、无手部描述 | 手部特写入镜 + 负面词 + 局部重绘 | 目视 + 手部关键点 |
| 4 | 年龄漂移（越生成越年轻） | 模型默认美化 + 无年龄锚点 | 写 apparent_age + 皱纹/皮肤质感 | 目视 + 皮肤纹理 |
| 5 | 风格漂移（一集一个色调） | 风格词每次不同、无风格锁 | 固定风格段 + 统一 LUT | 直方图/色温 |
| 6 | 透视错（脸被拉宽） | 广角近拍 + 未写焦段 | 写 85mm/50mm + 机位高度 | 头身比测量 |
| 7 | 光影不匹配（贴图感） | 人物光位与背景光位不一致 | 先定光位，再写背景 | 阴影方向一致性 |
| 8 | 背景污染（背景抢戏/串元素） | 背景描述过长、权重过高 | 背景压到最后、加负面 | 目视 |
| 9 | 文字崩（工牌/招牌乱码） | 模型不擅长小字 | 文字后期贴，不让模型写 | 目视 |
| 10 | 表情僵（统一假笑） | 提示词只有"smiling" | 写具体肌肉动作 + 情绪动机 | 目视 + 微表情 |

### 3.7.1 五个典型案例拆解　〔印刷页 78〕

> **说明**
>
> 　**案例一：换脸。**

现象：第一镜和第七镜，观众说"这不是一个人"，但你自己看不出差别。

原因往往不是模型，是流程：第一镜用了 `FACE-CHR-001_front_v03`，第七镜因为那张图在另一个文件夹里，随手用了 `IMG_2043.jpg`——同一张脸的另一张照片，但光位、角度、后期都不同。模型学到的是"另一张脸"。

修法：把参考图写进 DHP 的 `assets.face`，生成脚本只从 DHP 取图，不允许手填路径。这一步做完，换脸率能降一半以上。

验证：每个镜头生成后，抽主角正脸算 ArcFace 余弦，低于 0.55 的自动进人工复核队列。

> **说明**
>
> 　**案例二：手崩。**

现象：人物端杯子，手指六根，或者两根黏在一起。

原因：手在画面里占比小（中景里可能只有 80 像素），模型分配不到足够的"注意力"；训练数据里手部样本也少。

修法，按优先级：

1. 改景别：需要手的镜头，给手部特写或近景，别用远景硬撑；
2. 加描述："右手虎口有旧茧，五指自然分开"，给模型结构提示；
3. 负面词加 `extra fingers, fused fingers, six fingers`；
4. 局部重绘（inpaint）：只重绘手部区域，不动脸；
5. 实在不行，后期换手（找素材合成），这是行业常规做法，不丢人。

验证：目视 + 数手指。批量生产时可以用手部关键点检测（MediaPipe Hands）跑一遍，关键点数量异常的直接标红。

> **说明**
>
> 　**案例三：光影不匹配。**

现象：人物像是"贴"在背景上，说不出的假。

原因：人物是正面柔光，背景是侧逆光；或者人物色温 3200K，背景 5600K。模型各自生成，没人管它们是否在同一个空间。

修法：**先定光，再生成**。在 `scene` 里写死三件事：主光方向（左前 45 度）、色温（3200K）、软硬（柔光箱）。人物图和背景图都用这一套描述；如果背景是实拍素材，就先调色到同一色温，再合成。

验证：看阴影。人物下巴的阴影朝右，背景里物体的阴影也必须朝右。这一条比任何参数都直观。

> **说明**
>
> 　**案例四：年龄漂移。**

现象：角色设定 50 岁，生成到第十镜，看起来 38 岁。

原因有两层。表层是模型的美化倾向——训练数据里"好看的脸"普遍年轻、皮肤光滑，模型会默认往那个方向靠。深层是提示词里没有"年龄锚点"：只写了 `50 years old`，而模型对数字年龄的响应很弱，它更认"皮肤纹理、法令纹、眼袋、颈部松弛"这些视觉线索。

修法：把年龄翻译成可见特征，写进 `face.skin` 和负面词。例如"鼻唇沟明显、眼袋轻微、颈部有两条横纹、手背青筋可见"，负面词加 `youthful, smooth skin, retouched`。同时把 `apparent_age` 写进每一条提示词的身份段，不要只写在 DHP 里。

验证：把生成图和参考图并排，看三个位置——法令纹深度、眼袋、手背。这三处是最诚实的年龄指示器。

> **说明**
>
> 　**案例五：服装漂移。**

现象：同一套工装，第一镜是深蓝，第五镜变灰蓝，第八镜多了个不存在的口袋。

原因：颜色只写了中文名，模型对"深蓝"的理解每次都在 `#1f3a5f` 到 `#4a6fa5` 之间随机；版型描述缺失，模型按"工装"的刻板印象自由加口袋。

修法：`colors` 写 hex，`details` 写清"左胸一个口袋、无胸袋、袖口罗纹"，并在负面词里写 `extra pockets, cargo pockets`。如果有条件，给服装单独训一个 LoRA——服装比脸简单，15–25 张多角度图就够 [S17]，而且不会和角色 LoRA 抢特征。

验证：取服装主色块算 ΔE，超过 5 就重跑；口袋数量人工数一遍。

### 3.7.2 一条通用排查顺序　〔印刷页 80〕

崩了先别改提示词，按这个顺序查：

1. **参考图对不对**（是不是同一张、有没有美颜）；
2. **字段全不全**（DHP 里 `face.marks` 是不是空着）；
3. **提示词顺序对不对**（身份段是不是在最前）；
4. **平台参数对不对**（参考图权重、分辨率、模型版本）；
5. **最后才改措辞**。

多数问题出在前两步，但多数人从第五步开始改。

一个经验比例：我处理过的一致性问题里，约六成是参考图用错或用脏，两成是字段缺失，一成是平台参数，剩下一成才是措辞。这个比例不精确，但它提醒你：**先查输入，再改提示词**。

### 3.7.3 交付一个"复现包"　〔印刷页 80〕

DHP 写完不算交付，能复现才算。一个合格的复现包包含六样东西：

1. `DHP_CHR-001.json`（通过校验的最终版）；
2. `assets.json` 里对应的资产条目（含 sha256）；
3. `prompt_log.md`（每次生成的平台、参数、seed、结果评级）；
4. 三张基准图：正面定妆、45 度、全身；
5. `render/profiles.json`（至少一个平台的完整参数）；
6. `qc_report.md`（余弦均值、最低值、失败样本清单）。

验收标准很朴素：**同事拿到这个文件夹，30 分钟内能复现出同一张脸**。做不到，就说明 DHP 里还有"只在你脑子里"的信息。

## 3.8 验收清单　〔印刷页 81〕

一份 DHP 交付前，逐项打勾。

**结构**

- ☐ JSON 可解析，通过 schema 校验（`schema_version` 为 `"1.0"`）。
- ☐ 所有 `asset_id` 都能在 `assets.json` 找到。
- ☐ 每个角色有唯一 `id`，格式 `CHR-###`，未复用。
- ☐ `updated_at` 不早于所引用资产的更新时间。

**身份**

- ☐ `face.marks` 至少 1 条，写清位置与尺寸。
- ☐ `face.asymmetry` 非空。
- ☐ `hair.color`、`wardrobe[].colors` 全部为 hex。
- ☐ `body.height_cm` 为整数，且在 140–210 之间。
- ☐ 参考图 ≥3 张，含正面与至少一个侧向角度。

**外观与服装**

- ☐ 每套服装有 silhouette / fabric / colors / details / wear 五项。
- ☐ 至少一套常服 + 一套特殊场景服装。
- ☐ 手部、发际线、鞋各有至少一条细节描述。

**声音与人设**

- ☐ `voice.tts_ref` 存在，音频 ≥60 s，已去伴奏去混响。
- ☐ `voice.fillers` ≥2 条，来自真实素材。
- ☐ `persona.knowledge_boundary` 写明"不懂什么"。
- ☐ `persona.catchphrases` ≥3 条，能直接当台词。
- ☐ 写了一句"他绝不会说的话"，用于反向校验。

**渲染**

- ☐ `render.profiles` 至少覆盖一个实际使用的平台。
- ☐ 每个 profile 有参考图、尺寸、负面词、seed（可空）。
- ☐ 用该 profile 生成 3 张测试图，ArcFace 平均余弦 ≥0.55。

**可复现**

- ☐ `prompt_log.md` 记录了生成日期、平台、模型版本、参数。
- ☐ 换一台机器，按 DHP + assets 能复现同一组图。

验收通过之后还有两件事：**冻结**和**归档**。冻结是指给这一版 DHP 打 tag（`dhp-chr001-v1.0`），之后所有生成都引用这个 tag，不再直接引用文件；归档是指把当次的三张基准图、qc_report、prompt_log 一起打包，存到项目资产库。下次有人问"第三集那个镜头为什么脸不对"，你能在三分钟内拿出当时的完整状态。

## 3.9 参考来源　〔印刷页 82〕

本章引用编号沿用全书来源表：S1–S12 见第 2 章，S13–S20 为本章新增。所有链接访问日期均为 2026-12-10。

**[S2]** InsightFace Model Zoo（buffalo_l 人脸检测/识别模型）— GitHub: https://github.com/deepinsight/insightface/tree/master/model_zoo

**[S13]** 即梦图片生成 4.0 产品说明（单次最多 10 张输入图、最多 15 张关联组图、4K）— 火山引擎文档: https://docs.volcengine.com/docs/jimeng-ai/jimeng-ai-image-generation-40-product-introduction

**[S14]** FLUX.2 Overview（最多 10 张参考图、hex 颜色控制、结构化提示）— Black Forest Labs Docs: https://docs.bfl.ai/flux_2/flux2_overview

**[S15]** Kling 4.0 Model User Guide（Omni Reference 多参考、4K/1080p、21:9）— Kling AI: https://kling.ai/quickstart/kling-4-model-user-guide

**[S16]** Consistent Character and Mascot（Midjourney `--cref`/`--cw`、V7 `--oref`/`--ow`、V8.1 Alpha 限制的社区整理，非官方）— GitHub: https://raw.githubusercontent.com/MohamedAbdallah-14/prompt-to-asset/refs/heads/main/docs/research/15-style-consistency-brand/15a-consistent-character-and-mascot.md

**[S17]** 在 PixAI 上训练 LoRA（角色 15–30 张、服装 15–25 张、画风 20–40 张、打标结构、训练时长）— PixAI Blog: https://blog.pixai.art/zh/train-lora-on-pixai-zh/

**[S18]** ControlNet（OpenPose、Depth 等条件控制）— GitHub: https://github.com/lllyasviel/ControlNet

**[S19]** IP-Adapter（FaceID / FaceID-PlusV2 等人脸一致性方案）— GitHub: https://github.com/tencent-ailab/IP-Adapter

**[S20]** kohya-ss/sd-scripts（LoRA 训练脚本，network_dim / network_alpha）— GitHub: https://github.com/kohya-ss/sd-scripts
