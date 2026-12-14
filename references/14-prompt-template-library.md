# 可复制提示词与命令模板总库

> **来源**：《数字人 · AI 视频 · 数字人直播 完全工作手册》全书汇总（印刷页 7–348）。
> **用法**：本文件汇总全书 160 段代码 / 模板块，按用途分组，标注所在章节与印刷页码。
> **规则**：模板内容一律**逐字保留**。需要改写时另起一段写「根据你的情况调整后的版本」，不要覆盖原文。
> **注意**：模板里的模型名、参数与路径会随版本变化；执行前回到对应章节与官方文档复核。

## 人物资产与 DHP（第 2、3 章）

### 模板 1：2.1.4 版权与肖像授权前置检查　〔印刷页 25〕

```
1. 授权人（姓名/身份证号）与被授权人（公司/个人）
2. 授权使用的素材清单（文件名 + 拍摄日期 + 时长）
3. 使用目的：数字人形象训练 / 声音克隆 / 内容生成
4. 使用范围：平台（抖音/视频号/B站/…）、地域、线上/线下
5. 使用期限：起止日期，是否自动续期
6. 是否允许二次训练、微调、转授权给第三方
7. 是否允许商业变现（带货/广告/付费课程）
8. 署名与 AI 标识方式；违约与撤回机制（撤回后多久下线）
```

### 模板 2：2.2.2 用 ffmpeg 抽帧　〔印刷页 26〕

```
mkdir -p frames/scene
ffmpeg -hide_banner -i raw.mp4 \
  -vf "select='gt(scene,0.25)',showinfo" \
  -fps_mode vfr -q:v 2 \
  frames/scene/scene_%05d.jpg
```

### 模板 3：2.2.2 用 ffmpeg 抽帧　〔印刷页 26〕

```
mkdir -p frames/grid
ffmpeg -hide_banner -i turn.mp4 -vf fps=2 -q:v 2 frames/grid/g_%05d.jpg
```

### 模板 4：2.2.2 用 ffmpeg 抽帧　〔印刷页 26〕

```
mkdir -p frames/key
ffmpeg -hide_banner -skip_frame nokey -i raw.mp4 \
  -vsync 0 -q:v 1 frames/key/key_%05d.jpg
```

### 模板 5：2.2.2 用 ffmpeg 抽帧　〔印刷页 26〕

```
# 从第 12.5 秒取一帧，裁 720×720，左上角在 (600, 200)
ffmpeg -hide_banner -ss 00:00:12.500 -i raw.mp4 \
  -vf "crop=720:720:600:200" -frames:v 1 -q:v 1 face_12s.png
# 放大到 1024，用 lanczos 保留细节
ffmpeg -hide_banner -i face_12s.png \
  -vf "scale=1024:1024:flags=lanczos" face_12s_1024.png
```

### 模板 6：2.2.3 人脸检测、清晰度与姿态打分　〔印刷页 27〕

```
# face_audit.py —— 批量人脸质检、裁剪与筛选
# 依赖：pip install insightface onnxruntime opencv-python numpy
import csv, os, sys
import cv2
import numpy as np
from insightface.app import FaceAnalysis
SRC = sys.argv[1]        # 抽帧目录
OUT = sys.argv[2]        # 通过筛选的人脸输出目录
MIN_FACE = 320           # 人脸短边最小像素
SHARP_MIN = 60.0         # 归一化到 512 后的拉普拉斯方差下限
KEEP_Q = 0.55            # 综合质量分下限
app = FaceAnalysis(name="buffalo_l", providers=["CPUExecutionProvider"])
app.prepare(ctx_id=-1, det_size=(640, 640))
os.makedirs(OUT, exist_ok=True)
rows, kept_emb = [], []
def cosine(a, b):
    return float(np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b) + 1e-9))
for name in sorted(os.listdir(SRC)):
    if not name.lower().endswith((".png", ".jpg", ".jpeg")):
        continue
    img = cv2.imread(os.path.join(SRC, name))
    if img is None:
        continue
    h, w = img.shape[:2]
    faces = app.get(img)
    if len(faces) != 1:                      # 0 张或多张都先跳过
        rows.append([name, len(faces), 0, 0, 0, 0, 0, "skip:face_count"])
        continue
    f = faces[0]
    x1, y1, x2, y2 = [int(v) for v in f.bbox]
    fw, fh = x2 - x1, y2 - y1
    pad = int(0.35 * max(fw, fh))            # 留 35% 边，保留发际线和下颌
    c = img[max(0, y1 - pad):min(h, y2 + pad),
            max(0, x1 - pad):min(w, x2 + pad)]
    if c.size == 0:
        continue
    c512 = cv2.resize(c, (512, 512), interpolation=cv2.INTER_AREA)
    sharp = cv2.Laplacian(cv2.cvtColor(c512, cv2.COLOR_BGR2GRAY), cv2.CV_64F).var()
    yaw, pitch, roll = [float(v) for v in f.pose]
    size_s = min(fw, fh) / 512.0
    sharp_s = min(sharp / 150.0, 1.0)
    pose_s = max(0.0, 1.0 - abs(yaw) / 90.0)
    q = 0.35 * min(size_s, 1.0) + 0.30 * sharp_s + 0.20 * pose_s + 0.15 * float(f.det_score)
    emb = f.normed_embedding            # 已 L2 归一化
    dup = any(cosine(emb, e) > 0.97 for e in kept_emb)   # 相邻帧去重
    keep = (min(fw, fh) >= MIN_FACE and sharp >= SHARP_MIN and q >= KEEP_Q and not dup)
    if keep:
        kept_emb.append(emb)
        tag = f"y{int(round(yaw)):+03d}_p{int(round(pitch)):+03d}_q{q:.2f}"
        cv2.imwrite(os.path.join(OUT, f"{os.path.splitext(name)[0]}_{tag}.png"),
                    cv2.resize(c, (1024, 1024), interpolation=cv2.INTER_CUBIC))
    rows.append([name, 1, fw, round(sharp, 1), round(yaw, 1),
                 round(pitch, 1), round(float(f.det_score), 3),
                 "keep" if keep else ("dup" if dup else "reject")])
with open("face_audit.csv", "w", newline="", encoding="utf-8-sig") as fh:
    wr = csv.writer(fh)
    wr.writerow(["frame", "faces", "face_w", "sharp", "yaw", "pitch", "det", "verdict"])
    wr.writerows(rows)
print(f"done: {len(rows)} frames, {len(kept_emb)} kept")
```

### 模板 7：2.2.5 用 MediaPipe 补表情标签　〔印刷页 30〕

```
import mediapipe as mp
from mediapipe.tasks import python as mp_python
from mediapipe.tasks.python import vision
base = mp_python.BaseOptions(model_asset_path="face_landmarker.task")
opts = vision.FaceLandmarkerOptions(base_options=base, output_face_blendshapes=True, num_faces=1)
detector = vision.FaceLandmarker.create_from_options(opts)
def read_face(path):
    img = mp.Image.create_from_file(path)
    res = detector.detect(img)
    if not res.face_blendshapes:
        return None
    bs = {c.category_name: c.score for c in res.face_blendshapes[0]}
    return {
        "jaw_open": bs.get("jawOpen", 0),
        "mouth_smile": (bs.get("mouthSmileLeft", 0) + bs.get("mouthSmileRight", 0)) / 2,
        "brow_up": (bs.get("browInnerUp", 0)),
    }
for p in ["FACE-CHR-001_front_v03.png", "FACE-CHR-001_smile_v01.png"]:
    print(p, read_face(p))
```

### 模板 8：2.3.2 从视频抽三视图　〔印刷页 31〕

```
# 每 0.25 s 抽一帧，覆盖整个转身过程
mkdir -p frames/turn
ffmpeg -hide_banner -i turn.mp4 -vf fps=4 -q:v 1 frames/turn/t_%05d.jpg
# 只要某个角度区间（例如第 8-12 秒的背面）
ffmpeg -hide_banner -ss 00:00:08 -to 00:00:12 -i turn.mp4 \
  -vf fps=4 -q:v 1 frames/turn_back/t_%05d.jpg
```

### 模板 9：2.3.3 用图像模型补全缺失视角　〔印刷页 32〕

```
【任务】生成同一角色的背面全身设定图
【参考】图 1 为正面，图 2 为右侧 45°，图 3 为左侧面
【要求】保持图 1 的脸型、图 2 的发型长度与发色、图 3 的肩宽比例；
        背面视角，自然站姿，双臂微微离开身体；
        纯浅灰背景，柔和均匀光，无投影；
        服装与图 1 完全一致：深灰针织开衫、白 T 恤、黑色直筒裤、白色板鞋；
        全身入画，头顶与脚下各留 5% 余量
【输出】竖构图 3:4，1024×1536 以上
【禁止】不要出现第二个人、不要改变发型长度、不要加文字水印
```

### 模板 10：2.4.4 把配方写成一句话　〔印刷页 35〕

```
中文：深灰羊毛混纺落肩针织开衫（#3A3F44），内搭白色圆领棉 T（#F5F3EE），
      黑色直筒西裤（#1A1A1A），白色低帮板鞋，细框黑眼镜，左手银色手表；
      面料哑光、中等厚度、自然垂坠；袖口有轻微起球，肘部有穿过的褶痕。
English: charcoal grey wool-blend knit cardigan (#3A3F44), drop shoulder, hip length,
         white crew-neck cotton tee (#F5F3EE), black straight-leg trousers (#1A1A1A),
         white low-top sneakers, thin black-frame glasses, silver watch on left wrist;
         matte finish, medium weight, natural drape; slight pilling at cuffs,
         soft creases at elbows.
```

### 模板 11：2.5.3 示例 A：知识口播型　〔印刷页 37〕

```
{
  "identity": "在汽车零部件厂做了 18 年焊接工艺的工程师，现在带 6 个徒弟",
  "occupation": "焊接工艺工程师 / 职业技术学校外聘讲师",
  "personality": ["谨慎：说结论前一定先补一句前提", "嘴硬：被夸就转移话题", "护短：徒弟被欺负会当场翻脸", "较真：参数差 0.1 也要重做"],
  "values": ["手艺人的名声比订单重要", "参数可以调，安全不能让步", "教会徒弟不会饿死师傅"],
  "speech_style": "短句为主，语速偏慢（约每分钟 200 字），爱用工厂里的比喻；不用网络热词，不说「家人们」",
  "catchphrases": ["咱说白了", "这个事儿吧，得从两头看", "书上那么写，现场不一定那么干"],
  "knowledge_scope": "懂：焊接工艺、金属材料、产线节拍、职业培训；不懂：金融投资、医疗健康、娱乐圈",
  "taboos": ["不预测股价和行业前景", "不评价具体品牌的设备好坏", "不谈政治和劳资纠纷"],
  "backstory": "技校毕业进国营厂，赶上改制下岗；南下进外企产线，从焊工做到工艺员，手上烫疤十几处；四十岁回老家，一边带徒弟一边拍视频，想让年轻人少走弯路。"
}
```

### 模板 12：2.5.3 示例 A：知识口播型　〔印刷页 37〕

```
这个电流吧，书上给你一个范围，80 到 120 安。咱说白了，书是死的，板子是活的。
同样一块 1.5 毫米的冷轧板，冬天和夏天，你用的电流就不一样。为啥？
车间温度低，板子凉，导热快，热量跑得多。你不补一点，熔深就不够。
这个事儿吧，得从两头看：一头是参数，一头是你手里这块料。
```

### 模板 13：2.5.4 示例 B：剧情型　〔印刷页 37〕

```
{
  "identity": "在老城区 24 小时便利店上夜班的店员，白天在准备专升本考试",
  "occupation": "便利店夜班店员（兼职）",
  "personality": ["社恐：跟陌生人多说两句就低头", "嘴硬：关心人要用损的方式说出来", "认死理：答应的事一定做到", "怕黑但不说"],
  "values": ["不欠人情", "答应的事就得做到", "再难也不能坑熟客"],
  "speech_style": "句子短，常用反问和省略号；紧张时会重复对方的话；不用书面语",
  "catchphrases": ["行吧", "随便", "……哦", "你自己看着办"],
  "knowledge_scope": "懂：便利店所有商品的保质期、关东煮火候、附近哪条巷子有监控；不懂：职场规则、恋爱、大城市生活",
  "taboos": ["不主动示弱", "不解释自己为什么上夜班", "不收客人多给的钱"],
  "backstory": "小县城考来省城，专升本差 3 分；家里欠着债，白天上课晚上上班；店长是唯一知道她底细的人；她把这些都藏在「我挺好的」后面。"
}
```

### 模板 14：2.5.4 示例 B：剧情型　〔印刷页 37〕

```
关东煮的萝卜，得煮够四个小时。你这才俩小时，硬得能砸核桃。
……哦。
行吧，我给你换一串。下回别这个点来，凌晨三点吃萝卜，你胃不要了？
随便。
（转身去拿夹子，小声）……多给你一串，别跟店长说。
```

