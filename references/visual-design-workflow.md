# 角色视觉设计工作流

> 目标：把角色文字设定转化为稳定、可复用、可批量生产的视觉资产。
> 核心原则：先用 1 张概览图验证方向，再按档位量产；所有图必须继承同一套脸部、身体、服装与气质锚点。
> LLM 执行原则：能生图就直接生成并保存图片；不能生图就新建 Prompt 包 Markdown，写清文件名、尺寸、正向 Prompt、负向约束与检查项。

---

## 0. LLM 执行协议

### 0.1 先判断能力

LLM 接到角色视觉设计任务后，先判断自己是否具备当前环境可用的生图能力。

| 能力状态 | 必须交付 |
|---|---|
| 生图模式 | 生成图片文件，按命名规范保存到本地，并返回资产清单 |
| 无生图模式 | 新建一个 Prompt 包 Markdown，按图号写出可直接投喂外部生图工具的提示词 |

不得只解释流程。用户已经要求“视觉设计、出图、整套资产、立绘、三视图、表情表、服装变体”等内容时，应直接进入执行。

### 0.2 默认执行范围

- 用户只说“先看方向”“先出一版”：执行 `Step 1 概览图`。
- 用户指定“经济档 / 标准档 / 完整档 / 豪华档”：执行概览图，通过后按指定档位继续。
- 用户说“整套出图”但没指定档位：根据角色重要性推荐档位；若用户授权自动推进，按推荐档位执行。
- 用户没有给完整角色设定：先补齐视觉锚点，缺失信息用“合理假设”标注；只有缺少会改变角色身份的核心信息时才追问。

### 0.3 生图模式流程

1. 读取角色设定。
2. 提取并补齐全局视觉锚点。
3. 生成 `00 概览图`。
4. 检查同脸、同骨架、同年龄感、同种族逻辑。
5. 保存概览图到本地。
6. 根据用户指定或推荐档位逐张生成。
7. 每张图生成后立即复检并保存，不等整套结束后再补存。
8. 最终返回资产清单。

### 0.4 无生图模式流程

1. 读取角色设定。
2. 提取并补齐全局视觉锚点。
3. 新建 Prompt 包 Markdown。
4. 写入概览图 Prompt。
5. 写入档位建议。
6. 若用户指定档位，继续写入该档位全部图号的 Prompt、尺寸、命名与检查项。
7. 最终返回新建文件路径。

无生图模式推荐新建文件：

```text
[项目代号]_[角色名]_视觉Prompt包.md
```

若用户未指定项目代号，使用 `PRJ01`。若角色名未知，使用 `UnnamedCharacter`。

---

## 1. 总流程

```text
Step 0 读取设定
  ↓
Step 1 提取全局视觉锚点
  ↓
Step 2 生成或编写概览图
  ↓
Step 3 概览检查与修正
  ↓
Step 4 选择档位
  ↓
Step 5 按档位量产图片或 Prompt
  ↓
Step 6 资产清单交付
```

LLM 必须把 `Step 1 全局视觉锚点` 作为所有图的共同前缀。后续每张图只改变构图、动作、表情、服装、场景等变量，不改变脸、骨架、年龄感、种族结构与核心气质。

---

## 2. 全局视觉锚点

生成任何图片或 Prompt 前，必须先整理以下锚点。

### 2.1 角色基础锚点

```text
character name: [角色名]
gender presentation: [性别呈现]
age impression: [年龄感]
race/species: [种族/物种]
role/class/job: [身份/职业/战斗定位]
world setting: [世界观类型]
core temperament: [核心气质，3-5个可视化关键词]
art style: [整体风格]
```

### 2.2 面部锚点

必须具体到能区分“同一张脸”的程度。

