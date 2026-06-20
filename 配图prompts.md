# Founder Memorial · 配图 Prompt 清单

游戏里每个「选项页」都预留了配图占位框(16:9)。你按下面 prompt 生成后,把图片命名成对应文件名、放进 `img/` 目录即可自动显示。

> 程序会自动给图片叠加 **绿色磷光 + 扫描线 + screen 混合**滤镜,所以**生成时不用刻意做成绿色**——给灰度/单色或低饱和的图,经滤镜后会自然融进 CRT 屏幕。最适合的是**单色/双色调、低饱和、暗背景、颗粒感**的图。

---

## 通用风格前缀(建议每条 prompt 都带上)

**英文(推荐喂给生图模型):**
```
1980s–1990s retro CRT computer terminal art, monochrome / duotone, dark background,
low-key lighting, heavy film grain and dithering, slight scanline texture, pixel-art
meets vintage engraving, melancholic and solemn museum mood, faded archival relic,
high contrast, no text, no logo, 16:9 composition
```

**中文(风格说明,便于你调):**
复古 CRT 终端美学、单色或双色调、暗背景、低调打光、强颗粒/抖动、轻微扫描线、像素风混合老式版画质感、肃穆而略带哀悼的博物馆氛围、像褪色的档案遗物、高对比、**画面内不要文字/logo**、16:9。

**统一比例**:16:9(建议 1280×720 或更高)。

---

## 必需配图(9 张)

### 1. `img/01_relics.png` — 遗物室
**中文主体**:博物馆仓库里一张孤零零的桌子,桌上摆着一杯冷掉的咖啡、一本翻开但写了一半的笔记本(OKR)、三叠路演 PPT 文件、一张打印出来的增长曲线截图;落灰、聚光灯打在桌面、四周黑暗。
**EN prompt**:
```
A lone wooden table in a dark museum storage room, a cold half-finished cup of coffee,
an open notebook with unfinished handwriting, three stacks of printed pitch-deck papers,
a printed growth-curve chart, dust in the air, single spotlight from above, everything
else in shadow. [+通用风格前缀]
```

### 2. `img/02_interview.png` — 生前采访录像
**中文主体**:一间空的访谈演播室,一把空的访谈椅、一台老式摄像机对着它、一束顶光,主持人座位是空的;像一段没人观看的旧录像、画面边缘有录像带噪点。
**EN prompt**:
```
An empty TV interview studio, one empty guest chair under a single spotlight, a vintage
broadcast camera pointed at it, the host's seat empty, VHS tape noise and tracking lines,
abandoned recording, lonely atmosphere. [+通用风格前缀]
```

### 3. `img/03_tech.png` — 技能鉴定(验尸/法医台)
**中文主体**:一张冷冰冰的法医鉴定台,台上摊着一双手的轮廓 + 一块发光的机械键盘,旁边墙上挂着一张大脑扫描图;实验室无影灯、金属反光、临床冷峻。
**EN prompt**:
```
A cold forensic examination table, a pair of disembodied hands resting beside a glowing
mechanical keyboard, a brain scan x-ray displayed on the wall, clinical surgical light,
metallic reflections, sterile autopsy lab, eerie. [+通用风格前缀]
```

### 4. `img/04_age.png` — 碳定年
**中文主体**:考古/碳定年场景,一具被部分挖掘出的「创业者」骨架或半身像标本被刻度尺和年轮环包围,实验仪器、扫描射线、地层剖面;像在测定一件文物的年代。
**EN prompt**:
```
An archaeological carbon-dating scene, a partially excavated skeleton/bust specimen of a
"founder" surrounded by measuring scales and concentric age rings, scientific scanning
rays, soil strata cross-section, laboratory instruments, dating an artifact. [+通用风格前缀]
```

### 5. `img/05_track.png` — 赛道陈列馆
**中文主体**:一条极长、落满灰尘的博物馆走廊,两侧是一个个玻璃展厅入口,纵深透视消失在远处的黑暗里;空无一人、光柱从天窗斜射、漂浮的尘埃。
**EN prompt**:
```
An extremely long dusty museum corridor with rows of glass exhibition hall entrances on
both sides, deep one-point perspective vanishing into darkness, empty, shafts of light
from skylights, floating dust particles, abandoned grandeur. [+通用风格前缀]
```

### 6. `img/06_investor.png` — 投资人接待室
**中文主体**:一间空无一人的会议室,长桌上放着一份 Term Sheet 文件、一盒冷掉的披萨、一瓶矿泉水;墙上挂钟显示开会时间已过,投资人始终没来;冷清、等待感。
**EN prompt**:
```
An empty meeting room, a long table with a "term sheet" document, a box of cold pizza,
a bottle of water, a wall clock showing the meeting time has long passed, the investor
never arrived, cold, the feeling of waiting in vain. [+通用风格前缀]
```

### 7. `img/07_night.png` — 深夜办公室
**中文主体**:凌晨 2:13 的空办公室,只有一块显示器还亮着,屏幕冷光照亮一把空椅子和散落的外卖盒,窗外是深夜城市的微光;孤独、过劳。
**EN prompt**:
```
An empty open-plan office at 2:13 AM, only one computer monitor still glowing, its cold
light illuminating an empty chair and scattered takeout boxes, faint city lights through
the window at night, solitude and burnout. [+通用风格前缀]
```

### 8a. `img/08a_history_visual.png` — 浏览记录(图像审美支线)
**中文主体**:一面拼贴墙,贴满电影截图、字体样张、设计灵感图、配色卡,只夹着零星两张融资新闻;像一个审美驱动者的收藏夹被铺开展示。
**EN prompt**:
```
A collage wall covered with film stills, typography specimens, design mood-board images
and color swatches, with only two stray startup-funding news clippings pinned among them,
an aesthete's bookmark folder spread out as an exhibit. [+通用风格前缀]
```

### 8b. `img/08b_history_agent.png` — 浏览记录(Agent 支线)
**中文主体**:一本被翻烂的书《未来所有工作都会消失》摊在桌上,书页卷边、贴满便利贴,周围是一堆关于「AI 取代人类工作」的剪报与浏览器标签截图;焦虑、反复阅读的痕迹。
**EN prompt**:
```
A worn, heavily dog-eared book titled with "all future jobs will disappear" theme lying
open on a desk, covered in sticky notes, surrounded by clippings and browser-tab printouts
about AI replacing human jobs, traces of obsessive re-reading, anxious mood. [+通用风格前缀]
```

---

## 可选加图(想更完整再生成,程序里我可以随时接上)

| 文件名 | 用途 | 主体 |
|---|---|---|
| `img/00_intro.png` | 开场 | 一台被陈列在玻璃罩里的旧电脑/创业者半身标本,博物馆射灯,「藏品」氛围 |
| `img/end_rocker.png` 等 ×10 | 各结局遗像 | 每种人格一张「遗像/证件照」风格肖像(可剪影),配合结果页 |

需要结局遗像的话告诉我,我把 10 个肖像 prompt 也整理出来,并在结果页加一个遗像图位。

---

## 放置方式
生成好的图片 → 重命名为上面的文件名 → 放进 `founder-memorial/img/` 目录 → 刷新页面即可。
没放图时,占位框会显示 `[ 配图占位 ] img/xx.png`,不影响游玩。