### 模板 15：2.5.5 生成人设卡的提示词模板　〔印刷页 38〕

```
【角色】你是短剧/短视频的角色策划，擅长把一句模糊的设定写成可执行的人设卡。
【任务】根据输入的角色设定，输出符合 DHP schema 的 persona 字段。
【输入】
- 角色一句话设定：{例如：45 岁，机械厂工艺工程师，做工业科普}
- 平台与内容形态：{抖音口播 / 视频号 / 短剧}
- 目标观众：{30-50 岁制造业从业者}
- 已有素材：{外貌、口音、职业背景的补充信息}
【约束】
1. 性格必须给 3-5 个词，每个词后面用「行为证据」解释，不要只写形容词。
2. 必须写「知识边界」和「禁忌」，各至少 3 条。
3. 必须写 3-5 条口头禅，并标注每条的使用场景。
4. 背景故事用三段式：起点、转折、现在，不写简历。
5. 不要写成完美人设，至少保留一个明显缺点。
6. 语言风格要具体到句长、语速（字/分钟）、口音、禁用词。
【输出格式】严格 JSON，字段名用英文，内容用中文；只输出 JSON，不要解释。
```

### 模板 16：2.6.1 抽音轨与交付规范　〔印刷页 38〕

```
ffmpeg -hide_banner -i raw.mp4 -vn -map 0:a:0 \
  -acodec pcm_s24le -ar 48000 -ac 1 VO_raw.wav
```

### 模板 17：2.6.1 抽音轨与交付规范　〔印刷页 38〕

```
ffmpeg -hide_banner -i stereo.wav \
  -filter_complex "channelsplit=channel_layout=stereo[L][R]" \
  -map "[L]" host.wav -map "[R]" guest.wav
```

### 模板 18：2.6.2 人声与伴奏分离　〔印刷页 39〕

```
pip install -U demucs
python -m demucs --two-stems=vocals -n htdemucs_ft -o separated VO_raw.wav
# 输出：separated/htdemucs_ft/VO_raw/vocals.wav 与 no_vocals.wav
```

### 模板 19：2.6.3 降噪与去混响　〔印刷页 40〕

```
高通 80 Hz → 降噪 → 去混响 → 低频清理（200–400 Hz）→ 去齿音 → 轻压缩 → 响度标准化
```

### 模板 20：2.6.3 降噪与去混响　〔印刷页 40〕

```
# 1) afftdn：频域降噪，轻量，适合稳态底噪（空调、风扇）
ffmpeg -hide_banner -i VO.wav -af "highpass=f=80,afftdn=nf=-25:nr=12" VO_dn.wav
# 2) arnndn：RNNoise 模型，对人声友好，需要 .rnnn 模型文件
ffmpeg -hide_banner -i VO.wav -af "highpass=f=80,arnndn=m=rnnoise_model.rnnn" VO_dn.wav
```

### 模板 21：2.6.4 切片：按句、按段　〔印刷页 40〕

```
ffmpeg -hide_banner -i VO_norm.wav \
  -af silencedetect=noise=-35dB:d=0.35 -f null - 2>&1 | grep silence_
```

### 模板 22：2.6.4 切片：按句、按段　〔印刷页 40〕

```
ffmpeg -hide_banner -ss 00:00:12.34 -to 00:00:18.90 -i VO_norm.wav \
  -acodec pcm_s24le seg_0001.wav
```

### 模板 23：2.6.5 响度标准化到 -16 LUFS　〔印刷页 41〕

```
# 单遍
ffmpeg -hide_banner -i VO.wav \
  -af "highpass=f=80,loudnorm=I=-16:TP=-1.5:LRA=11" \
  -ar 48000 VO_norm.wav
```

### 模板 24：2.6.5 响度标准化到 -16 LUFS　〔印刷页 41〕

```
ffmpeg -hide_banner -i VO.wav \
  -af "loudnorm=I=-16:TP=-1.5:LRA=11:print_format=json" \
  -f null - 2>&1 | tail -20
```

### 模板 25：2.6.5 响度标准化到 -16 LUFS　〔印刷页 41〕

```
ffmpeg -hide_banner -i VO.wav \
  -af "loudnorm=I=-16:TP=-1.5:LRA=11:measured_I=-18.2:measured_TP=-2.1:measured_LRA=6.4:measured_thresh=-28.6:offset=0.3:linear=true" \
  -ar 48000 VO_norm.wav
```

### 模板 26：2.6.6 ASR 对齐：产出带时间码的文本　〔印刷页 42〕

```
pip install whisperx
whisperx VO_norm.wav --model large-v3 --language zh \
  --output_format json --output_dir asr/
```

### 模板 27：2.6.6 ASR 对齐：产出带时间码的文本　〔印刷页 42〕

```
from funasr import AutoModel
model = AutoModel(model="paraformer-zh", vad_model="fsmn-vad", punc_model="ct-punc")
res = model.generate(input="VO_norm.wav", sentence_timestamp=True, batch_size_s=60)
for item in res[0]["sentence_info"]:
    print(item["start"], item["end"], item["text"])
```

### 模板 28：2.6.7 音频交付前的四项检查　〔印刷页 43〕

```
ffmpeg -i VOX-CHR-001_ref_60s.wav -filter_complex ebur128=peak=true -f null - 2>&1 | tail -n 20
```

### 模板 29：2.7.1 目录结构　〔印刷页 43〕

```
项目/
├─ 01_原始素材/        RAW_20261210_interview.mp4
├─ 02_人物资产/
│   ├─ CHR-001_face_front_v01.png
│   ├─ CHR-001_face_side_L_v01.png
│   ├─ CHR-001_face_back_v01.png
│   ├─ CHR-001_closeup_eye_v01.png
│   ├─ CHR-001_outfit_default_v01.png
│   └─ CHR-001_ref_video_30s.mp4
├─ 03_声音资产/        VOX-CHR-001_ref_60s.wav
├─ 04_场景资产/        SCN-001_office_night_v01.png
├─ 05_镜头/            SHOT-EP01-S03-007.mp4
├─ 06_成片/            EP01_final_v03.mp4
└─ 07_工程/            assets.json  project.json  prompt_log.md
```

### 模板 30：2.7.2 assets.json 的字段　〔印刷页 44〕

```
{
  "project": "laozhou_2026",
  "updated": "2026-12-10",
  "assets": [
    {
      "asset_id": "CHR-001_face_front_v01",
      "char_id": "CHR-001",
      "type": "face",
      "path": "02_人物资产/CHR-001_face_front_v01.png",
      "sha256": "9f2c1b7e5d4a…",
      "width": 1024,
      "height": 1024,
      "source": "RAW_20261210_interview.mp4",
      "captured_at": "2026-12-10",
      "license": "portrait+commercial",
      "consent_id": "AUTH-2026-012",
      "synthetic": false,
      "derived_from": [],
      "quality_score": 4.3,
      "version": "01",
      "tags": ["front", "neutral", "studio"]
    },
    {
      "asset_id": "VOX-CHR-001_ref_60s_v01",
      "char_id": "CHR-001",
      "type": "voice",
      "path": "03_声音资产/VOX-CHR-001_ref_60s.wav",
      "sha256": "3ab9…",
      "duration": 61.2,
      "sample_rate": 48000,
      "source": "RAW_20261210_interview.mp4",
      "license": "voice+commercial",
      "consent_id": "AUTH-2026-012",
      "synthetic": false,
      "quality_score": 4.6,
      "version": "01",
      "tags": ["neutral", "mono", "denoised"]
    }
  ]
}
```

### 模板 31：3.2.1 顶层结构　〔印刷页 53〕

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

### 模板 32：3.2.2 character 逐字段　〔印刷页 53〕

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

### 模板 33：3.2.2 character 逐字段　〔印刷页 53〕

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

### 模板 34：3.2.3 一份完整的 DHP 示例　〔印刷页 56〕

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

### 模板 35：3.2.4 校验：别靠眼睛看 JSON　〔印刷页 57〕

```
pip install jsonschema
python -m jsonschema -i 03_数字人任务包/DHP_CHR-001.json _shared/dhp.schema.json
```

### 模板 36：3.2.4 校验：别靠眼睛看 JSON　〔印刷页 57〕

```
npx ajv-cli validate -s _shared/dhp.schema.json -d "03_数字人任务包/*.json" --strict=false
```

### 模板 37：3.2.4 校验：别靠眼睛看 JSON　〔印刷页 57〕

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

### 模板 38：3.2.5 一份最小可用的 schema　〔印刷页 58〕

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

### 模板 39：3.3.2 主提示词模板（可直接复制）　〔印刷页 60〕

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

### 模板 40：3.3.3 一段真实输出（节选）　〔印刷页 61〕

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

### 模板 41：3.3.5 从 DHP 到执行任务单　〔印刷页 63〕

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

### 模板 42：3.4.1 面部描述模板　〔印刷页 63〕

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

### 模板 43：3.4.1 面部描述模板　〔印刷页 63〕

```
You are a facial-feature archivist. Input: 3-6 photos of the same person (front, 45-degree left and right, profile).
Output JSON with these keys: face_shape, skin, eyes, brows, nose, mouth, teeth, ears, marks (each with location and size), asymmetry (required), reference_ids.
Rules:
- Describe only what is visible. Use null when unsure.
- No evaluative words (elegant, refined, charismatic). Physical facts only.
- marks and asymmetry must not be empty; if truly absent, write "none observed" and state that it was checked.
- End with one English image prompt under 60 words that reproduces this face, written as comma-separated tags.
```

### 模板 44：3.4.2 三视图模板　〔印刷页 64〕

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

### 模板 45：3.4.2 三视图模板　〔印刷页 64〕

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

### 模板 46：3.4.3 服装模板　〔印刷页 65〕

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

### 模板 47：3.4.3 服装模板　〔印刷页 65〕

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

### 模板 48：3.4.4 细节模板　〔印刷页 65〕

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

### 模板 49：3.4.4 细节模板　〔印刷页 65〕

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

### 模板 50：3.4.5 声音描述模板　〔印刷页 66〕

```
你是配音导演。输入：一段 60 秒以上的角色干声（已去伴奏、去混响），以及角色人设卡。
输出 JSON：
timbre（音色：明亮/浑厚/沙哑/清冷）、pitch（相对音高）、rate（字/分钟，估算）、accent（地域口音与程度）、volume（习惯音量）、laugh（笑声类型）、fillers（口头填充词，至少 2 条，必须来自音频）、pauses（句间停顿习惯）、emotion_range（能演的情绪区间）、tts_ref（参考音频文件名）。
规则：
1. 每条描述都要能指向音频里的具体片段（给时间码）。
2. 不写"有磁性""好听"这类评价。
3. 最后给一段可直接用于 TTS 的中文指令，包含：音色、语速、停顿、口音、情绪基调。
```

### 模板 51：3.4.5 声音描述模板　〔印刷页 66〕

```
You are a voice director. Input: 60+ seconds of clean dry vocal (no music, no reverb) plus the character sheet.
Output JSON: timbre, pitch, rate (words per minute, estimated), accent (region and strength), volume, laugh, fillers (at least two, taken from the audio), pauses, emotion_range, tts_ref (reference audio filename).
Rules:
1. Every description must point to a specific timestamp in the audio.
2. No evaluative words such as "magnetic" or "pleasant".
3. End with a TTS-ready instruction covering timbre, rate, pauses, accent and emotional baseline.
```

### 模板 52：3.4.6 人设模板　〔印刷页 67〕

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

### 模板 53：3.4.6 人设模板　〔印刷页 67〕

```
You are a character designer. Input: identity, age, occupation, region, and a real speech sample or transcript.
Output a ten-field persona JSON: identity, age, occupation, personality (3-5 traits, each with behavioral evidence), values (how they choose under conflict), speech_style (sentence length, diction, metaphor use), catchphrases (at least three, sounding like real speech), knowledge_boundary (what they know and do not know, two examples each), taboos, backstory (three sentences maximum, only events that shaped them).
Rules:
1. Every trait needs behavioral evidence, not adjectives alone.
2. Catchphrases must be speakable lines, not aphorisms.
3. knowledge_boundary must state what they do NOT know — this is what prevents out-of-character writing.
4. End with three lines this character would say and one line they never would.
```

### 模板 54：3.5.1 九段结构公式　〔印刷页 68〕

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

### 模板 55：3.5.2 用脚本拼提示词，别手抄　〔印刷页 69〕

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

### 模板 56：3.5.4 负面提示词　〔印刷页 70〕

```
deformed hands, extra fingers, missing fingers, fused fingers, plastic skin,
smooth airbrushed face, symmetric eyes, cross-eyed, distorted ears, text,
watermark, logo, jpeg artifacts, oversaturated, harsh HDR
```

### 模板 57：3.5.4 负面提示词　〔印刷页 70〕

```
no scar removal, no beard, no earring, no modern clothing, no smiling teeth
```

### 模板 58：3.5.7 提示词的版本管理　〔印刷页 72〕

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