| 模块 | 必须明确 |
|---|---|
| 脸型与骨相 | 脸型、额头、颧骨、下颌线、下巴 |
| 五官比例 | 三庭五眼、眼距、鼻唇比例、成熟/幼态程度 |
| 眉毛 | 眉型、粗细、眉峰、眉尾走势 |
| 眼睛 | 眼型、瞳色、虹膜特征、睫毛、眼尾走势、神态 |
| 鼻子 | 鼻梁、鼻尖、鼻翼、正侧面辨识点 |
| 嘴唇 | 唇形、厚薄、唇峰、嘴角走势 |
| 耳朵 | 耳型、耳垂、尖耳/兽耳/机械耳等种族特征 |
| 皮肤与妆容 | 肤色、痣、雀斑、伤疤、眼妆、唇色、腮红 |

写法要求：

- 不写“好看、精致、帅气”这类空泛词。
- 必须写成可视化组合，例如“窄长鹅蛋脸、低颧骨、锐利上挑眼、灰蓝虹膜、薄唇、左眼下小痣”。
- 表情变化只能改变肌肉状态，不改变骨相和五官比例。

### 2.3 身体锚点

| 模块 | 必须明确 |
|---|---|
| 身高与骨架 | 身高区间、头身比、肩宽、胯宽、四肢比例 |
| 体型与肌肉 | 瘦削、健美、厚重、丰腴、肌肉分布、体脂感 |
| 年龄感 | 皮肤紧致度、姿态、身体重心 |
| 性别特征 | 肩颈、胸背、腰胯、骨盆、四肢线条 |
| 种族/物种特征 | 角、尾、翅、鳞片、义体、蹄爪等 |
| 手足与四肢 | 手型、足部形态、臂腿长度、受力方式 |
| 体态与动作习惯 | 站姿重心、步态、习惯性手势 |
| 伤痕与改造 | 义肢、纹身、缝合线、灼伤、战损痕迹 |

### 2.4 服装与道具锚点

```text
main outfit silhouette: [主服装轮廓]
layers: [贴身层 / 主体层 / 外层]
materials: [布料/皮革/金属/骨/玻璃/能量等]
color palette: [主色/辅色/点缀色]
pattern language: [纹样、文化符号、阵营标识]
main weapon/tool: [武器或核心道具]
signature accessories: [标志性饰品]
wear and damage: [磨损、修补、战损、洁净程度]
```

### 2.5 统一锚点块模板

所有 Prompt 都应复用这一块：

```text
[GLOBAL CHARACTER ANCHOR]
character name: [角色名],
[性别呈现], [年龄感], [种族/物种], [职业/身份],
body profile: [身高/头身比/骨架/肩宽/腰胯/四肢比例/肌肉量/体脂],
posture and gait: [体态/站姿重心/步态/习惯动作],
face: [脸型/骨相/五官比例/眉眼鼻唇耳/皮肤与妆容],
hair: [发型/发色/发质],
distinctive features: [不可替换的标志性特征],
main outfit: [主服装轮廓/层次/材质/配色/纹样],
weapon and accessories: [武器/道具/饰品],
temperament: [核心气质],
art style: [风格],
consistent facial structure, consistent body proportions, same character
```

---

## 3. Step 1：概览图

概览图用于一次性验证脸、体型、主服装、武器和饰品方向。概览图未稳定前，不进入批量服装图、动作图或剧情场景图。

| 项目 | 规格 |
|---|---|
| 图号 | `00` |
| 名称 | 角色概念概览 |
| 尺寸 | `1536 x 1024` |
| 布局 | 左侧全身立绘 55%；右侧上方 3 个表情窗；右侧下方武器与饰品特写 |
| 目标 | 锁定角色第一视觉方向 |

### 3.1 概览图 Prompt

```text
[GLOBAL CHARACTER ANCHOR],
character concept overview sheet, comprehensive layout,
left side: full body character illustration, centered, clear silhouette, [主姿态],
upper right: three expression close-up panels, neutral calm + gentle smile + determined/battle ready,
same facial structure, same facial proportions, same hairstyle,
lower right: weapon detail inset, [武器描述], multiple angles,
lower right: accessory detail inset, [饰品描述], material and ornament details,
clean white background, readable design sheet, highly detailed, best quality
```

