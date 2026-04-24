# 角色视觉 Prompt 包模板

> 用途：当 LLM 当前环境不能直接生成图片时，复制本模板并另存为 `[项目代号]_[角色名]_视觉Prompt包.md`，把每张图的 Prompt 写完整，供外部生图工具直接执行。

## 1. 项目信息

- 项目代号：`PRJ01`
- 角色名：`[角色名]`
- 推荐档位：`[经济档 / 标准档 / 完整档 / 豪华档]`
- 目标风格：`[如：二次元厚涂 / 半写实奇幻 / 赛博朋克概念设计]`
- 输出目录建议：`PRJ01_[角色名]_角色视觉资产/`

## 2. 全局视觉锚点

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

## 3. 资产表

| 图号 | 图例名称 | 文件名 | 尺寸 | 状态 | 备注 |
|---|---|---|---|---|---|
| 00 | 概览图 | `PRJ01_[角色名]_[档位]_00_概览图_V1.png` | `1536 x 1024` | 待生成 | 先生成 |
| 01 | 角色单独立绘 | `PRJ01_[角色名]_[档位]_01_单独立绘_V1.png` | `1024 x 1536` | 待生成 | 经济档起 |
| 02 | 头部与基础表情 | `PRJ01_[角色名]_[档位]_02_头部表情_V1.png` | `1536 x 1024` | 待生成 | 经济档起 |
| 03 | 三视图 | `PRJ01_[角色名]_[档位]_03_三视图_V1.png` | `2048 x 1024` | 待生成 | 经济档起 |
| 04 | 服装分解与饰品 | `PRJ01_[角色名]_[档位]_04_服装分解饰品_V1.png` | `1536 x 1024` | 待生成 | 经济档起 |
| 05 | 基础姿态展示 | `PRJ01_[角色名]_[档位]_05_基础姿态_V1.png` | `1536 x 1024` | 待生成 | 经济档起 |
| 06 | 扩展表情集 | `PRJ01_[角色名]_[档位]_06_扩展表情_V1.png` | `1536 x 1024` | 待生成 | 标准档起 |
| 07 | 战斗姿态 | `PRJ01_[角色名]_[档位]_07_战斗姿态_V1.png` | `1536 x 1024` | 待生成 | 标准档起 |
| 08 | 武器 / 道具设计 | `PRJ01_[角色名]_[档位]_08_武器设计_V1.png` | `1536 x 1024` | 待生成 | 完整档起 |
| 09A | 常服 / 日常装 | `PRJ01_[角色名]_[档位]_09A_服装变体_常服_V1.png` | `1024 x 1536` | 待生成 | 完整档起 |
| 09B | 战斗服 / 铠甲 | `PRJ01_[角色名]_[档位]_09B_服装变体_战斗服_V1.png` | `1024 x 1536` | 待生成 | 完整档起 |
| 09C | 礼服 / 正装 | `PRJ01_[角色名]_[档位]_09C_服装变体_礼服_V1.png` | `1024 x 1536` | 待生成 | 完整档起 |
| 09D | 战损版 | `PRJ01_[角色名]_[档位]_09D_服装变体_战损版_V1.png` | `1024 x 1536` | 待生成 | 完整档起 |
| 10 | 反差风格立绘 | `PRJ01_[角色名]_[档位]_10_反差立绘_V1.png` | `1024 x 1536` | 待生成 | 完整档起 |
| 11A | 伪装 / 潜入装 | `PRJ01_[角色名]_[档位]_11A_扩展服装_潜入装_V1.png` | `1024 x 1536` | 待生成 | 豪华档 |
| 11B | 夏季轻薄装 | `PRJ01_[角色名]_[档位]_11B_扩展服装_夏装_V1.png` | `1024 x 1536` | 待生成 | 豪华档 |
| 12 | 发型与发饰变体 | `PRJ01_[角色名]_[档位]_12_发型发饰变体_V1.png` | `1536 x 1024` | 待生成 | 豪华档 |
| 13 | 三套配色方案 | `PRJ01_[角色名]_[档位]_13_配色方案集_V1.png` | `1536 x 1024` | 待生成 | 豪华档 |
| 16 | 背景故事场景 A | `PRJ01_[角色名]_[档位]_16_背景故事场景A_V1.png` | `1344 x 768` | 待生成 | 豪华档 |
| 17 | 背景故事场景 B | `PRJ01_[角色名]_[档位]_17_背景故事场景B_V1.png` | `1344 x 768` | 待生成 | 豪华档 |

## 4. 通用负向约束

```text
different face, inconsistent facial structure, inconsistent body proportions,
wrong age impression, changed race traits, changed hairstyle, changed eye color,
missing signature accessories, unreadable costume, duplicate character,
extra limbs, bad hands, malformed anatomy, blurry, low quality, cropped full body
```