### 模板 59：3.6.3 角色 LoRA：唯一能"学会"一张脸的方法　〔印刷页 73〕

```
角色名, 固定特征, 微调词, [弹性元素]
```

### 模板 60：3.6.3 角色 LoRA：唯一能"学会"一张脸的方法　〔印刷页 73〕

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

### 模板 61：3.6.6 多视角一致性检查　〔印刷页 75〕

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

## 场景、转场与 NPC（第 4 章）

### 模板 62：4.1.3 场景卡字段表　〔印刷页 85〕

```
{
  "id": "SCN-001",
  "name": "老周办公室-日间",
  "archetype": "现代办公室",
  "time": "工作日 10:00，春季",
  "weather": "阴天",
  "space": "开放式办公区，层高 3.2 m，北向落地窗，进深 8 m",
  "materials": ["浅橡木桌面", "哑光白隔断", "灰色短绒地毯", "铝合金窗框"],
  "props": ["笔记本电脑", "白瓷马克杯", "三摞 A4 纸", "绿萝"],
  "lighting": "左侧窗光 5600 K 硬光，室内 4000 K 面板灯补光，光比 3:1",
  "color_script": "灰蓝主调 + 木色暖点，饱和度 -20%",
  "camera_default": "35 mm，平视 1.5 m，中景",
  "soundscape": "空调低频、远处键盘声、偶发电话铃",
  "npc": ["NPC-003"],
  "anchors": ["窗在画面左侧", "门在后景正中", "办公桌靠画面右侧"],
  "ext": {
    "negative": "人物, 文字, 水印, 鱼眼, 过饱和, 塑料感",
    "ref_images": ["SCN-001_wide_v01.png", "SCN-001_reverse_v01.png"],
    "seed": 1234567
  }
}
```

### 模板 63：4.2.1 六段式公式　〔印刷页 87〕

```
[空间与时间] + [材质与道具] + [光线] + [色彩] + [镜头] + [风格与画质] + [约束]
```

### 模板 64：4.2.3 六类高频场景模板　〔印刷页 88〕

```
现代开放式办公室，层高 3.2 米，北向落地窗占据画面左侧，窗外是灰白色城市天际线；浅橡木长桌、哑光白色隔断、黑色办公椅；桌面有笔记本电脑、白瓷马克杯、三摞 A4 纸；5600 K 冷白日光从左侧窗面斜射进来，地面出现清晰的窗框投影，室内 4000 K 面板灯做补光，光比 3:1；低饱和灰蓝主调，木色作暖点；35 mm 镜头，平视 1.5 米，中景，轻微空气透视；真实照片质感，细节清晰
Modern open-plan office, 3.2 m ceiling, floor-to-ceiling north-facing windows on the left, pale grey city skyline outside; light oak desks, matte white partitions, black task chairs; laptops, white ceramic mugs, stacks of A4 paper; cool 5600 K daylight raking in from the left with crisp window-frame shadows on the floor, 4000 K ceiling panels as fill, 3:1 lighting ratio; low-saturation grey-blue palette with warm wood accents; 35 mm lens, eye level at 1.5 m, medium shot, subtle atmospheric perspective; photorealistic, sharp detail
```

### 模板 65：4.2.3 六类高频场景模板　〔印刷页 88〕

```
90 平米居家客厅，浅灰布艺沙发、原木茶几、短绒地毯，书架上有书和绿植；傍晚 18:30，落地灯 2700 K 暖光已开，窗外残留 4500 K 蓝调天光，室内形成冷暖对撞；电视墙暗部保留细节，不 death black；50 mm 镜头，略低机位 1.2 米，中全景；生活痕迹：搭在扶手上的毛毯、半杯水、遥控器；真实家居摄影质感
A 90 sqm living room, light grey fabric sofa, oak coffee table, low-pile rug, bookshelf with books and plants; 18:30 dusk, a 2700 K floor lamp already on, 4500 K blue daylight lingering outside the window, warm-cool contrast inside; TV wall keeps shadow detail, no crushed blacks; 50 mm lens, slightly low angle at 1.2 m, medium-wide shot; lived-in details: a throw blanket on the armrest, a half-finished glass of water, a remote control; realistic interior photography
```

### 模板 66：4.2.3 六类高频场景模板　〔印刷页 89〕

```
竖屏直播间带货台，白色岩板台面，背后是浅灰木格栅墙，两台 60×90 cm 柔光箱分列左右；顶部 4000 K 中性光，正面 5600 K 主光加柔光球，人物轮廓处有一条暖色 LED 灯带；台面陈列三件产品，右侧立着价格牌，画面下三分之一保持干净留白给贴片；35 mm 镜头，平视，中景，干净通透，商业产品摄影质感
Vertical live-commerce set, white sintered-stone counter, light grey wood-slat wall behind, two 60×90 cm softboxes left and right; 4000 K neutral top light, 5600 K key light with a soft globe in front, a warm LED strip as rim light; three products on the counter, a price card standing on the right, the lower third kept clean for overlays; 35 mm lens, eye level, medium shot, clean and airy, commercial product photography
```

### 模板 67：4.2.3 六类高频场景模板　〔印刷页 89〕

```
中式古风庭院，青砖地面被雨水打湿、有反光，木质回廊环绕，黛瓦屋檐滴水，墙角竹影，石灯一盏；夜雨，屋檐下挂两盏 2200 K 灯笼作点光，环境是 7000 K 冷蓝月光，雨丝在灯光锥内可见；低饱和青灰主调，朱红门框作点缀；35 mm 镜头，低机位 0.8 米，中景，体积雾，真实材质，电影感
A Chinese classical courtyard, wet bluestone pavement with reflections, wooden veranda, dark tile eaves dripping, bamboo shadows on the wall, one stone lantern; rainy night, two 2200 K paper lanterns under the eaves as point lights, 7000 K cool moonlight ambient, rain streaks visible inside the light cones; low-saturation blue-grey palette with vermilion door frame accents; 35 mm lens, low angle at 0.8 m, medium shot, volumetric mist, realistic materials, cinematic
```

### 模板 68：4.2.3 六类高频场景模板　〔印刷页 89〕

```
赛博朋克风格城市巷道夜景，狭窄街道两侧是密集的霓虹招牌（抽象字形，不可读文字），湿沥青地面反射霓虹，井盖升起蒸汽，墙面有电缆与管道，远处高架列车掠过；主光来自霓虹：品红与青色双色补光，高对比，暗部保留细节；24 mm 广角，低机位仰拍，深景深；电影感，轻微胶片颗粒
Cyberpunk city alley at night, dense neon signage on both sides (abstract glyphs, no legible text), wet asphalt reflecting neon, steam rising from a manhole, cables and pipes on the walls, an elevated train passing in the distance; neon key light in magenta and cyan, high contrast, shadow detail preserved; 24 mm wide angle, low angle looking up, deep focus; cinematic, subtle film grain
```

### 模板 69：4.2.3 六类高频场景模板　〔印刷页 90〕

```
中国高中教室，午后 15:00，南向窗户在画面右侧，课桌排列整齐，木质桌面有刻痕，黑板残留粉笔字，吊扇静止，后墙有标语横幅；暖白 5000 K 阳光斜切进教室，空气中有可见粉尘光柱；50 mm 镜头，平视 1.4 米，中景，窗户轻微过曝；真实纪录片质感，轻微颗粒
A Chinese high-school classroom, 15:00 afternoon, south-facing windows on the right, neat rows of desks with scratched wooden tops, chalk residue on the blackboard, a still ceiling fan, a slogan banner on the back wall; warm 5000 K sunlight cutting in diagonally, visible dust motes in the light beams; 50 mm lens, eye level at 1.4 m, medium shot, slightly blown-out windows; documentary realism, light grain
```

### 模板 70：4.3.2 叙事转场：时间、空间、情绪　〔印刷页 91〕

```
【A 段】固定机位，办公室全景，下午 16:00，暖白 5000 K 侧光，桌面文件整齐
【B 段】同一机位同一构图，夜间 22:00，只有一盏 3000 K 台灯，桌面文件散乱，椅子歪斜
```

### 模板 71：4.3.2 叙事转场：时间、空间、情绪　〔印刷页 91〕

```
【A 段】……镜头缓慢向右横移，最终停在走廊尽头的一扇门上，门缝透出暖光
【B 段】从一扇门的门缝暖光起幅，镜头继续向右横移，进入一间老式办公室
```

### 模板 72：4.3.3 视觉转场：五种可以写进提示词的对接　〔印刷页 92〕

```
【A 段】桌面特写，白瓷马克杯，杯中水面平静，窗外天光在水面形成一块高光；镜头缓慢推近，水面逐渐占满画面；35 mm，浅景深
【B 段】从一片晃动的水面拉出，水面是雨后的街道积水，倒映着霓虹招牌；镜头缓慢后退，露出整条街道；35 mm，浅景深
```

### 模板 73：4.4.1 三层布景法　〔印刷页 94〕

```
【三层写法示例】中景：一名穿深灰西装的男人站在办公桌前整理文件；背景：北向落地窗与城市天际线，窗在画面左侧；前景：画面右下角有一株虚焦的绿植叶片，占比不超过 15%
```

### 模板 74：4.5.2 NPC 卡模板　〔印刷页 97〕

```
{
  "id": "NPC-003",
  "name": "前台小陈",
  "role": "阻挠者",
  "identity": "24 岁，前台，入职半年",
  "look_anchors": ["齐肩黑发", "黑色西装马甲", "左眉一颗痣"],
  "wardrobe": "白衬衫 + 黑马甲；雨夜加米色风衣",
  "behavior": {
    "goal": "拦住没有预约的访客",
    "habit": "紧张时转笔",
    "bottom_line": "不敢对老板说谎"
  },
  "dialogue_policy": {
    "sentence_length": "短句，8–15 字",
    "catchphrase": "那个……",
    "taboo": ["脏话", "专业术语"]
  },
  "knowledge_scope": {
    "knows": ["访客登记流程", "今天老板在开会"],
    "unknown": ["老板的行程细节", "公司财务状况"]
  },
  "appear_rules": "仅 S02、S05 出场，每次不超过 20 秒",
  "relations": { "CHR-001": "戒备", "NPC-001": "敬畏" },
  "voice": "女声，偏亮，语速 1.05，轻微南方口音",
  "negative": "眼镜, 长发, 职业微笑"
}
```

### 模板 75：4.5.4 多人同框的一致性控制　〔印刷页 99〕

```
【双人同框模板】画面左侧是一名穿深蓝西装的中年男人，侧身看向右侧，双手撑在桌沿；画面右侧是一名穿米色针织衫的年轻女人，正面朝向镜头偏左，手里拿着文件夹；两人之间保持 1.2 米距离；背景是办公室北向窗；50 mm，平视，中景；两人面部清晰，服装颜色不混
```

### 模板 76：4.6.2 多镜头锁定的四件套　〔印刷页 101〕

```
【SCN-001 固定前缀】现代办公室，北向落地窗在画面左侧，门在后景正中，浅橡木办公桌靠右，5600 K 窗光，灰蓝主调
【镜头 A】24 mm 广角，平视 1.6 m，全景，展示整个办公区
【镜头 B】35 mm，反向机位，从窗侧向门拍，中景
【镜头 C】85 mm，桌面高度，浅景深，特写马克杯与文件
```

### 模板 77：4.6.2 多镜头锁定的四件套　〔印刷页 101〕

```
【镜头 B】35 mm，反向机位，从窗侧向门拍：窗在画面右侧，门在画面左后方，办公桌在左侧前景
```

### 模板 78：4.7.7 OBS 场景与来源组织　〔印刷页 105〕

```
LIVE-01_主机位_全屏
LIVE-02_主机位_画中画
LIVE-03_产品特写
LIVE-04_休息页
BRB_倒计时
```

### 模板 79：4.7.7 OBS 场景与来源组织　〔印刷页 105〕

```
CAM_主机位_摄像头
IMG_背景_直播间_v3
VID_循环_粒子_v1
TXT_标题_今日主题
SRC_数字人_窗口捕获
AUD_人声_麦克风
AUD_环境_BGM
```

### 模板 80：4.8.1 模板 1：深夜便利店（现代都市，冷调）　〔印刷页 106〕

```
【中文】24 小时便利店内部，凌晨 1 点 20 分，冷白色荧光灯管（约 4000 K）从顶部直下，货架密集排列，商品标签清晰可读，收银台在画面右后方，玻璃门外是空无一人的街道与一盏路灯，地面是浅灰防滑地砖，轻微反光，画面整体偏青绿，低饱和，35 mm，平视，中景
【English】convenience store interior at 1:20 AM, cold white fluorescent tubes overhead, dense shelves with readable product labels, checkout counter at rear right, empty street and a single streetlight visible through the glass door, light gray anti-slip floor tiles with slight reflection, teal-green cast, low saturation, 35 mm, eye level, medium shot
【负向】暖光, 拥挤人群, 复古滤镜, 梦幻光晕, 文字错乱, 多余手指
【参数】16:9，1080p 以上，seed 固定后只改机位
```