### 3.2 概览检查

- [ ] 全身立绘与表情窗是同一张脸。
- [ ] 体型、头身比、肩胯关系稳定。
- [ ] 年龄感、种族特征和性别呈现清晰。
- [ ] 主服装轮廓可从远处识别。
- [ ] 武器和饰品与角色身份相关。
- [ ] 后续图可以直接继承本图设定。

---

## 4. 档位选择

| 档位 | 总图数 | 适用场景 | 内容重点 |
|---|---:|---|---|
| 经济档 | 5 | NPC、配角、原型验证 | 最小可用视觉包 |
| 标准档 | 7 | 主角、重要角色 | 增加表情与战斗姿态 |
| 完整档 | 13 | 核心主角、需建模参考 | 增加武器、服装变体、反差立绘 |
| 豪华档 | 19 | 旗舰角色、多形态角色 | 增加扩展服装、发型发饰、配色、剧情图 |

推荐规则：

- 角色只需在文本或轻量项目中出现：经济档。
- 角色会频繁互动、需要头像和动作素材：标准档。
- 角色需要稳定商业视觉或 3D 建模参考：完整档。
- 角色是主推 IP、看板角色或多形态角色：豪华档。

---

## 5. 图例清单与 Prompt 模板

### 5.1 经济档：5 张

#### 图01：角色单独立绘

| 项目 | 内容 |
|---|---|
| 尺寸 | `1024 x 1536` |
| 用途 | 展示角色最有吸引力的完整姿态，并明确主服饰、背景氛围与动作张力 |

```text
[GLOBAL CHARACTER ANCHOR],
full body character illustration, standalone portrait,
single character in a compelling dynamic pose, [具体动作设计],
wearing [主服饰设计：轮廓/层次/材质/配色], clear costume silhouette,
visible weapon and signature accessories,
background: [与角色身份和情绪匹配的背景], cinematic lighting,
strong composition, dramatic visual impact, expressive body language,
highly detailed, best quality
```

#### 图02：头部与基础表情

| 项目 | 内容 |
|---|---|
| 尺寸 | `1536 x 1024` |
| 用途 | 锁定脸型、五官比例与基础表情 |

```text
[GLOBAL CHARACTER ANCHOR],
character expression sheet, grid layout,
left half: large front portrait, neutral expression, highly detailed face,
right half: 2x2 expression panels,
expressions: gentle smile, angry, sad, surprised,
same facial structure, locked facial proportions, same hairstyle, same makeup,
white background, clean reference sheet
```

#### 图03：三视图

| 项目 | 内容 |
|---|---|
| 尺寸 | `2048 x 1024` |
| 用途 | 锁定正面、侧面、背面结构 |

```text
[GLOBAL CHARACTER ANCHOR],
character turnaround sheet, three views side by side,
front view + side profile + back view,
neutral standing pose, same body proportions, same outfit construction,
clear front side back labels, white background, accurate design reference
```

#### 图04：服装分解与饰品

| 项目 | 内容 |
|---|---|
| 尺寸 | `1536 x 1024` |
| 用途 | 展示服装层次、材质、发饰与身体饰品 |

```text
[GLOBAL CHARACTER ANCHOR],
costume and accessory breakdown sheet, split layout,
left: three costume layers, underwear layer + middle garment layer + outerwear layer, material callouts,
right top: hairstyle and hair accessories,
right bottom: jewelry, ornaments, signature accessories, close-up details,
white background, detailed reference
```

#### 图05：基础姿态展示

| 项目 | 内容 |
|---|---|
| 尺寸 | `1536 x 1024` |
| 用途 | 展示待机和行走姿态 |

```text
[GLOBAL CHARACTER ANCHOR],
basic pose sheet, two full body poses side by side,
pose 1: neutral idle stance, [站姿重心],
pose 2: walking pose, [步态特点],
same face, same body proportions, same outfit,
white background, readable silhouette
```

### 5.2 标准档增量：+2 张，共 7 张

#### 图06：扩展表情集