## 5. 分图 Prompt

### 图00｜概览图

- 文件名：`PRJ01_[角色名]_[档位]_00_概览图_V1.png`
- 尺寸：`1536 x 1024`
- 用途：锁定脸、体型、主服装、武器与饰品方向。

**正向 Prompt**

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

**检查项**

- [ ] 全身立绘与表情窗保持同脸。
- [ ] 体型、头身比、肩胯关系稳定。
- [ ] 主服装、武器、饰品可读。
- [ ] 后续图能继承本图设定。

### 图01｜角色单独立绘

- 文件名：`PRJ01_[角色名]_[档位]_01_单独立绘_V1.png`
- 尺寸：`1024 x 1536`
- 用途：展示角色最有吸引力的完整姿态，并明确主服饰、背景氛围与动作张力。

**正向 Prompt**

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

**检查项**

- [ ] 全身没有被裁切。
- [ ] 脸和体型与概览图一致。
- [ ] 主服装轮廓、背景氛围和动作张力清楚。

### 图02｜头部与基础表情

- 文件名：`PRJ01_[角色名]_[档位]_02_头部表情_V1.png`
- 尺寸：`1536 x 1024`
- 用途：锁定脸型、五官比例与基础表情。

**正向 Prompt**

```text
[GLOBAL CHARACTER ANCHOR],
character expression sheet, grid layout,
left half: large front portrait, neutral expression, highly detailed face,
right half: 2x2 expression panels,
expressions: gentle smile, angry, sad, surprised,
same facial structure, locked facial proportions, same hairstyle, same makeup,
white background, clean reference sheet
```

**检查项**

- [ ] 每个表情都是同一张脸。
- [ ] 眉眼鼻唇比例没有漂移。
- [ ] 妆容、瞳色、发型一致。

### 图03｜三视图

- 文件名：`PRJ01_[角色名]_[档位]_03_三视图_V1.png`
- 尺寸：`2048 x 1024`
- 用途：锁定正面、侧面、背面结构。

**正向 Prompt**

```text
[GLOBAL CHARACTER ANCHOR],
character turnaround sheet, three views side by side,
front view + side profile + back view,
neutral standing pose, same body proportions, same outfit construction,
clear front side back labels, white background, accurate design reference
```

**检查项**

- [ ] 三个角度头身比一致。
- [ ] 服装正侧背结构能对上。
- [ ] 种族特征没有丢失。

### 图04｜服装分解与饰品

- 文件名：`PRJ01_[角色名]_[档位]_04_服装分解饰品_V1.png`
- 尺寸：`1536 x 1024`
- 用途：展示服装层次、材质、发饰与身体饰品。

**正向 Prompt**

```text
[GLOBAL CHARACTER ANCHOR],
costume and accessory breakdown sheet, split layout,
left: three costume layers, underwear layer + middle garment layer + outerwear layer, material callouts,
right top: hairstyle and hair accessories,
right bottom: jewelry, ornaments, signature accessories, close-up details,
white background, detailed reference
```

**检查项**

- [ ] 内衣、中衣、外衣三层结构清晰。
- [ ] 材质差异可见。
- [ ] 饰品与角色身份相关。

### 图05｜基础姿态展示

- 文件名：`PRJ01_[角色名]_[档位]_05_基础姿态_V1.png`
- 尺寸：`1536 x 1024`
- 用途：展示待机和行走姿态。

**正向 Prompt**

```text
[GLOBAL CHARACTER ANCHOR],
basic pose sheet, two full body poses side by side,
pose 1: neutral idle stance, [站姿重心],
pose 2: walking pose, [步态特点],
same face, same body proportions, same outfit,
white background, readable silhouette
```

**检查项**

- [ ] 两个姿态体型一致。
- [ ] 动作符合角色职业和性格。
- [ ] 服装没有换款。

### 图06｜扩展表情集

- 文件名：`PRJ01_[角色名]_[档位]_06_扩展表情_V1.png`
- 尺寸：`1536 x 1024`
- 用途：补足社交与剧情表情。

**正向 Prompt**

```text
[GLOBAL CHARACTER ANCHOR],
extended expression sheet, 2x4 grid,
same character face, same facial proportions,
expressions: confident, shy, confused, proud, irritated, ecstatic trance, shocked, flustered lovestruck daze,
consistent lighting, white background, clean reference sheet
```

女性角色扩展表情说明：使用 `ecstatic trance`、`flustered lovestruck daze`、`breathless blush`、`entranced gaze` 等非露骨词汇表现强烈情绪、心动、陶醉或失神；不要写露骨性行为表情、色情表情或明确生理性快感描写。