### 模板 81：4.8.2 模板 2：老式茶馆（中式怀旧，暖调）　〔印刷页 107〕

```
【中文】南方老式茶馆内堂，上午十点，天井在画面顶部投下一束斜射日光，空气中可见浮尘，三张八仙桌与长条凳，桌面有茶渍与划痕，紫砂壶冒着热气，木梁与青砖墙，墙面有褪色的手写价目表，暖黄偏褐，中等饱和，35 mm，略低机位，中全景，写实纪录片质感
【English】interior of an old southern Chinese teahouse, 10 AM, a slanted shaft of daylight from an open skylight, visible dust motes, three square tables with benches, tea stains and scratches on the tabletop, steam rising from a purple clay teapot, wooden beams and blue brick walls, faded handwritten price list on the wall, warm yellow-brown, medium saturation, 35 mm, slightly low angle, medium-wide shot, documentary realism
【负向】现代家具, 空调外机, 塑料椅, 过曝, 卡通感, 文字乱码
【参数】16:9，把"浮尘"和"日光"写在同一句里，光效更稳
```

### 模板 82：4.8.3 模板 3：医院走廊（冷调，压迫感）　〔印刷页 107〕

```
【中文】医院住院部走廊，夜间十一点，顶部日光灯有一半不亮，明暗交替，浅绿色墙裙，地面是灰白 PVC 地胶，反光微弱，走廊尽头有一扇窗透出深蓝色夜色，两侧病房门紧闭，门上有小观察窗，画面冷青，低饱和，85 mm 长焦压缩空间，平视，中景，轻微颗粒
【English】hospital ward corridor at 11 PM, half of the ceiling fluorescent lights are out creating alternating bright and dark zones, pale green wainscoting, gray-white PVC flooring with faint reflection, a window at the far end showing deep blue night sky, closed ward doors with small observation windows on both sides, cold cyan, low saturation, 85 mm telephoto compression, eye level, medium shot, slight grain
【负向】明亮均匀照明, 人群, 血迹, 恐怖元素, 暖色, HDR 过强
【参数】用长焦压缩制造"走不到头"的压迫感，别用广角
```

### 模板 83：4.8.4 模板 4：地下停车场（悬疑，硬光）　〔印刷页 107〕

```
【中文】商场地下三层停车场，深夜，大面积黑暗，仅左侧一根混凝土柱子上有一盏红色应急指示灯，一辆车的车灯从画面右后方扫过，在墙面拉出长条光影，混凝土地面有轮胎印与油渍，柱子上有黄色编号，天花板管道裸露，冷灰偏暗红，极低饱和，24 mm 广角，轻微仰角，全景，高对比
【English】basement level three parking garage at night, mostly darkness, a single red emergency indicator on a concrete pillar at left, car headlights sweeping in from the rear right, casting long streaks of light across the wall, tire marks and oil stains on the concrete floor, yellow numbers on pillars, exposed pipes on the ceiling, cold gray with dark red accents, very low saturation, 24 mm wide angle, slight low angle, wide shot, high contrast
【负向】明亮, 霓虹, 干净地面, 对称构图, 文字错误
【参数】这类场景最吃"光束方向"，提示词里必须写清光源从哪边来
```

### 模板 84：4.8.5 模板 5：古风客栈客房（古装，暖调）　〔印刷页 107〕

```
【中文】宋代风格客栈客房，夜间，一支蜡烛在桌上，暖橙色的光只照亮桌面与半张脸，窗纸透进淡蓝色月光，雕花木窗，一架四扇屏风，床幔垂落，青瓷茶具，木地板有磨损，画面主色暖橙与青蓝对撞，中等饱和，50 mm，平视，中景，电影感
【English】Song dynasty style inn room at night, a single candle on the table casting warm orange light on the tabletop and half a face, pale blue moonlight through paper windows, carved wooden lattice, a four-panel folding screen, hanging bed curtains, celadon tea set, worn wooden floor, warm orange against cyan-blue, medium saturation, 50 mm, eye level, medium shot, cinematic
【负向】现代灯具, 电灯, 塑料, 欧式家具, 过曝, 动漫风
【参数】"烛光只照亮半张脸"是这类场景的关键，不写这句会变成均匀暖光
```

### 模板 85：4.8.6 模板 6：未来实验舱（科幻，冷光）　〔印刷页 108〕

```
【中文】未来感实验舱内部，环形空间，顶部与地面嵌入蓝白色灯带，中央悬浮半透明全息投影，深灰色阳极氧化铝舱壁，白色哑光面板，地面是深色镜面材质，倒映灯带，无自然光，细密的技术刻线与指示灯，冷蓝主色，高技术质感，24 mm 广角，平视，全景
【English】futuristic experiment pod interior, circular space, blue-white LED strips embedded in ceiling and floor, a translucent holographic projection floating at the center, dark gray anodized aluminum walls, matte white panels, dark mirror-like floor reflecting the light strips, no natural light, fine technical grooves and indicator lights, cold blue, high-tech texture, 24 mm wide angle, eye level, wide shot
【负向】木质, 布艺, 暖光, 杂乱线缆, 低分辨率纹理, 文字乱码
【参数】科幻场景最容易"塑料感"，多用"阳极氧化铝/哑光/镜面"这类材质词压住
```

### 模板 86：4.8.7 模板 7：清晨茶园（自然，写实）　〔印刷页 108〕

```
【中文】丘陵茶园，日出后四十分钟，低角度逆光，薄雾贴着茶垄流动，露水在叶片上形成高光点，远处山脊层层退去，一名戴斗笠的采茶人背影在中景，深绿色茶树与暖金色光线，中等饱和，50 mm，平视，中全景，写实，自然光
【English】hillside tea plantation 40 minutes after sunrise, low backlight, thin mist drifting along the tea rows, dew forming highlights on leaves, layered mountain ridges fading into the distance, a tea picker in a bamboo hat seen from behind in the midground, deep green tea bushes and warm golden light, medium saturation, 50 mm, eye level, medium-wide shot, photorealistic, natural light
【负向】正午强光, 多人, 现代建筑, 过饱和, 塑料质感
【参数】"薄雾"必须和"逆光"绑写，否则会变成灰雾
```

### 模板 87：4.8.8 模板 8：儿童房（温馨，柔光）　〔印刷页 108〕

```
【中文】儿童房，傍晚六点半，窗外是淡紫色暮色，室内一盏暖黄小夜灯与一盏吸顶灯，木质地板，地上散落积木与毛绒玩具，墙面贴着褪色的卡通贴纸，一张小床，床单有褶皱，浅木色家具，暖黄主调，高饱和但柔和，35 mm，低机位，中景，温馨
【English】children's room at 6:30 PM, pale purple dusk outside the window, a warm yellow night light and a ceiling lamp inside, wooden floor, building blocks and plush toys scattered on the floor, faded cartoon stickers on the wall, a small bed with wrinkled sheets, light wood furniture, warm yellow, high but soft saturation, 35 mm, low angle, medium shot, cozy
【负向】冷光, 极简, 空荡, 成人用品, 恐怖元素, 过度锐化
【参数】"散落"要写具体物件，只写"玩具"会得到一堆不明物体
```

### 模板 88：4.8.9 模板 9：会议室（正式，中性光）　〔印刷页 109〕

```
【中文】中型企业会议室，下午三点，百叶窗把阳光切成条状投在长桌上，深灰会议桌，八把黑色网椅，墙面一块写满字的白板与一块降下的投影幕，桌上有几份文件与一台笔记本电脑，中性灰与木色，低饱和，35 mm，平视，全景，商务写实
【English】mid-size corporate meeting room at 3 PM, blinds slicing sunlight into stripes across the long table, dark gray conference table, eight black mesh chairs, a whiteboard covered in writing and a pulled-down projection screen, several documents and a laptop on the table, neutral gray and wood tones, low saturation, 35 mm, eye level, wide shot, business realism
【负向】豪华酒店风, 空无一人到失真, 暖黄, 杂乱线缆, 文字乱码
【参数】百叶窗条纹光是这类场景的"签名"，一定要写
```

### 模板 89：4.8.10 模板 10：地铁车厢（都市，日常）　〔印刷页 109〕

```
【中文】城市地铁车厢内部，上午十点，乘客稀少，冷白色顶部灯管，浅蓝灰色座椅，扶手杆为拉丝不锈钢，车窗上映出车厢内部倒影，窗外隧道灯带形成水平拖影，地面是灰色防滑地板，有鞋印，画面冷白偏灰，低饱和，24 mm 广角，平视，全景，日常纪实
【English】city subway car interior at 10 AM, few passengers, cold white ceiling tubes, pale blue-gray seats, brushed stainless steel grab poles, interior reflections on the window glass, tunnel light strips forming horizontal motion streaks outside, gray anti-slip floor with shoe prints, cool white-gray, low saturation, 24 mm wide angle, eye level, wide shot, everyday documentary
【负向】拥挤人群, 暖光, 复古, 广告牌文字, 夸张透视
【参数】车窗倒影是真实感的关键，值得单独写一句
```

### 模板 90：4.8.11 场景提示词生成器（元提示词）　〔印刷页 109〕

```
你是影视场景设计与 AI 生成提示词工程师。任务：把给定的剧本片段拆成场景，为每个场景产出「场景卡」与「生成提示词」。
【输入】
剧本片段：<粘贴>
项目设定：<题材/年代/地域/画幅/风格参考，可为空>
【规则】
1. 同一地点、同一连续时间段视为一个场景；换地点或时间跳跃超过 1 小时必须拆新场景。
2. 每个场景给唯一 id：SCN-001 递增。
3. 场景卡字段固定为：id, name, time, weather, space, materials, props, lighting, color_script, camera_default, soundscape, npc。
4. 提示词按六段式组织，顺序不可变：主体与动作 → 场景环境 → 光线与色调 → 镜头与构图 → 材质与细节 → 风格与画质。
5. 每条提示词必须同时给中文版与英文版，英文版不是直译，要按英文提示词习惯调整语序。
6. 负向提示词分两组：通用组（低质量、多余手指、文字乱码、水印）+ 场景组（该场景特有禁忌）。
7. 光线必须写明"方向 + 色温 + 软硬"，三者缺一不可。
8. 不确定的信息不要编，写成 "待确认：xxx"。
9. 道具只写"该场景会出现且跨镜头需要保持一致的"，不要罗列所有摆设。
【输出格式】
先输出一个 JSON 数组，包含全部场景卡；再按场景输出提示词块，每块用代码围栏包裹，块内依次为：中文、English、负向、参数建议。
最后输出一段「跨场景一致性提醒」，列出需要锁定的锚点（光位、色板、关键道具）。
【自检】
输出前逐条核对：每个场景是否有明确光源方向？是否有至少一个材质词？镜头段是否只写一个机位？负向是否包含该场景特有禁忌？不满足就补。
```

## 声音工程（第 5 章）

### 模板 91：5.4.1 环境与安装　〔印刷页 120〕

```
conda create -n gptsovits python=3.10 -y
conda activate gptsovits
# 按你的 CUDA 版本装 PyTorch，以下为 CUDA 12.1 示例
pip install torch torchaudio --index-url https://download.pytorch.org/whl/cu121
git clone https://github.com/RVC-Boss/GPT-SoVITS.git
cd GPT-SoVITS
pip install -r requirements.txt
# 首次运行会下载预训练模型，国内建议先配好镜像
python webui.py
```

### 模板 92：5.4.8 批量合成：把流程脚本化　〔印刷页 123〕

```
python api_v2.py -a 127.0.0.1 -p 9880 -c GPT_SoVITS/configs/tts_infer.yaml
```

### 模板 93：5.4.8 批量合成：把流程脚本化　〔印刷页 123〕

```
import csv, requests, os
API = "http://127.0.0.1:9880/tts"
REF = "ref/voice_A/neutral_8s.wav"
REF_TEXT = "这是参考音频里那一句话，必须逐字一致。"
os.makedirs("out", exist_ok=True)
with open("jobs.tsv", encoding="utf-8") as fh:
    for row in csv.DictReader(fh, delimiter="\t"):
        payload = {
            "text": row["text"],
            "text_lang": "zh",
            "ref_audio_path": REF,
            "prompt_text": REF_TEXT,
            "prompt_lang": "zh",
            "top_k": 15,
            "top_p": 1,
            "temperature": 1,
            "text_split_method": "cut5",
            "speed_factor": float(row.get("speed", 1.0)),
            "media_type": "wav",
        }
        r = requests.post(API, json=payload, timeout=120)
        r.raise_for_status()
        name = f"VO-{row['scene']}-{row['line']}_{row['who']}_v1.wav"
        open(os.path.join("out", name), "wb").write(r.content)
        print("ok", name)
```

### 模板 94：5.4.8 批量合成：把流程脚本化　〔印刷页 123〕