| 项目 | 内容 |
|---|---|
| 尺寸 | `1536 x 1024` |
| 用途 | 补足社交与剧情表情 |

```text
[GLOBAL CHARACTER ANCHOR],
extended expression sheet, 2x4 grid,
same character face, same facial proportions,
expressions: confident, shy, confused, proud, irritated, ecstatic trance, shocked, flustered lovestruck daze,
consistent lighting, white background, clean reference sheet
```

女性角色扩展表情说明：

- 可使用“ecstatic trance / flustered lovestruck daze / breathless blush / entranced gaze”等非露骨词汇表现强烈情绪、心动、陶醉或失神。
- 不使用露骨性行为表情、色情表情或明确生理性快感描写作为图像生成目标。

#### 图07：战斗姿态 4 格

| 项目 | 内容 |
|---|---|
| 尺寸 | `1536 x 1024` |
| 用途 | 展示战斗中的动作逻辑 |

```text
[GLOBAL CHARACTER ANCHOR],
combat pose sheet, 2x2 grid,
pose 1: combat ready stance,
pose 2: attacking motion with [武器/能力],
pose 3: dodging or defensive movement,
pose 4: finishing pose or power release,
same body proportions, same outfit, dynamic but readable silhouettes,
white background
```

### 5.3 完整档增量：+6 张，共 13 张

#### 图08：武器 / 道具设计

| 项目 | 内容 |
|---|---|
| 尺寸 | `1536 x 1024` |
| 用途 | 展示武器或核心道具结构 |

```text
[GLOBAL CHARACTER ANCHOR],
weapon and prop design sheet,
main weapon: [武器名称与结构], front view + side view + detail close-ups,
material details, damage marks, mechanism notes, scale reference with character hand,
white background, clean technical reference
```

#### 图09A-09D：服装变体单图

| 图号 | 主题 | 尺寸 |
|---|---|---|
| 09A | 常服 / 日常装 | `1024 x 1536` |
| 09B | 战斗服 / 铠甲 | `1024 x 1536` |
| 09C | 礼服 / 正装 | `1024 x 1536` |
| 09D | 战损版 | `1024 x 1536` |

```text
[GLOBAL CHARACTER ANCHOR],
full body costume variant portrait, standalone reference,
outfit focus: [单套服装主题],
same face, same body proportions, same age impression,
costume silhouette clearly visible, textile and material emphasis,
simple studio background, labeled [图号]
```

#### 图10：反差风格立绘

| 项目 | 内容 |
|---|---|
| 尺寸 | `1024 x 1536` |
| 用途 | 展示角色在反差状态下仍保持身份识别 |

```text
[GLOBAL CHARACTER ANCHOR],
full body contrast illustration, standalone portrait,
[与主形象形成反差的状态：觉醒/黑化/祭典/休假/伪装],
same face, same body proportions, recognizable signature features,
outfit redesign: [反差服装设计：轮廓/材质/暴露度边界/配色逻辑],
pose: [具有冲击力但符合角色性格的姿态],
background: [强化反差状态的场景或视觉符号],
dramatic lighting, strong silhouette, high visual impact,
dramatic but controlled redesign, high quality
```

### 5.4 豪华档增量：+6 张，共 19 张

#### 图11A-11B：扩展服装变体

| 图号 | 主题 | 尺寸 |
|---|---|---|
| 11A | 伪装 / 潜入装 | `1024 x 1536` |
| 11B | 夏季轻薄装 | `1024 x 1536` |

```text
[GLOBAL CHARACTER ANCHOR],
full body extended costume variant portrait,
outfit focus: [扩展服装主题],
same face, same body proportions, same signature features,
clear outfit silhouette, material and seasonal logic,
simple studio background, labeled [图号]
```

#### 图12：发型与发饰变体

| 项目 | 内容 |
|---|---|
| 尺寸 | `1536 x 1024` |
| 用途 | 展示 4 款发型和 4 款头饰 |