**检查项**

- [ ] 八个表情都保持同一张脸。
- [ ] 眼睛、鼻子、嘴唇比例没有漂移。
- [ ] 表情差异清楚，不靠换妆或换脸实现。

### 图07｜战斗姿态

- 文件名：`PRJ01_[角色名]_[档位]_07_战斗姿态_V1.png`
- 尺寸：`1536 x 1024`
- 用途：展示战斗中的动作逻辑。

**正向 Prompt**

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

**检查项**

- [ ] 动作符合职业和武器逻辑。
- [ ] 四格体型和服装一致。
- [ ] 动态清楚，没有肢体错误。

### 图08｜武器 / 道具设计

- 文件名：`PRJ01_[角色名]_[档位]_08_武器设计_V1.png`
- 尺寸：`1536 x 1024`
- 用途：展示武器或核心道具结构。

**正向 Prompt**

```text
[GLOBAL CHARACTER ANCHOR],
weapon and prop design sheet,
main weapon: [武器名称与结构], front view + side view + detail close-ups,
material details, damage marks, mechanism notes, scale reference with character hand,
white background, clean technical reference
```

**检查项**

- [ ] 武器结构能从多个角度看清。
- [ ] 材质和机制符合世界观。
- [ ] 尺度与角色体型匹配。

### 图09A｜服装变体：常服 / 日常装

- 文件名：`PRJ01_[角色名]_[档位]_09A_服装变体_常服_V1.png`
- 尺寸：`1024 x 1536`
- 用途：展示角色日常状态服装。

**正向 Prompt**

```text
[GLOBAL CHARACTER ANCHOR],
full body costume variant portrait, standalone reference,
outfit focus: casual daily outfit,
same face, same body proportions, same age impression,
costume silhouette clearly visible, textile and material emphasis,
simple studio background, labeled 09A
```

**检查项**

- [ ] 保留标志性饰品或身份符号。
- [ ] 常服不改变角色年龄感和职业气质。
- [ ] 全身完整展示。

### 图09B｜服装变体：战斗服 / 铠甲

- 文件名：`PRJ01_[角色名]_[档位]_09B_服装变体_战斗服_V1.png`
- 尺寸：`1024 x 1536`
- 用途：展示战斗状态服装。

**正向 Prompt**

```text
[GLOBAL CHARACTER ANCHOR],
full body costume variant portrait, standalone reference,
outfit focus: battle outfit or armor,
same face, same body proportions, same age impression,
protective structure, tactical silhouette, material and armor details,
simple studio background, labeled 09B
```

**检查项**

- [ ] 防护结构和行动方式合理。
- [ ] 武器与服装能配套。
- [ ] 没有换脸或换体型。

### 图09C｜服装变体：礼服 / 正装

- 文件名：`PRJ01_[角色名]_[档位]_09C_服装变体_礼服_V1.png`
- 尺寸：`1024 x 1536`
- 用途：展示正式场合服装。

**正向 Prompt**

```text
[GLOBAL CHARACTER ANCHOR],
full body costume variant portrait, standalone reference,
outfit focus: formal outfit or ceremonial attire,
same face, same body proportions, same age impression,
elegant silhouette, cultural symbols, refined materials,
simple studio background, labeled 09C
```

**检查项**

- [ ] 礼服符号与阵营、阶层或文化相符。
- [ ] 正式感清楚但仍是同一角色。
- [ ] 发型与饰品没有无故大改。

### 图09D｜服装变体：战损版

- 文件名：`PRJ01_[角色名]_[档位]_09D_服装变体_战损版_V1.png`
- 尺寸：`1024 x 1536`
- 用途：展示战斗后或受创状态。

**正向 Prompt**

```text
[GLOBAL CHARACTER ANCHOR],
full body costume variant portrait, standalone reference,
outfit focus: damaged battle outfit,
same face, same body proportions, same age impression,
torn fabric, scratches, dust, bloodless battle damage, repaired details,
simple studio background, labeled 09D
```

**检查项**

- [ ] 战损有方向和原因，不是随机破洞。
- [ ] 角色身份特征仍可识别。
- [ ] 不改变主服装基础结构。

### 图10｜反差风格立绘

- 文件名：`PRJ01_[角色名]_[档位]_10_反差立绘_V1.png`
- 尺寸：`1024 x 1536`
- 用途：展示角色在反差状态下仍保持身份识别。

**正向 Prompt**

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

**检查项**

- [ ] 反差来自情境或状态，不是换角色。
- [ ] 脸、体型、标志物保持一致。
- [ ] 背景、姿态、服装和色彩变化都有清楚设计逻辑。