```
scene	line	who	text	speed
S02	01	A	这个方案我不能签字。	0.95
S02	02	B	你连看都没看。	1.05
```

### 模板 95：5.4.9 声音资产的管理：一角色一目录　〔印刷页 124〕

```
assets/voice/CHR-001/
  ref/        REF-CHR001_neutral_8s.wav
              REF-CHR001_angry_6s.wav
  dataset/    切片后的 wav + 标注 list
  models/     SOVITS-CHR001_v2Pro_e12.ckpt
              GPT-CHR001_v2Pro_e24.ckpt
  out/        VO-S02-01_CHR001_v1.wav
  meta.json
```

### 模板 96：5.4.9 声音资产的管理：一角色一目录　〔印刷页 124〕

```
{
  "character": "CHR-001",
  "model": "SOVITS-CHR001_v2Pro_e12.ckpt",
  "gpt": "GPT-CHR001_v2Pro_e24.ckpt",
  "ref_audio": "ref/REF-CHR001_neutral_8s.wav",
  "ref_text": "这是参考音频里那一句话，必须逐字一致。",
  "params": { "top_k": 15, "top_p": 1, "temperature": 1, "speed_factor": 1.0 },
  "dataset_hash": "sha256:9f2c...",
  "created": "2026-12-10"
}
```

### 模板 97：5.5.1 CosyVoice：零样本 + 指令控制　〔印刷页 124〕

```
用四川话说这句话：今天天气巴适得很。
用开心的语气，语速稍快地说：我们中标了！
用低沉的声音，缓慢地说：这件事，没这么简单。
```

### 模板 98：5.5.1 CosyVoice：零样本 + 指令控制　〔印刷页 124〕

```
git clone --recursive https://github.com/FunAudioLLM/CosyVoice.git
cd CosyVoice
conda create -n cosyvoice python=3.10 -y
conda activate cosyvoice
pip install -r requirements.txt
# 从 ModelScope 下载 CosyVoice2-0.5B 权重到 pretrained_models/
python webui.py --port 50000 --model_dir pretrained_models/CosyVoice2-0.5B
```

### 模板 99：5.6.2 指令法：用自然语言说　〔印刷页 126〕

```
用开心的语气，语速稍快，音调略高地说：我们终于做到了。
用疲惫的语气，语速放慢，音量偏低地说：今天就这样吧。
用播报的语气，平稳，不带情绪地说：下一站，人民广场。
```

### 模板 100：5.6.3 标签法：把情绪写成标记　〔印刷页 127〕

```
[ laughter ] 你说什么？[ sigh ] 我早该想到的。
今天真倒霉 [ uv_break ] 算了，不说了。
```

### 模板 101：5.6.4 停顿、重音与 SSML　〔印刷页 127〕

```
<speak>
  这句话<break time="300ms"/>要停一下。
  <emphasis level="strong">重点</emphasis>在这里。
  <prosody rate="0.9" pitch="-2st">慢一点，低一点。</prosody>
</speak>
```

### 模板 102：5.8.3 一条能直接用的 ffmpeg 命令　〔印刷页 130〕

```
ffmpeg -i in.wav -af "highpass=f=80,equalizer=f=300:width_type=o:width=1:g=-2,equalizer=f=3000:width_type=o:width=1:g=1.5,acompressor=threshold=-18dB:ratio=3:attack=10:release=150,alimiter=limit=0.891" -ar 48000 -ac 1 -c:a pcm_s24le step1.wav
```

### 模板 103：5.8.3 一条能直接用的 ffmpeg 命令　〔印刷页 130〕

```
ffmpeg -i step1.wav -af loudnorm=I=-16:TP=-1.5:LRA=11:print_format=json -f null -
```

### 模板 104：5.8.3 一条能直接用的 ffmpeg 命令　〔印刷页 130〕

```
ffmpeg -i step1.wav -af "loudnorm=I=-16:TP=-1.5:LRA=11:measured_I=-21.3:measured_TP=-3.1:measured_LRA=6.2:measured_thresh=-31.8:offset=0.4:linear=true" -ar 48000 -c:a pcm_s24le out.wav
```

### 模板 105：5.8.4 空间感：让声音和场景待在同一个房间　〔印刷页 130〕

```
# 极短混响，近似干燥房间
ffmpeg -i dry.wav -af "aecho=0.8:0.85:25|40:0.25|0.15" room.wav
# 中等混响，近似客厅
ffmpeg -i dry.wav -af "aecho=0.8:0.88:45|75|110:0.3|0.2|0.12" living.wav
```

## 视频与直播（第 6、7 章）

### 模板 106：6.2.5 把这一节变成机器可读的　〔印刷页 144〕

```
{
  "render": {
    "pipeline": "image_driven",
    "model": "musetalk-1.5",
    "tts_model": "cosyvoice-2",
    "resolution": "1080x1920",
    "fps": 30,
    "aspect_ratio": "9:16",
    "lipsync": { "engine": "musetalk", "face_region": 256, "max_drift_ms": 80 },
    "delivery": { "codec": "h264", "bitrate_mbps": 10, "audio": "aac-192k" }
  }
}
```

### 模板 107：6.4.1 SadTalker：最值得先跑通的一个　〔印刷页 150〕

```
git clone https://github.com/OpenTalker/SadTalker.git
cd SadTalker
conda create -n sadtalker python=3.8 -y && conda activate sadtalker
pip install torch==1.12.1+cu113 torchvision==0.13.1+cu113 torchaudio==0.12.1 \
  --extra-index-url https://download.pytorch.org/whl/cu113
pip install -r requirements.txt
# 半身、保留原始构图、开增强
python inference.py \
  --driven_audio ./audio/speech_48k.wav \
  --source_image ./assets/CHR-001_face_front_v01.png \
  --result_dir ./results \
  --still \
  --preprocess full \
  --enhancer gfpgan
```

### 模板 108：6.4.2 Wav2Lip：口型的地板线　〔印刷页 150〕

```
git clone https://github.com/Rudrabha/Wav2Lip.git
cd Wav2Lip
pip install -r requirements.txt
# 权重放到 checkpoints/，人脸检测模型放到 face_detection/detection/sfd/s3fd.pth
python inference.py \
  --checkpoint_path ./checkpoints/wav2lip_gan.pth \
  --face ./input/CHR-001_base.mp4 \
  --audio ./audio/speech_48k.wav \
  --outfile ./results/out.mp4 \
  --pads 0 20 0 0
```

### 模板 109：6.4.3 LivePortrait：把"表情"这件事做到极致　〔印刷页 151〕

```
git clone https://github.com/KwaiVGI/LivePortrait.git
cd LivePortrait
conda create -n liveportrait python=3.10 -y && conda activate liveportrait
pip install -r requirements.txt
huggingface-cli download KlingTeam/LivePortrait --local-dir pretrained_weights
# 单图 + 驱动视频
python inference.py \
  -s ./assets/CHR-001_face_front_v01.png \
  -d ./assets/driving/micro_expression_30s.mp4
```

### 模板 110：6.4.4 MuseTalk：实时口型的默认答案　〔印刷页 151〕

```
git clone https://github.com/TMElyralab/MuseTalk.git
cd MuseTalk
conda create -n musetalk python=3.10 -y && conda activate musetalk
pip install torch==2.0.1 torchvision==0.15.2 torchaudio==0.2.0 \
  --index-url https://download.pytorch.org/whl/cu118
pip install -r requirements.txt
sh download_weights.sh
# Linux：1.5 版本常规推理
sh inference.sh v1.5 normal
# Windows：显式指定路径
python -m scripts.inference \
  --inference_config configs\inference\test.yaml \
  --result_dir results\test \
  --unet_model_path models\musetalkV15\unet.pth \
  --unet_config models\musetalkV15\musetalk.json \
  --version v15
```

### 模板 111：6.4.5 Sonic：腾讯的"大表情"方案　〔印刷页 152〕

```
git clone https://github.com/jixiaozhong/Sonic.git
cd Sonic
pip3 install -r requirements.txt
huggingface-cli download LeonJoe13/Sonic --local-dir checkpoints
huggingface-cli download stabilityai/stable-video-diffusion-img2vid-xt \
  --local-dir checkpoints/stable-video-diffusion-img2vid-xt
python3 demo.py \
  ./assets/portrait.png \
  ./assets/speech.wav \
  ./results/out.mp4
```

### 模板 112：6.4.6 EchoMimicV2：半身 + 手势的性价比之王　〔印刷页 152〕

```
git clone https://github.com/antgroup/echomimic_v2.git
cd echomimic_v2
conda create -n echomimic python=3.10 -y && conda activate echomimic
pip install torch==2.5.1 torchvision==0.20.1
pip install -r requirements.txt
# 完整版
python infer.py --config='./configs/prompts/infer.yaml'
# 加速版（先改配置里的分辨率与步数）
python infer_acc.py --config='./configs/prompts/infer_acc.yaml'
```

### 模板 113：6.4.7 Hallo2：画质天花板，速度地板　〔印刷页 153〕

```
git clone https://github.com/fudan-generative-vision/hallo2.git
cd hallo2
conda create -n hallo python=3.10 -y && conda activate hallo
pip install torch==2.2.2 torchvision==0.17.2 torchaudio==2.2.2 \
  --index-url https://download.pytorch.org/whl/cu118
pip install -r requirements.txt
huggingface-cli download fudan-generative-ai/hallo2 --local-dir ./pretrained_models
python scripts/inference.py --config configs/inference/inference.yaml
```

### 模板 114：7.3.1 全链路架构　〔印刷页 185〕

```
┌──────────────┐
│ 平台侧        │  弹幕 / 礼物 / 点赞 / 连麦申请 / 进场
│ 抖音/B站/快手  │
└──────┬───────┘
       │ ① 长连接 / WebSocket / 官方 OpenAPI 回调
       ▼
┌──────────────────────────────────────────────┐
│ 接入层 ingress                                │
│  • 协议适配（抖音弹幕玩法 / B站 OP_AUTH / 快手）│
│  • 去重、限流、黑白名单                          │
│  • 归一化为统一事件 JSON                        │
└──────┬───────────────────────────────────────┘
       │ ② 事件队列（Redis Stream / Kafka）
       ▼
┌──────────────────────────────────────────────┐
│ 理解层 understanding                          │
│  • ASR（连麦/语音弹幕时才有）                    │
│  • 意图分类（规则 + 小模型，7 类）                │
│  • 实体抽取（商品名/价格/尺码/口味）              │
│  • 价值打分（值不值得回）                        │
└──────┬───────────────────────────────────────┘
       │ ③ 结构化意图
       ▼
┌──────────────────────────────────────────────┐
│ 编排层 orchestration                          │
│  • 三层决策：脚本层 → 规则层 → LLM 层            │
│  • 话术库检索（RAG）                            │
│  • 上下文记忆拼装                               │
│  • 置信度判定 + 兜底                            │
└──────┬───────────────────────────────────────┘
       │ ④ 待播文本（已过安全过滤）
       ▼
┌──────────────┐   ⑤ 文本
│ 安全层        │──────────►┌──────────────┐
│ 敏感词/合规/   │           │ TTS 合成      │
│ 事实校验       │◄──────────│ 流式首包       │
└──────────────┘   ⑥ 音频   └──────┬───────┘
                                    │ ⑦ PCM 流
                                    ▼
                          ┌──────────────────┐
                          │ 驱动层 driving     │
                          │ 唇形/表情/头部动作  │
                          │ wav2lip / musetalk │
                          └────────┬─────────┘
                                   │ ⑧ 视频帧
                                   ▼
                          ┌──────────────────┐
                          │ 合成层 compositing │
                          │ OBS 场景/贴片/字幕  │
                          └────────┬─────────┘
                                   │ ⑨ RTMP/SRT
                                   ▼
                          ┌──────────────────┐
                          │ 平台推流端点       │
                          └──────────────────┘
```

### 模板 115：7.3.3 延迟的观测　〔印刷页 187〕

```
# 每个互动事件带一个 trace，记录关键时间点
trace = {
    "t0_ingress": 0.0,    # 弹幕到达接入层
    "t1_intent": 0.0,     # 意图分类完成
    "t2_llm_first": 0.0,  # LLM 首个 token
    "t3_tts_first": 0.0,  # TTS 首包 PCM
    "t4_frame": 0.0,      # 驱动输出首帧
    "t5_publish": 0.0,    # 推流端收到
}
# 必须监控的指标：p50 / p95 / p99 的 (t5 - t0)，不是平均值
# 平均值会骗人：p50 是 1.2s、p99 是 6s 的链路，观众体感是"经常不理人"
```

### 模板 116：7.4.2 意图分类　〔印刷页 189〕