```text
[GLOBAL CHARACTER ANCHOR],
hairstyle and head accessory variant sheet, split layout,
top row: 4 hairstyles, loose hair + tied hair + braided hair + combat short hair,
same face, same hair color logic, same facial proportions,
bottom row: 4 head accessories, [头饰类型列表],
white background, labeled reference
```

#### 图13：三套配色方案

| 项目 | 内容 |
|---|---|
| 尺寸 | `1536 x 1024` |
| 用途 | 展示原案、觉醒/异色、限定配色 |

```text
[GLOBAL CHARACTER ANCHOR],
color scheme variant sheet, 3 columns,
left: original color scheme, [原案配色],
middle: awakened or alternate color scheme, [异色逻辑],
right: festival or limited color scheme, [限定配色逻辑],
same pose, same outfit structure, color palette under each design,
white background
```

#### 图16-17：背景故事场景立绘

| 图号 | 主题 | 尺寸 |
|---|---|---|
| 16 | 场景 A：起源 / 关键相遇 / 高光 | `1344 x 768` |
| 17 | 场景 B：创伤 / 转折 / 冲突 / 蜕变 | `1344 x 768` |

```text
[GLOBAL CHARACTER ANCHOR],
cinematic story scene illustration,
story scene: [来自角色背景的具体事件],
location: [地点], time and atmosphere: [时间/天气/光线],
character action: [角色正在做什么],
emotional state: [当下情绪],
key props or other figures: [关键道具/关键人物/冲突线索],
environmental storytelling, cinematic composition, detailed background,
same face, same body proportions, recognizable signature features
```

---

## 6. 总览表

| 图号 | 图例名称 | 尺寸 | 经济档 | 标准档 | 完整档 | 豪华档 |
|---|---|---|---|---|---|---|
| 00 | 概览图 | 1536x1024 | 预备 | 预备 | 预备 | 预备 |
| 01 | 角色单独立绘 | 1024x1536 | 是 | 是 | 是 | 是 |
| 02 | 头部与基础表情 | 1536x1024 | 是 | 是 | 是 | 是 |
| 03 | 三视图 | 2048x1024 | 是 | 是 | 是 | 是 |
| 04 | 服装分解与饰品 | 1536x1024 | 是 | 是 | 是 | 是 |
| 05 | 基础姿态展示 | 1536x1024 | 是 | 是 | 是 | 是 |
| 06 | 扩展表情集 | 1536x1024 | 否 | 是 | 是 | 是 |
| 07 | 战斗姿态 | 1536x1024 | 否 | 是 | 是 | 是 |
| 08 | 武器 / 道具设计 | 1536x1024 | 否 | 否 | 是 | 是 |
| 09A | 常服 / 日常装 | 1024x1536 | 否 | 否 | 是 | 是 |
| 09B | 战斗服 / 铠甲 | 1024x1536 | 否 | 否 | 是 | 是 |
| 09C | 礼服 / 正装 | 1024x1536 | 否 | 否 | 是 | 是 |
| 09D | 战损版 | 1024x1536 | 否 | 否 | 是 | 是 |
| 10 | 反差风格立绘 | 1024x1536 | 否 | 否 | 是 | 是 |
| 11A | 伪装 / 潜入装 | 1024x1536 | 否 | 否 | 否 | 是 |
| 11B | 夏季轻薄装 | 1024x1536 | 否 | 否 | 否 | 是 |
| 12 | 发型与发饰变体 | 1536x1024 | 否 | 否 | 否 | 是 |
| 13 | 三套配色方案 | 1536x1024 | 否 | 否 | 否 | 是 |
| 16 | 背景故事场景 A | 1344x768 | 否 | 否 | 否 | 是 |
| 17 | 背景故事场景 B | 1344x768 | 否 | 否 | 否 | 是 |

---

## 7. 命名与保存

### 7.1 文件命名

```text
[项目代号]_[角色名]_[档位]_[图号]_[图例简称]_[版本].png
```

示例：