### 图11A｜扩展服装：伪装 / 潜入装

- 文件名：`PRJ01_[角色名]_[档位]_11A_扩展服装_潜入装_V1.png`
- 尺寸：`1024 x 1536`
- 用途：展示隐蔽行动状态。

**正向 Prompt**

```text
[GLOBAL CHARACTER ANCHOR],
full body extended costume variant portrait,
outfit focus: stealth or disguise outfit,
same face, same body proportions, same signature features,
low profile silhouette, concealed weapon or hidden tool, practical materials,
simple studio background, labeled 11A
```

**检查项**

- [ ] 伪装方式符合世界观。
- [ ] 行动装备清楚。
- [ ] 仍能看出是同一角色。

### 图11B｜扩展服装：夏季轻薄装

- 文件名：`PRJ01_[角色名]_[档位]_11B_扩展服装_夏装_V1.png`
- 尺寸：`1024 x 1536`
- 用途：展示炎热环境或夏季活动状态。

**正向 Prompt**

```text
[GLOBAL CHARACTER ANCHOR],
full body extended costume variant portrait,
outfit focus: summer lightweight outfit,
same face, same body proportions, same signature features,
breathable fabric, lighter color balance, seasonal accessory,
simple studio background, labeled 11B
```

**检查项**

- [ ] 夏季材质和剪裁明确。
- [ ] 角色主色或符号有继承。
- [ ] 不改变基础体型。

### 图12｜发型与发饰变体

- 文件名：`PRJ01_[角色名]_[档位]_12_发型发饰变体_V1.png`
- 尺寸：`1536 x 1024`
- 用途：展示 4 款发型和 4 款头饰。

**正向 Prompt**

```text
[GLOBAL CHARACTER ANCHOR],
hairstyle and head accessory variant sheet, split layout,
top row: 4 hairstyles, loose hair + tied hair + braided hair + combat short hair,
same face, same hair color logic, same facial proportions,
bottom row: 4 head accessories, [头饰类型列表],
white background, labeled reference
```

**检查项**

- [ ] 发型变化不改变脸型。
- [ ] 发色和发质逻辑一致。
- [ ] 发饰与服装文化或阵营相关。

### 图13｜三套配色方案

- 文件名：`PRJ01_[角色名]_[档位]_13_配色方案集_V1.png`
- 尺寸：`1536 x 1024`
- 用途：展示原案、觉醒/异色、限定配色。

**正向 Prompt**

```text
[GLOBAL CHARACTER ANCHOR],
color scheme variant sheet, 3 columns,
left: original color scheme, [原案配色],
middle: awakened or alternate color scheme, [异色逻辑],
right: festival or limited color scheme, [限定配色逻辑],
same pose, same outfit structure, color palette under each design,
white background
```

**检查项**

- [ ] 三套配色结构一致。
- [ ] 异色和限定有明确主题。
- [ ] 配色变化不破坏身份识别。

### 图16｜背景故事场景 A

- 文件名：`PRJ01_[角色名]_[档位]_16_背景故事场景A_V1.png`
- 尺寸：`1344 x 768`
- 用途：展示起源、关键相遇或高光场景。

**正向 Prompt**

```text
[GLOBAL CHARACTER ANCHOR],
cinematic story scene illustration,
story scene: [来自角色背景的具体事件A],
location: [地点], time and atmosphere: [时间/天气/光线],
character action: [角色正在做什么],
emotional state: [当下情绪],
key props or other figures: [关键道具/关键人物/冲突线索],
environmental storytelling, cinematic composition, detailed background,
same face, same body proportions, recognizable signature features
```

**检查项**

- [ ] 场景来自角色背景，不是泛用氛围图。
- [ ] 角色动作能说明事件。
- [ ] 场景道具能强化身份或关系。

### 图17｜背景故事场景 B

- 文件名：`PRJ01_[角色名]_[档位]_17_背景故事场景B_V1.png`
- 尺寸：`1344 x 768`
- 用途：展示创伤、转折、冲突或蜕变场景。

**正向 Prompt**

```text
[GLOBAL CHARACTER ANCHOR],
cinematic story scene illustration,
story scene: [来自角色背景的具体事件B],
location: [地点], time and atmosphere: [时间/天气/光线],
character action: [角色正在做什么],
emotional state: [当下情绪],
key conflict or evidence: [关键冲突/关键线索/重要人物],
environmental storytelling, cinematic composition, dramatic focus, detailed background,
same face, same body proportions, recognizable signature features
```

**检查项**

- [ ] 场景能体现角色价值观转折。
- [ ] 冲突或选择明确。
- [ ] 角色在剧情图里仍与设定图一致。