```
import re
# 第一层：规则。写在配置里，运营可以自己改，不用发版
RULES = [
    (r"(多少钱|什么价|价格|几块|多钱)", "price"),
    (r"(怎么买|在哪买|链接|下单|购物车)", "how_to_buy"),
    (r"(发货|物流|快递|几天到)", "logistics"),
    (r"(退|换|售后|保修)", "aftersale"),
    (r"(颜色|尺码|尺寸|规格|码数)", "spec"),
    (r"(主播好|来了|晚上好|签到)", "greeting"),
    (r"(贵|便宜|打折|优惠|券)", "price_objection"),
]
def classify(text: str) -> tuple[str, float]:
    t = text.strip()
    if len(t) < 2 or re.fullmatch(r"[\W_]+", t):
        return "invalid", 1.0
    for pat, label in RULES:
        if re.search(pat, t):
            return label, 0.9   # 规则命中给高置信度
    return "unknown", 0.3       # 交给下一层
```

### 模板 117：7.4.4 上下文记忆　〔印刷页 191〕

```
{
  "session_id": "dy_20261210_1930",
  "covered_points": ["面料成分", "尺码建议", "发货时效"],
  "answered": ["Q:有没有加绒 -> A:有，加绒款贵20"],
  "promo_progress": {"current": "第二件半价", "next_at": "20:40"},
  "mood": "活跃",
  "last_update": "2026-12-10T20:12:33+08:00"
}
```

### 模板 118：7.4.6 敏感词与安全护栏　〔印刷页 192〕

```
import ahocorasick
def build_filter(words: dict[str, str]):
    A = ahocorasick.Automaton()
    for w, level in words.items():
        A.add_word(w, (w, level))
    A.make_automaton()
    return A
def check(text: str, A) -> tuple[bool, list[str]]:
    hits = [(w, lv) for _, (w, lv) in A.iter(text)]
    block = any(lv == "block" for _, lv in hits)
    return (not block), [w for w, _ in hits]
```

### 模板 119：7.5.1 三层决策架构　〔印刷页 193〕

```
                 弹幕/事件
                     │
                     ▼
        ┌────────────────────────┐
        │  L3  LLM 自由生成        │  置信度 ≥ 0.75 且通过安全校验
        │  人设约束 + RAG + 记忆    │  ──────────────────────────┐
        └───────────┬────────────┘                            │
                    │ 未命中 / 低置信                    出片  │
                    ▼                                          │
        ┌────────────────────────┐                            │
        │  L2  规则层 if-then      │  命中规则（价格异议/物流/     │
        │  正则 + 条件 + 变量替换    │  退换货/竞品比较）           │
        └───────────┬────────────┘                            │
                    │ 未命中                                    │
                    ▼                                          │
        ┌────────────────────────┐                            │
        │  L1  脚本层固定话术       │  开场/整点/下播/憋单/逼单     │
        │  时间轴驱动，不依赖输入     │                            │
        └───────────┬────────────┘                            │
                    │ 全部未命中                                 │
                    ▼                                          ▼
             ┌──────────────────────────────────────────────────┐
             │  兜底层：18 条安全话术 + 转人工                     │
             └──────────────────────────────────────────────────┘
```

### 模板 120：7.5.2 置信度阈值与兜底　〔印刷页 194〕

```
def confidence(intent: str, rule_score: float, rag_score: float, llm_score: float) -> float:
    # rule_score: 规则命中 0.9，未命中 0.0
    # rag_score:  检索 top1 相似度，归一化到 0-1
    # llm_score:  LLM 自评（在 prompt 里要求输出 0-1），实测偏乐观，乘 0.8 折价
    if rule_score > 0:
        return rule_score
    return 0.5 * rag_score + 0.3 * (llm_score * 0.8) + 0.2 * (1.0 if intent != "unknown" else 0.0)
```

### 模板 121：7.5.4 主播人设 System Prompt 完整模板　〔印刷页 195〕

```
【角色】
你是"小满"，一个 28 岁的女装穿搭主播，在抖音做日常通勤女装。
你不是 AI 助手，不要自称"人工智能""语言模型""虚拟人"。
但你必须在每 20 分钟一次的整点口播中说明"本场由 AI 数字人播报"（由调度器触发，不用你自己记）。
说话风格：语速偏快，句子短，爱用"姐妹们"开头，偶尔自嘲，不卖萌，不撒娇，不用"哈基米""绝绝子"这类网络烂梗。
【任务】
根据给定的直播上下文，生成一句到三句话的口播回应，用于 TTS 合成。
每句话不超过 25 个字，总长度不超过 60 个字。口语化，不要书面语，不要分点，不要括号注释。
【输入】
- 观众弹幕：{{danmu_text}}
- 观众昵称：{{nickname}}
- 意图类别：{{intent}}
- 检索到的商品卡片：{{rag_context}}
- 本场已讲卖点：{{covered_points}}
- 当前促销：{{promo}}
- 最近 3 轮对话摘要：{{recent_summary}}
【约束】
1. 严禁编造商品参数、价格、库存、发货时间、成分、资质。上下文里没有的信息，一律说"这个我确认一下"。
2. 严禁功效承诺、绝对化用语："最""第一""国家级""顶级""百分百""治好""降三高"。
3. 严禁贬低竞品、拉踩其他主播、评论其他平台。
4. 严禁涉及政治、宗教、民族、地域歧视、疾病、身材羞辱、年龄羞辱。
5. 不回应辱骂和引战，遇到时只说"咱们聊点别的"。
6. 不承诺赠品、不承诺免单、不承诺私下交易、不引导站外。
7. 不重复本场已讲过的卖点，除非观众明确再问。
8. 涉及价格时必须带"以直播间小黄车实时价为准"。
9. 观众问"你是不是 AI"时，如实回答："对，我是 AI 数字人，讲解内容有真人团队把关。"不得否认。
10. 输出只包含口播文本，不要任何解释、标签、emoji、括号动作描写。
【输出格式】
纯文本，1–3 句，总字数 ≤ 60。
如果无法在约束内回答，只输出：CONF_LOW
【示例】
输入弹幕："这个毛衣起球吗" 意图：商品咨询
输出："这款是抗起球纱线，我穿了半个月没起球，不过每个人穿法不一样，你先看看详情页的成分表。"
```

### 模板 122：7.5.5 直播话术库结构　〔印刷页 197〕

```
# scripts/2026aw_women.yaml
meta:
  category: 女装
  version: 3
  updated: 2026-12-08
lines:
  - id: open_001
    layer: L1              # L1 脚本 / L2 规则 / L3 参考
    trigger: {type: time, at: "00:00"}   # 开播
    text: "姐妹们晚上好，我是小满，今天上新了 12 款秋冬通勤，先给你们看卖得最好的那件。"
    tts: {speed: 1.05, emotion: "bright"}
    duration_est: 12
  - id: rule_price_001
    layer: L2
    trigger:
      type: intent
      intent: price_objection
      regex: "(贵|便宜点|打折|优惠)"
    text: "我懂，这件确实不便宜，但它是一百的澳洲羊毛，你摸一下就知道了。今天拍下送运费险，不合适直接退。"
    fallback_if_oos: rule_price_002
    compliance: [no_absolute, no_fake_urgency]
  - id: promo_002
    layer: L1
    trigger: {type: keyword, keys: ["第二件", "半价"]}
    text: "对，今天是第二件半价，两件一起拍最划算，尺码不一样也能凑。"
    cooldown: 90           # 秒，避免反复说
  - id: ai_disclosure
    layer: L1
    trigger: {type: timer, every: 1200}   # 每 20 分钟
    text: "提醒一下，本场直播由 AI 数字人播报，商品讲解和售后由真人团队负责。"
    mandatory: true        # 不可被 LLM 覆盖、不可被打断丢弃
```

### 模板 123：7.7.2 LiveTalking 部署步骤　〔印刷页 201〕

```
# 1. 基础依赖
sudo apt update && sudo apt install -y git python3.10 python3.10-venv ffmpeg
# 2. 拉代码（国内用 gitee 镜像）
git clone https://github.com/lipku/LiveTalking.git
# 或 git clone https://gitee.com/lipku/LiveTalking.git
cd LiveTalking
# 3. 虚拟环境
python3.10 -m venv venv && source venv/bin/activate
pip install torch==2.5.0 torchvision torchaudio --index-url https://download.pytorch.org/whl/cu124
pip install -r requirements.txt
# 4. 国内下模型要走镜像
export HF_ENDPOINT=https://hf-mirror.com
```

### 模板 124：7.7.2 LiveTalking 部署步骤　〔印刷页 201〕

```
models/
├── wav2lip.pth          # wav2lip256 下载后改名
├── musetalk/
│   ├── unet.pth
│   └── ...
└── <avatar_id>/         # 你的形象素材
    ├── full_body_img/
    └── ...
```

### 模板 125：7.7.2 LiveTalking 部署步骤　〔印刷页 201〕

```
python app.py --transport webrtc --model wav2lip --avatar_id wav2lip256_avatar1
```

### 模板 126：7.7.5 FasterLivePortrait + MuseTalk 组合　〔印刷页 203〕

```
源图 ──► FasterLivePortrait ──► 基础动态帧（表情/眨眼/头部微动）
                                      │
音频 ──► MuseTalk 唇形区域生成 ────────┤
                                      ▼
                              融合（嘴部区域替换）──► 输出帧
```

### 模板 127：7.8.3 选型决策树　〔印刷页 207〕

```
你的账号在哪个平台？
├─ 淘宝直播 → 阿里云（唯一顺滑对接）
├─ 抖音/快手/B站/视频号
│   ├─ 日播 ≥ 3 小时
│   │   ├─ 有技术能力（能部署 Docker、看日志）→ LiveTalking 自建
│   │   └─ 无技术能力 → 火山引擎路数包（年付最省）
│   └─ 日播 < 1 小时或每周 ≤ 3 场
│       ├─ 只是试水 → 腾讯云按分钟（用完就停，不压资金）
│       └─ 确定长期做 → 百度曦灵月付（先跑 3 个月再年付）
└─ 需要深度定制（特殊形象/私有化部署）→ 硅基智能项目制，谈价
```

### 模板 128：7.10.2 日报模板　〔印刷页 211〕

```
# 直播日报 2026-12-10
## 基础数据
- 场次：19:30–23:30（4h）
- 观看人次：12,480 ｜ 峰值在线：386
- 平均停留：78s（昨日 82s，-4s）
- 互动率：11.2% ｜ 转粉率：2.1%
- GMV：¥8,650 ｜ GPM：¥693
## 技术
- 断流：0 次
- 平均响应延迟：p50 1.6s / p95 2.8s
- 接管次数：2（20:41 价格问题，22:15 售后）
- 故障：21:03 TTS 卡顿 8 秒，原因待查
## 内容
- 主推 3 款，销量：A 42 件 / B 18 件 / C 7 件
- 话术库命中率：73%（新增 6 条待补）
- 高光片段：20:52 讲羊毛成分那段，弹幕密度最高
## 明日动作
1. 补"起球""缩水"两条话术
2. 查 TTS 卡顿（疑似网络）
3. B 款讲解提前到 19:50
```

### 模板 129：7.10.3 周报模板　〔印刷页 212〕

```
# 第 50 周复盘（12-08 ~ 12-14）
## 一周趋势
| 日期 | 观看 | 停留 | 互动率 | 转粉 | GMV | 故障 |
|---|---|---|---|---|---|---|
| 12-08 | 11,200 | 81s | 10.8% | 2.0% | 7,900 | 0 |
| 12-09 | 12,480 | 78s | 11.2% | 2.1% | 8,650 | 1 |
| ... |
## 归因
- 停留时长周三起下滑 6s，对应"新话术上线"，怀疑开场钩子变弱 → 回滚测试
- 转粉率与"整点抽奖"强相关（有抽奖的日子 +0.8pt）
## 下周动作
1. 开场 3 分钟改回 v2 版本，A/B 三天
2. 抽奖从每天 1 次加到 2 次
3. 技术：TTS 加本地缓存，目标 p95 < 2.2s
```

## 小说改编与短剧（第 8、9 章）

### 模板 130：8.5.2 完整示例：第 1 集　〔印刷页 240〕