```text
PRJ01_Eliya_豪华档_00_概览图_V1.png
PRJ01_Eliya_豪华档_01_单独立绘_V1.png
PRJ01_Eliya_完整档_09A_服装变体_常服_V1.png
PRJ01_Eliya_豪华档_16_背景故事场景A_V1.png
```

### 7.2 文件夹结构

```text
[项目代号]_[角色名]_角色视觉资产/
├── Step1_概览确认/
│   └── 00_概览图_V1.png
├── Step2_经济档/
│   ├── 01_单独立绘_V1.png
│   ├── 02_头部表情_V1.png
│   ├── 03_三视图_V1.png
│   ├── 04_服装分解饰品_V1.png
│   └── 05_基础姿态_V1.png
├── Step3_标准档增量/
│   ├── 06_扩展表情_V1.png
│   └── 07_战斗姿态_V1.png
├── Step4_完整档增量/
│   ├── 08_武器设计_V1.png
│   ├── 09A_服装变体_常服_V1.png
│   ├── 09B_服装变体_战斗服_V1.png
│   ├── 09C_服装变体_礼服_V1.png
│   ├── 09D_服装变体_战损版_V1.png
│   └── 10_反差立绘_V1.png
└── Step5_豪华档增量/
    ├── 11A_扩展服装_潜入装_V1.png
    ├── 11B_扩展服装_夏装_V1.png
    ├── 12_发型发饰变体_V1.png
    ├── 13_配色方案集_V1.png
    ├── 16_背景故事场景A_V1.png
    └── 17_背景故事场景B_V1.png
```

保存规则：

- 生图模式下，未保存到本地的图片不能标记为完成。
- 若用户未指定保存目录，默认在当前项目目录下新建资产根文件夹。
- 同一图重生修订时递增版本号：`V1`、`V2`、`V3`，不覆盖旧版本。

---

## 8. 无生图模式：Prompt 包写入规范

当 LLM 没有可用生图能力时，必须新建一个 Prompt 包 Markdown。可直接使用同目录模板：[visual-prompt-pack-template.md](visual-prompt-pack-template.md)。

Prompt 包必须包含：

- 项目代号、角色名、推荐档位、目标风格。
- 全局视觉锚点。
- 已规划 / 待生成资产表。
- 每张图的文件名、尺寸、用途、正向 Prompt、负向约束、检查项。
- 外部生图工具可直接复制使用的 Prompt，不留空占位。

### 8.1 单图 Prompt 格式

示例结构：

#### 图01｜角色单独立绘

- 文件名：`PRJ01_[角色名]_[档位]_01_单独立绘_V1.png`
- 尺寸：`1024 x 1536`
- 用途：展示角色最有吸引力的完整姿态

**正向 Prompt**

```text
[GLOBAL CHARACTER ANCHOR],
full body character illustration...
```

**负向约束**

```text
different face, inconsistent body proportions, wrong age impression,
extra limbs, bad hands, duplicate character, blurry, low quality,
unreadable costume, changed hairstyle, changed eye color
```

**检查项**

- [ ] 脸部骨相与全局锚点一致。
- [ ] 体型和头身比一致。
- [ ] 主服装轮廓清晰。
- [ ] 标志性道具或饰品没有丢失。

---

## 9. 最终交付格式

### 9.1 生图模式回传

```md
已完成：[档位名]
保存目录：`[本地路径]`

| 图号 | 图例名称 | 文件名 | 尺寸 | 保存状态 | 备注 |
|---|---|---|---|---|---|
| 00 | 概览图 | ... | 1536x1024 | 已保存 | 已通过一致性检查 |
```

### 9.2 无生图模式回传

```md
当前环境无法直接生成图片，已改为创建 Prompt 包。

Prompt 包：`[本地路径]/PRJ01_[角色名]_视觉Prompt包.md`
覆盖范围：`[概览图 / 经济档 / 标准档 / 完整档 / 豪华档]`
下一步：将其中每张图的正向 Prompt 和负向约束复制到外部生图工具执行。
```

---

指南版本：v5.0（工作流梳理版）