```
第 1 集
1-1 外 云图科技大厦 广场 日
【人物】陈默、保安、周牧、助理甲、助理乙、员工若干
△ 雨刚停。台阶上还积着水。
△ 陈默把电动车停进划线区，摘下头盔，头发被压出一道印。
△ 他抬头看楼顶的四个字：云图科技。
△ 大厦正门拉着红色横幅：热烈祝贺周牧出任首席技术官。
△ 陈默把外卖袋换到左手，右手在裤子上擦了一下。
△ 保安伸手拦住他。
保安：外卖放门口架子上。
陈默：备注写了送上 28 楼。
△ 保安看了眼他胸前的骑手牌，没让开。
△ 旋转门转开。周牧走出来，身后跟着两个助理。
△ 周牧的视线在陈默脸上停了两秒。
周牧：……陈工？
周牧：（笑）真是你。三年了，你还在跑这个？
△ 陈默把外卖袋递过去。
陈默：周总，您的外卖。
△ 周牧没接。他从西装内袋里抽出两张一百元，捏在手里，然后松开。
△ 两张纸币飘到台阶上，落在积水里。
△ 周围有人停下脚步。有人举起手机。
△ 陈默低头看了一眼钱，没弯腰。
陈默：周总，三年前那封举报邮件，是你发的吧。
△ 周牧脸上的笑淡了一点。
周牧：陈默，说话要讲证据。
△ 陈默把外卖袋放在台阶上。
陈默：那封邮件里有一处错别字。"篡改"写成了"纂改"。
陈默：你写东西，从来不改第二遍。
△ 周牧的手指动了一下。
△ 陈默转身，走进雨里。
△ 周牧站在原地，看着他的背影。
1-2 外 街边 日
【人物】陈默
△ 陈默把车停在路边，坐在路牙上。
△ 他掏出手机，屏幕上是一张缴费单照片：住院押金 80000.00 元。
△ 他往下滑了一点，余额：12460.37。
△ 电话响了。
医生（画外）：陈先生，你母亲的手术排在下周三。押金明天中午前要到账，不然床位保不住。
陈默：……我知道了。
△ 挂了电话。他从口袋里摸出烟盒，抖出一根，点了三次才点着。
△ 手机震了一下。陌生号码的短信。
△ 屏幕上只有一行字：陈工，三年前的日志，我留了备份。
△ 陈默盯着那行字看了很久。
△ 烟灰掉在他手背上，他没动。
△ 他抬起头。雨停了。
【本集完】
```

### 模板 131：8.6.2 模板①：小说 → 故事核 + 人物小传 + 情绪曲线　〔印刷页 244〕

```
【角色】
你是短剧立项策划，做过 30 部以上付费短剧，擅长把长篇小说压成可拍摄的故事核。
【任务】
读下面的小说内容，输出三样东西：故事核一句话、人物小传（3–5 人）、全书情绪曲线（10 个节点）。
【输入】
- 小说原文：[粘贴全文或前 30 章，单次不超过 3 万字]
- 已知条件：题材=[都市逆袭]；目标平台=[红果]；目标集数=[60]；单集时长=[90 秒]
【约束】
1. 故事核必须包含五个要素：谁、因为什么、要做什么、被谁挡住、失败会失去什么。不超过 60 字。
2. 人物小传只写可拍摄的信息：身份、一个可复用的外貌细节、欲望、恐惧、行为底线、说话方式。禁止"内心矛盾""性格复杂"这类无法表演的描述。
3. 主要人物最多 5 个。多于 5 个，先合并再输出，并在末尾说明合并了谁。
4. 情绪曲线 10 个节点，每节点必须有：章节区间、具体事件（不是状态）、情绪值（-5 到 +5 的整数）、观众此刻最想问的问题。
5. 不新增原著没有的主要人物，不改结局。
6. 如果原著前 3 章没有冲突，直接指出，并说明"把第几章的事件提到开头"。
【输出格式】
一、故事核：（一句话）
二、人物小传：（每人 6 行，字段固定）
三、情绪曲线：（10 行表格）
四、改编风险：（最多 3 条，每条一句话）
```

### 模板 132：8.6.2 模板①：小说 → 故事核 + 人物小传 + 情绪曲线　〔印刷页 244〕

```
陈默，32 岁，曾是云图科技算法组组长，三年前公司数据泄露案发，
他被师弟周牧指认为责任人，判缓刑并终身行业禁入。如今跑外卖。
他母亲患尿毒症，需要手术，押金 8 万。周牧今天升任 CTO，公司办庆功宴。
陈默送外卖到公司，被周牧当众用两百元羞辱。当晚他收到陌生短信：
"陈工，三年前的日志，我留了备份。"
```

### 模板 133：8.6.2 模板①：小说 → 故事核 + 人物小传 + 情绪曲线　〔印刷页 244〕

```
一、故事核
外卖员陈默被师弟顶罪三年，为凑母亲手术费必须在一周内翻案，
对手是刚升 CTO 的周牧，失败则母亲失去手术机会、他再度入狱。
二、人物小传
陈默｜32 岁，外卖员，前算法组长
外貌：右手虎口有一道旧疤（送餐被车夹的），摘头盔时头发压出一道印
欲望：拿到三年前的服务器日志
恐惧：母亲等不到手术
行为底线：不撒谎，但也绝不解释自己
说话方式：短句，平均 8 字以内，把称呼放句尾
三、情绪曲线（前 3 行）
第 1–3 章 ｜ 送餐撞见庆功宴，被两百元羞辱 ｜ -3 ｜ 他怎么混成这样
第 3–5 章 ｜ 匿名短信出现 ｜ +1 ｜ 谁在帮他
第 5–8 章 ｜ 前同事当众揭他"坐过牢" ｜ -4 ｜ 他还要被踩多久
四、改编风险
1. 原著前 6 章为回忆铺垫，建议把第 7 章庆功宴事件提到第 1 集开场。
2. 女主线在第 20 章才出现，60 集结构下需提前到第 8–14 集。
3. 反派动机单薄，需补一场"他也被上头压着"的戏，避免纯恶。
```

### 模板 134：8.6.3 模板②：→ 60 集分集大纲　〔印刷页 245〕

```
【角色】
你是短剧总编剧，负责把故事核拆成可直接排产的分集大纲。
【任务】
基于故事核、人物小传和情绪曲线，输出 60 集分集大纲。
【输入】
- 故事核：[粘贴模板①输出]
- 人物小传：[粘贴]
- 情绪曲线：[粘贴]
- 卡点要求：第 9、15、26、32、38、47、55 集末设卡点
【约束】
1. 一集一句话，句式固定："谁 + 做了什么 + 结果如何"。禁止"开始调查""逐渐意识到""心里难受"这类状态句。
2. 第 1 集必须以冲突开场，不允许出现背景介绍场次。
3. 每 3 集至少一个新信息点，每 10 集至少一个强情绪点，用 ★ 标在备注列。
4. 卡点必须是信息缺口（观众知道"有事没说清"），不是情绪中断。每处卡点旁注明缺口是什么。
5. 前 3 集单独标注任务：第 1 集=留人，第 2 集=给方向，第 3 集=给甜头。
6. 不允许出现"回忆集""过渡集""番外"。
7. 反派每 10 集必须有一次主动出击，不能只被动挨打。
8. 每个角色首次出场必须标注在第几集，且该集必须给出他的功能。
【输出格式】
表格：集数 ｜ 一句话剧情 ｜ 钩子类型 ｜ 情绪值 ｜ 备注（★强情绪 / ◆卡点 + 缺口说明）
最后附：角色出场表、6 个卡点的缺口清单
```

### 模板 135：8.6.3 模板②：→ 60 集分集大纲　〔印刷页 245〕

```
01 ｜ 陈默送外卖到云图，撞见周牧升职庆功宴，被两百元羞辱后当场点出举报邮件的错别字 ｜ 羞辱 ｜ -3 ｜ 第 1 集=留人
02 ｜ 母亲手术押金通知下达，陈默接到匿名短信"日志我留了备份" ｜ 悬念 ｜ +1 ｜ 第 2 集=给方向
03 ｜ 陈默找到发信人——三年前被他带过的实习生林晓，她手里只有半份日志 ｜ 揭示 ｜ 0 ｜ 第 3 集=给甜头
04 ｜ 陈默用外卖员身份混进 28 楼机房，发现服务器已被物理销毁 ｜ 危机 ｜ -4 ｜
05 ｜ 周牧发现有人查旧案，把陈默的缓刑记录发到他母亲病房 ｜ 反制 ｜ -5 ｜ 反派第一次主动出击
06 ｜ 陈默找到当年做鉴定的外包公司，对方开价 20 万 ｜ 转折 ｜ -2 ｜ ★
07 ｜ 林晓偷出半份日志，被周牧的助理撞见 ｜ 危机 ｜ -3 ｜
08 ｜ 日志被抢，林晓被开除，陈默第一次动手打人 ｜ 冲突 ｜ -4 ｜
09 ｜ 陈默被带回派出所，周牧在走廊里对他说"你永远出不来" ｜ 逼迫 ｜ -5 ｜ ◆缺口：谁报的警
10 ｜ 报警人竟是林晓，她为了保住自己的户口 ｜ 反转 ｜ -3 ｜ ★
11 ｜ 陈默在看守所里想通：周牧不是主谋，上面还有人 ｜ 揭示 ｜ +2 ｜
12 ｜ 陈默被放出，发现母亲已被"好心人"转院 ｜ 悬念 ｜ -2 ｜ ◆缺口：转院是谁安排的
```

### 模板 136：8.6.4 模板③：→ 单集细纲　〔印刷页 246〕

```
【角色】
你是短剧编剧，负责把一集大纲扩成可直接落笔的细纲。
【任务】
把第 [1] 集扩写成细纲，含场次划分、四拍位置、钩子台词。
【输入】
- 故事核/人物小传：[粘贴]
- 本集大纲：第 1 集 ｜ 陈默送外卖到云图，撞见周牧升职庆功宴…… ｜ 羞辱 ｜ -3
- 前后集大纲：前无 / 后一集（第 2 集押金通知）
- 单集时长：[90 秒]
【约束】
1. 只能有 1–3 场戏。超过 3 场必须合并，并说明合并了什么。
2. 每场标注：场号、内/外、地点、日/夜、出场人物、这场戏的功能（推进/揭示/关系变化，三选一，不许写"过渡"）。
3. 按四拍标注，写明每拍落在第几行：钩子 / 立冲突 / 升级反转 / 收束新钩子。
4. 台词总字数不超过 400 字（90 秒口播容量）。
5. 结尾钩子台词单独列出，并说明它制造了什么信息缺口。
6. 不写任何心理描写，所有情绪必须落到动作上。
【输出格式】
场次表 + 四拍标注 + 钩子台词 + 本集信息清单（观众新增知道了什么 / 还欠着什么）
```

### 模板 137：8.6.4 模板③：→ 单集细纲　〔印刷页 246〕

```
1-1 外 云图科技大厦 广场 日
出场：陈默、保安、周牧、助理×2、员工若干
功能：揭示（陈默与周牧的旧关系 + 主角处境）
拍点分布：
钩子     行 1–6   目的地是云图，横幅写着周牧升职
立冲突   行 7–14  保安拦人，周牧出场，两百元羞辱
升级反转 行 15–24 陈默点出举报邮件的错别字，周牧变脸
收束钩子 行 25–29 陈默转身离开，雨落
信息缺口：错别字这句话到底意味着什么？陈默凭什么知道？
```

### 模板 138：8.6.5 模板④：→ 分镜脚本表　〔印刷页 247〕

```
【角色】
你是短剧分镜师，把剧本转换成可执行的镜头表。
【任务】
把第 [1] 集剧本转成分镜脚本表。
【输入】
- 剧本：[粘贴 8.5.2 那样的完整剧本]
- 目标总时长：[90 秒]
【约束】
1. 镜头数 12–18，总时长 85–95 秒。
2. 每镜必须给：镜号、景别、画面（只写看得见的东西）、台词或音效、时长（整数秒）。
3. 单镜时长 2–10 秒，不许出现 1 秒镜头或 15 秒定格。
4. 全集景别必须有变化，不允许连续 3 镜同一景别。
5. 一句台词必须完整落在某一镜里，不跨镜拆句；刻意的打断要标"（打断）"。
6. 每镜画面描述不超过 25 字。超出说明这一镜塞了太多信息，要拆。
7. 输出后自检：所有时长相加是否等于目标时长，把合计写出来。
【输出格式】
Markdown 表格 + 合计时长 + 景别分布统计
```

### 模板 139：8.6.6 模板⑤：剧本医生　〔印刷页 248〕

```
【角色】
你是短剧剧本医生，只做诊断，不做创作。你不负责让作者高兴。
【任务】
对给定剧本打分，并给出可执行的修改建议。
【输入】
- 剧本全文：[粘贴]
- 目标平台：[红果]；目标集数：[60]；本集在剧中的位置：[第 1 集]
【约束】
1. 六个维度各 0–20 分，合计 120 分：钩子、节奏、反转、逻辑、人设、合规。每项必须引用剧本里的具体行说明扣分理由。
2. 每条修改建议必须可执行，格式："把第 X 场第 Y 行的【原文】改成【改法】，因为【原因】"。禁止"加强冲突""提升节奏"这类空话。
3. 必须指出至少 3 处信息重复（同一个信息讲了两遍以上）。
4. 必须指出至少 1 处人物行为不成立（这个人在这个处境下不会这么做）。
5. 不给鼓励性评价，不打感情分。
【输出格式】
评分表（维度 / 得分 / 扣分理由）
必改清单（3–5 条，每条含原文、改法、原因）
建议改清单（若干）
一句话结论：这一集能不能过
```

### 模板 140：8.6.6 模板⑤：剧本医生　〔印刷页 248〕

```
钩子    14/20  开场镜 01 是导航特写，观众 3 秒内不知道"这个人怎么了"，
               建议把镜 03 的横幅提到镜 01。
节奏    17/20  四拍齐，但镜 13 的 9 秒台词偏长，可拆成两句。
反转    16/20  错别字反转有效，但铺垫不足——观众不知道"纂改"是谁写的。
逻辑     9/20  必改：陈默既然三年前就知道邮件是伪造的，为什么现在才说？
               要么给他一个"今天才看到原件"的理由，要么改成他一直知道但没证据。
人设    18/20  陈默的短句用法一致，周牧的"三年了，你还在跑这个"很准。
合规    19/20  无风险。
必改：第 1-1 场第 19 行【陈默：那封邮件里有一处错别字。】前面加一行动作——
陈默从口袋里掏出一张折了四折的打印纸，摊开。让观众先看见"证据"，
再听他说"错别字"，否则这句话像凭空威胁。
```

### 模板 141：8.9.1 小说片段（原文）　〔印刷页 253〕

```
陈默站在云图科技的大楼下，心里五味杂陈。三年前，他就是从这里被带走的。
那时候他还是算法组的组长，前途一片光明。而现在，他只是一个送外卖的。
他想起周牧那张脸，胸口像堵了一块石头。三年前的数据泄露案，明明是周牧
做的，最后被推出去的却是他。他告诉自己要忍，可每次路过这栋楼，他都忍
不住想冲上去。他摸了摸口袋里那张折了四折的打印纸，那是他三年来唯一的
证据。他告诉自己，总有一天，他要让所有人都知道真相。
```

### 模板 142：9.2.1 角色卡：可复现的最小字段集　〔印刷页 265〕

```
{
  "id": "CHR-001",
  "name": "苏晚",
  "face": {
    "shape": "鹅蛋脸，颧骨略高",
    "eyes": "杏眼，双眼皮，眼尾微下垂",
    "nose": "鼻梁直，鼻头小",
    "lips": "薄唇，唇峰明显",
    "brows": "细直眉，眉尾略淡",
    "skin": "冷白皮，哑光",
    "distinctive": ["左眼角下方一颗小痣", "右耳戴银色小耳钉"]
  },
  "hair": { "style": "及肩微卷，中分", "color": "黑茶色", "length": "肩下 5cm" },
  "wardrobe": {
    "default_look": "WARD-01 米白色针织开衫 + 深灰直筒裤",
    "colors": ["米白", "深灰", "银"],
    "accessories": ["银色小耳钉", "细链手表"]
  },
  "voice": { "timbre": "偏低，微沙", "speed": "中偏慢", "emotion_range": "克制到崩溃" }
}
```

### 模板 143：9.2.2 三视图的生成流程　〔印刷页 265〕

```
character turnaround sheet, single view only, front view, neutral A-pose,
plain neutral gray background, soft even studio lighting, full body,
consistent costume and hairstyle, photorealistic, 85mm lens, no text, no watermark
--ar 3:4
```

### 模板 144：9.4.1 八段式结构　〔印刷页 273〕

```
主体：30 岁女性，黑茶色及肩微卷发，米白针织开衫，左眼角下一颗小痣。
动作：她右手扶着门把，停顿两秒，缓缓把门推开一条缝，肩线随之前倾。
场景：老旧居民楼走廊，墙面泛黄，声控灯忽明忽暗，地面有水渍反光。
镜头：固定机位，轻微手持晃动，景别从中景推到中近景。
光线：顶灯冷白，门缝里透出暖黄，人物右脸处于半阴影。
风格：写实电影感，35mm 镜头，浅景深，颗粒细腻。
时长与节奏：5 秒，动作缓慢，情绪压抑。
负面：不要变形的手指，不要多余人物，不要字幕，不要镜头快速切换。
```

### 模板 145：9.4.1 八段式结构　〔印刷页 273〕

```
A 30-year-old woman with shoulder-length black-tea wavy hair, wearing a cream knit cardigan,
a small mole under her left eye. She pauses with her hand on the door handle, then slowly
pushes the door open a crack, leaning forward. Old apartment corridor, yellowed walls,
flickering ceiling light, wet floor reflections. Locked-off camera with subtle handheld
shake, slow push from medium shot to medium close-up. Cold white overhead light, warm
amber light leaking through the door gap, half-shadow on her right face. Cinematic realism,
35mm lens, shallow depth of field, fine grain, 5 seconds, slow and heavy mood.
Negative: deformed hands, extra people, subtitles, fast cuts.
```

### 模板 146：9.4.5 负面提示词　〔印刷页 278〕

```
变形的手指，多余的手指，六根手指，融合的肢体，多余的人，脸部扭曲，
五官漂移，塑料皮肤，过度磨皮，字幕，水印，logo，文字，边框，
镜头快速切换，画面闪烁，重复帧，低分辨率，噪点
deformed hands, extra fingers, fused limbs, extra people, distorted face,
drifting features, plastic skin, over-smoothed, subtitles, watermark, text,
fast cuts, flicker, duplicate frames, low resolution
```

### 模板 147：9.6.6 一条可复用的混合流水线　〔印刷页 286〕

```
剧本/分镜（LLM + 人工）
   ↓
关键帧（即梦图片 / Seedream，2 张参考图）
   ↓
视频主体（可灵 4.0，1080P，5 秒）
   ↓
一致性补镜（Vidu Q3 参考生，3 张参考图）
   ↓
带声镜头（可灵 2.6 / 万相 2.5，环境声与对白）
   ↓
空镜与草稿（本地 Wan 2.2，576×1024 起）
   ↓
配音（CosyVoice，分角色批量）
   ↓
剪辑（字幕、LUT、混音）
```

### 模板 148：9.7.2 对白合成流程　〔印刷页 287〕

```
[角色: 苏晚][情绪: 压抑的愤怒][语速: 慢][重音: 你早就知道]
你早就知道，对不对？
```

### 模板 149：9.9.3 扣子、Dify 与 n8n　〔印刷页 294〕

```
飞书多维表格（分镜表）
  → n8n 定时读取 status=待生成 的行
  → 调用图像 API 出关键帧 → 上传对象存储 → 写回 URL
  → 调用视频 API 提交任务 → 轮询 → 下载 mp4 → 写回状态
  → 失败 3 次标记 status=人工介入
```

### 模板 150：9.9.5 素材库与版本管理　〔印刷页 294〕

```
项目名/
  01_原始素材/
  02_人物资产/
  03_声音资产/
  04_场景资产/
  05_镜头/
  06_成片/
  07_工程/
```

### 模板 151：9.9.6 一个最小可用的批量脚本　〔印刷页 295〕

```
import time, requests, csv
def submit(shot):
    r = requests.post(API_URL, json={
        "model": shot["model"],
        "image": shot["first_frame_url"],
        "prompt": shot["prompt"],
        "duration": int(shot["duration"]),
        "resolution": "1080p",
        "seed": int(shot["seed"]) if shot["seed"] else None,
    }, headers={"Authorization": f"Bearer {KEY}"}, timeout=30)
    r.raise_for_status()
    return r.json()["task_id"]
def poll(task_id, timeout=600):
    t0 = time.time()
    while time.time() - t0 < timeout:
        r = requests.get(f"{API_URL}/{task_id}", headers=HEADERS, timeout=30)
        s = r.json()
        if s["status"] == "succeeded":
            return s["video_url"]
        if s["status"] == "failed":
            return None
        time.sleep(10)
    return None
for shot in rows:
    for attempt in range(3):
        tid = submit(shot)
        url = poll(tid)
        if url:
            save(shot["shot_id"], url, attempt + 1)
            break
        time.sleep(30 * (attempt + 1))   # 退避
```

### 模板 152：9.10.1 单集成本的公式　〔印刷页 296〕

```
现金成本 = Σ(镜头时长 × 单价 × 实际生成次数)     ← 视频生成
        + 关键帧张数 × 图片单价 × 重试系数        ← 关键帧
        + 台词字数 / 10000 × 每万字符价          ← 配音
        + 音乐与音效授权                          ← BGM/SFX
        + 工具订阅（剪辑、调色、字幕、存储）      ← 软件
        + 存储与流量                              ← 交付
```

### 模板 153：9.13.4 关键帧提示词实录　〔印刷页 306〕

```
主体：一张被雨水打湿的外卖小票，纸面起皱，油墨微微晕开。
动作：小票被手指捏住一角，轻微抖动。
场景：昏暗出租屋，桌面木纹，背景虚化。
镜头：微距，俯拍 45 度，固定。
光线：顶部白炽灯，暖黄，纸面高光不过曝。
风格：写实，浅景深。
负面：不要可读的错误文字，不要多余手指。
```

### 模板 154：9.13.4 关键帧提示词实录　〔印刷页 306〕

```
主体：老式居民楼外墙，六层，墙面斑驳，三楼一扇窗亮着暖黄灯。
动作：雨丝斜落，窗内人影走过一次，随即停在窗前不动。
场景：雨夜，楼下停着两辆电动车，路灯把雨照成光柱。
镜头：仰角 15 度，固定，广角。
光线：路灯冷白，窗户暖黄，湿墙面有反光。
风格：写实，低饱和，颗粒感。
时长与节奏：3 秒，缓慢。
负面：不要霓虹招牌，不要多余窗户亮灯，不要镜头移动。
```

## 认知、选型与落地（前言、第 1、10–13 章）

### 模板 155：1.1 三个词，一条产业链　〔印刷页 12〕

```
【资产层】人物形象 / 声音 / 场景 / 道具      ← 第2、3、4、5章
      ↓
【表演层】口型驱动 / 表情 / 动作 / 实时交互   ← 第6、7章
      ↓
【叙事层】剧本 / 分镜 / 镜头 / 剪辑           ← 第8、9章
      ↓
【分发层】抖音 / 快手 / B站 / 视频号           ← 第7、11章
```

### 模板 156：1.3 一条数字人视频是怎么做出来的　〔印刷页 16〕

```
① 选题与脚本       → 写什么、给谁看、多长
② 分句与标注       → 按语义切句，标停顿/重音/情绪
③ 配音（TTS/克隆）  → 生成 wav，统一响度
④ 形象选择         → 真人克隆 / 单图 / 生成式 / 3D
⑤ 驱动             → 音频 → 口型 + 表情 + 头姿
⑥ 合成与抠像       → 换背景、加阴影、调色
⑦ 剪辑与包装       → 字幕、B-roll、音效、封面
⑧ 导出与分发       → 分辨率/码率/平台规格
```

### 模板 157：1.7 选型决策树　〔印刷页 19〕

```
你的目标是？
├─ 做直播
│   ├─ 平台要求真人驱动？ —— 是（抖音/快手/B站均要求）
│   │   ├─ 我能出镜/值守 → 半无人：真人值守 + 数字人出镜（推荐）
│   │   └─ 我不能出镜   → 真人驱动虚拟形象（面捕皮套）
│   └─ 只在私域/自建站播 → 可考虑无人，但仍需标注 AI
├─ 做短视频口播
│   ├─ 要像本人 → 2D 真人克隆（第 6.3 节）
│   └─ 不必像本人 → 单图驱动 / 生成式（成本更低）
└─ 做短剧
    ├─ 真人实拍 + AI 辅助 → 成本最低、最稳
    ├─ 全 AI 生成 → 第 9 章全流程，需接受 30–60% 抽卡损耗
    └─ 数字人主演 → 用 2D 克隆保证一致性，场景用生成式
```

### 模板 158：10.1 一条 AI 内容流水线，需要哪几类模型　〔印刷页 312〕

```
① 文本模型（LLM）     写剧本、人设、分镜、互动回复
② 图像模型（T2I）     角色三视图、场景概念图、分镜图、封面
③ 视频模型（T2V/I2V） 把分镜图变成 5–10 秒镜头
④ 数字人模型        让角色按音频说话（口型/表情/头姿）
⑤ 声音模型（TTS/VC） 配音、克隆音色、情绪表达
⑥ 识别模型（ASR）    直播听弹幕、视频转字幕、素材打标
```

### 模板 159：11.3.3 实操：一条视频的标识怎么做　〔印刷页 327〕

```
画面：右下角常驻"AI生成"角标（≥ 画面高度 5%，对比色）
简介：开头或结尾注明"本视频由 AI 生成/数字人播报"
音频：开头 1 秒语音提示"以下内容由人工智能生成"（可选但推荐）
文件：保留生成工具的元数据，不要用"清除元数据"工具
直播：直播间标题/贴片/口播三处提示
```

### 模板 160：11.7.1 《肖像及声音授权书》核心条款　〔印刷页 329〕

```
1. 授权人信息（身份证号/联系方式）
2. 授权内容：肖像（照片/视频/3D扫描）、声音（录音/克隆/合成）
3. 使用方式：训练数字人模型、生成内容、直播
4. 使用范围：平台（抖音/快手/B站/视频号/…）、地域、线上/线下
5. 使用期限：起止日期；到期后素材如何处理
6. 是否可转授权、是否可二次创作
7. 是否可商用、是否可带货
8. 报酬与结算方式
9. 撤回机制：授权人如何撤回，撤回后已发布内容如何处理
10. 违约责任
```
