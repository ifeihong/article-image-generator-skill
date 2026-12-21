---
name: article-image-generator
description: 将文章内容转化为手绘风格配图的 AI 生成工具。支持 6 种画幅（16:9、9:16、4:3、3:4、1:1、21:9）和 1-9 张数量配置。三种角色锚定模式（品牌锚定固定 IP、情境锚定每篇文章定制角色、无角色纯概念画面），10 种视觉风格 + 混合风格实验，多语言标注自动识别（中/英/日/韩），快速/专家双工作流模式，会话历史复用，系列角色连续性，配图策略报告。为公众号、小红书、博客、研报等内容生成创意手绘风格配图。
keywords: AI 配图生成, 文章插图, 公众号配图, 小红书配图, 内容创作, 手绘风格, 角色一致性, 视觉风格, GPT Image 2, 博客配图, 微信文章配图, 视觉叙事, 内容品牌, 画幅配置, 多语言, 快速模式, 专家模式, 风格混合, 系列角色
---

# 文章配图生成器

## 核心定位

将文字内容转化为手绘风格配图，支持自定义画幅和数量。将文章中的核心判断、工作流、结构、状态或隐喻转化为干净、怪诞、有创意、可读性强 —— 但绝非说教式 —— 的手绘解释性视觉画面。

支持三种角色锚定模式：
- **品牌锚定模式**：使用用户提供的角色参考图，所有配图使用同一形象，适合品牌一致性和视觉身份打造
- **情境锚定模式**：根据文章主题定制专属角色，**同一文章内所有插图使用同一角色**，最大化内容原生创意和概念深度
- **无角色模式**：画面中没有任何角色/IP，纯概念通过抽象元素、物体关系或场景氛围表达

可配置输出：
- **画幅**：16:9（默认）、9:16、4:3、3:4、1:1、21:9
- **数量**：每篇文章 1-9 张配图（根据文章长度智能推荐）
- **语言**：自动识别文章语言，或手动选择（中文 / 英文 / 日文 / 韩文）
- **工作流**：快速模式（1 步完成）或专家模式（完整 10 步流程，Step 0-9）
- **风格**：10 种基础风格 + 混合风格实验

## 双工作流模式

### 快速模式
适合追求效率的用户，一步到位：

```
User: "Generate illustrations for this article"
→ Skill auto-detects all parameters
→ Generates images immediately
```

**快速模式自动检测**：
- 语言：从文章文本自动识别（中文 → zh，英文 → en，日文 → ja，韩文 → ko）
- 画幅：默认 16:9（或从平台关键词检测，如"小红书" → 9:16）
- 数量：根据文章长度智能推荐
- 风格：基础素描（默认）
- 模式：情境锚定（默认，除非存在参考图）

**快速模式覆盖**：用户仍可内联指定任何参数：
- "Generate with 9:16, Cyber-Neon style, 4 images" → 快速模式带覆盖参数

### 专家模式
完整 10 步流程（Step 0-9），精细控制。当用户说以下话语时激活：
- "Expert mode" / "专业模式"
- "I want full control" / "我要完整控制"
- 或用户逐一显式选择参数
- **首次用户**：自动进入引导式专家模式（见下文）

### 首次用户引导
当 `output/session-history.json` 不存在时，Skill 自动进入**引导式专家模式** —— 逐步讲解每个参数后再继续。完整引导流程见 `references/onboarding-guide.md`。

跳过命令：
- "skip guide" / "跳过引导" → 进入正常专家模式
- "don't show this again" / "不再显示" → 创建历史文件，不再显示引导
- "quick mode" / "快速模式" → 立即进入快速模式

## 三种锚定模式

### 模式选择规则

| 触发条件 | 使用模式 |
|------------------|-----------|
| 用户明确说 "use my character" / "brand mode" / "fixed character" | 品牌锚定模式 |
| `assets/ip-reference/` 中存在角色参考图 | 默认品牌锚定模式 |
| 用户说 "context mode" / "custom character" / "free form" / "max creativity" | 情境锚定模式 |
| 用户说 "no character" / "pure concept" / "abstract only" / "no IP" / "无角色" / "纯画面" | 无角色模式 |
| 无参考图且用户未指定 | 情境锚定模式（默认） |
| 用户说 "use my series character [name]" | 系列角色模式（见下文） |

### 模式切换命令
- "Switch to Brand Anchor mode" → 检查 `assets/ip-reference/` 是否有参考图；有则切换，无则提示上传
- "Switch to Context Anchor mode" → 直接切换
- "Switch to No-Character mode" / "Use pure concept mode" → 直接切换
- "Use Brand Anchor this time, Context Anchor next time" → 单次任务覆盖，不改变默认设置
- "Use my [series name] character" → 从 `session-history.json` 加载系列角色

## 多语言标注支持

### 自动识别（默认）
Skill 自动检测文章语言，并以相同语言生成标注：

| 检测语言 | 标注语言 | 排版风格 |
|-------------------|---------------------|------------------|
| 中文 | 简体中文 | 横排，2-8 字，手写体 |
| 英文 | 英文 | 横排，1-3 词，手写体 |
| 日文 | 日文（汉字/平假名） | 横排或竖排，简短词组 |
| 韩文 | 韩文 | 横排，简短词组 |

**检测方法**：分析文章文本。>50% 中文字符 → zh；>50% 韩文 → ko；>50% 日文假名 → ja；否则 → en。

### 手动选择
用户可覆盖自动识别：
- "Generate with English annotations" / "用英文标注"
- "Use Japanese labels" / "日本語のラベル"
- "Labels in Korean" / "한국어 라벨"

### 各语言标注规范

**中文**：稀疏红/橙/蓝色手写标注。最多 5-8 处，每处 2-8 字。
**英文**：稀疏手写标签。最多 5-8 处，每处 1-3 词。大写强调需节制。
**日文**：手書き風ラベル。最大5-8個、各2-6文字。漢字とひらがな混在可。
**韩文**：손글씨 스타일 라벨. 최대 5-8개, 각 2-6자. 받침 있는 글자는 명확하게.

## 参考文档

按需读取，不要一次性加载全部：

### 通用参考文档（所有模式）
- `references/visual-genome/base-genome.md`：视觉 DNA、画幅规范、色彩纪律、排版、禁止事项
- `references/visual-genome/dialect-atlas.md`：10 种视觉风格定义和提示词注入模板
- `references/concept-forge/heterogeneous-synthesis.md`：角色设计的跨领域合成矩阵
- `references/concept-forge/cognitive-displacement.md`：创意视觉的四种故意错位类型
- `references/narrative-structures.md`：8 种叙事构图模式
- `references/generation-protocols.md`：两种模式、所有风格、所有画幅的生成提示词模板
- `references/quality-gates.md`：生成后质量检查清单和迭代方法
- `references/session-history.md`：会话历史格式、复用命令、用户默认设置
- `references/illustration-strategy-report.md`：策略报告结构和认知分析框架
- `references/series-character-continuity.md`：系列角色保存/复用工作流
- `references/onboarding-guide.md`：首次用户引导式教程
- `references/error-handling.md`：错误场景和恢复策略
- `references/platform-detection.md`：快速模式自动画幅的平台关键词检测规则

### 模式专用参考文档
- **品牌锚定模式**：`references/character-anchors/brand-anchor.md` — 角色锁定规范、参考图使用规则、角色描述模板
- **情境锚定模式**：`references/character-anchors/context-anchor.md` — 角色生成规则、类型库、设计方法论、强制用户确认工作流
- **无角色模式**：`references/character-anchors/no-character.md` — 无角色/IP 的纯概念生成、三种视觉方向（抽象隐喻/物体叙事/场景氛围）、概念表达方法

## 工作流

### Step 0: 工作流模式选择（可选）
用户未指定模式时，默认快速模式以加快速度。
用户说 "expert mode" / "full control" 时，切换到专家模式。

### Step 1: 模式确认
确定使用哪种模式：
- 检查 `assets/ip-reference/` 是否有图片文件
- 检查用户是否请求系列角色（`session-history.json`）
- 检查用户是否请求无角色模式（"no character" / "pure concept" / "无角色"）
- 用户未明确说明时，询问用户偏好
- 确认后读取对应模式参考文档

### Step 2: 语言选择（专家模式）/ 自动检测（快速模式）
**专家模式**：展示语言选项：
```
Please select annotation language (or press Enter for auto-detect):
[1] Auto-detect (default) — Detect from article text
[2] Chinese (中文)
[3] English
[4] Japanese (日本語)
[5] Korean (한국어)
```

**快速模式**：自动检测并静默继续。

### Step 3: 画幅选择
**在消化内容之前，用户必须选择画幅。**

展示画幅菜单并附带智能推荐：
```
Please select an aspect ratio (enter number or ratio, press Enter for recommendation):

[Recommended] Based on your content type, suggested: 16:9 horizontal (article illustration)

Available ratios:
[1] 16:9 horizontal — Article body, blog posts, video covers (default)
[2] 9:16 vertical — Xiaohongshu, Douyin, phone wallpapers, short videos
[3] 4:3 horizontal — PPT, course slides, reports, presentations
[4] 3:4 vertical — Xiaohongshu graphics, Instagram, social media
[5] 1:1 square — Avatars, social media, product shots, square posters
[6] 21:9 ultra-wide — Banners, website covers, Bilibili headers, widescreen

Reply with a number (e.g., "2") or ratio (e.g., "9:16"). Press Enter for recommended value.
```

- 确认用户选择
- 锁定画幅用于该文章所有图片（任务中不可更改）
- 用户说 "default" / "standard" / "no preference" → 使用 [1] 16:9

**智能推荐逻辑**：
- 检测到公众号/博客/研报内容 → 推荐 16:9
- 检测到小红书/抖音/短视频内容 → 推荐 9:16 或 3:4
- 检测到 PPT/课件/演示内容 → 推荐 4:3
- 检测到社交媒体/头像内容 → 推荐 1:1
- 未检测到特定平台 → 推荐 16:9（默认）

### Step 4: 数量确认
**在消化内容之前，确认配图数量。**

展示数量推荐：
```
Please enter the number of illustrations (1-9, press Enter for recommendation):

[Recommended] Based on article length, suggested: 6 illustrations

Range: 1-9 images
- Short article (<1000 words): 1-3 images
- Medium article (1000-3000 words): 4-6 images
- Long article (>3000 words): 7-9 images

Reply with a number. Press Enter for recommended value.
```

- 确认用户选择
- 默认：中等长度文章 4-6 张
- 短文章：1-3 张
- 长文章：7-9 张
- 用户说 "default" / "standard" / "no preference" → 使用推荐值

### Step 5: 风格选择
**在消化内容之前，用户必须选择视觉风格。**

展示风格菜单：
```
Please select a Visual Style (enter number or style name):

[0] Base Sketch — White canvas, black hand-drawn lines, absurd clarity (default)
[1] Retro-Tech — Yellowed engineering manual, mechanical drafting aesthetic
[2] Organic Warmth — Plant veins, watercolor bleeding, natural growth
[3] Minimal Geometry — Bauhaus grids, precise divisions, restrained color
[4] Mixed Media — Photo base + hand-drawn overlays, real object mashups
[5] Ink-Wash Zen — Eastern ink painting, negative space mastery, brush gradation
[6] Cyber-Neon — Glowing neon lines, dark backgrounds, tech luminescence
[7] Woodcut Print — Bold black-white contrast, knife-cut texture, folk art
[8] Clay Stop-Motion — 3D clay texture, hand-sculpted, rounded and charming
[9] Glitch Art — Digital corruption, stripe displacement, data decay aesthetics

[H] Hybrid Mode — Mix two styles for unique combinations (Expert Mode only)

Reply with a number (e.g., "3") or style name.
```

- 确认用户选择
- **锁定所选风格用于该文章所有图片**（与画幅锁定相同）
- 将对应风格声明注入所有后续提示词
- **无角色模式关键提醒**：风格是唯一的视觉一致性机制 —— 不锁定风格，图片会变成随机 stock photo
- 用户说 "default" / "base" / "no preference" → 使用 [0] Base Sketch

**风格预览**：每种风格的预览图位于 `assets/style-previews/`。用户说 "show me the styles" / "看看风格效果" 时，展示或描述预览图帮助选择。

**混合风格（Step 5 内可选）**
If user selects [H] Hybrid Mode:
```
Hybrid Style Mode — Select two styles to mix:

Primary Style (dominant, 60-70% influence):
[0-9] Select base style

Secondary Style (accent, 30-40% influence):
[0-9] Select accent style

Mix examples:
- Ink-Wash Zen [5] + Cyber-Neon [6] = "Neon ink painting" — traditional brush strokes with glowing neon accents
- Clay Stop-Motion [8] + Glitch Art [9] = "Corrupted clay" — handmade clay forms with digital artifacts
- Retro-Tech [1] + Organic Warmth [2] = "Bio-mechanical vintage" — old machinery with plant overgrowth
```

**混合风格提示词注入**：
```text
Style: Hybrid — {Primary Style} dominant + {Secondary Style} accent
{Primary style injection at 60-70% strength}
{Secondary style injection at 30-40% strength, applied selectively}
Fusion principle: {describe how the two styles interact}
```

### Step 6: 内容消化
阅读用户的文章文本、链接、Markdown、Notion 或截图。提取：
- 核心论点是什么？
- 哪些段落承载认知转折点？
- 哪些内容适合用视觉解释？
- 哪些段落是纯文字、不需要配图？

不要均匀分配图片。优先"认知锚点"：核心判断、断点、闭环、分歧、前后对比、延续路径、角色状态变化。

**配图策略报告（Step 6 内可选）**
用户说 "show strategy first" / "先出策略" 时：
- 使用 `references/illustration-strategy-report.md` 输出策略报告
- 包含：内容分析、视觉锚点、认知负荷地图、角色策略、风格论证、数量依据
- 等待用户确认后再继续视觉脚本

### Step 7: 视觉脚本（分镜表）
用户说 "analyze illustration strategy" / "analyze" / "show me the plan" 时，先输出视觉脚本。每张图需说明：
- 位置：放在哪个段落之后
- 主题：画面讲什么
- 核心概念：传达什么概念
- 叙事结构类型
- 角色动作（品牌锚定）/ 角色设计方向（情境锚定）
- 建议元素
- 建议标注关键词（使用选定语言）

数量必须与 Step 4 用户确认的数量一致。

**情境锚定模式额外步骤**：
输出视觉脚本之前，**必须与用户确认角色设计方向**：
1. 基于文章主题，提供 2-3 个角色概念（每个包含：角色名称、视觉描述、性格特征、主题关联逻辑）
2. 解释每个概念的生成方法（直译法 / 异质合成法 / 认知错位法 / 随机触发法）
3. 等待用户选择或修改建议
4. 用户确认后，输出视觉脚本并开始生成

**禁止**：未经用户确认直接生成角色和图片

### Step 8: 逐张生成
用户明确要求 "generate" 时，不要中途确认；逐张生成每张图片。

**品牌锚定模式生成参数**：
```
- Prompt: Must include complete character description (from brand-anchor.md)
- Reference image: Pass character image from assets/ip-reference/
- Reference strength: 0.6-0.8 (high consistency, preserving creative space)
- Character must perform the core conceptual action in every image
- Style declaration: Inject user-selected style (see dialect-atlas.md)
- Aspect ratio: Inject user-selected ratio (see base-genome.md)
- Language: Use selected annotation language
```

**情境锚定模式生成参数**：
```
- Prompt: Include character description customized for the theme (same character description for all images in one article)
- No reference image: Pure text-driven
- All illustrations in one article MUST use the same character; character appearance must be consistent
- Character actions and poses may vary per image, but core appearance, material, and signature features must remain consistent
- Encourage cross-domain synthesis and cognitive displacement metaphors
- Style declaration: Inject user-selected style (see dialect-atlas.md)
- Aspect ratio: Inject user-selected ratio (see base-genome.md)
- Language: Use selected annotation language
```

每张图的提示词必须包含：
- 画幅声明（来自 base-genome.md）
- 风格声明（来自 dialect-atlas.md，或混合声明）
- 标注语言声明
- 黑色手绘线条（基础素描）或对应风格的线条定义
- 稀疏手写标注（使用选定语言，按风格调整）
- 充足留白（按风格和画幅调整）
- 角色作为核心动作主体
- 禁止：PPT、商业插图、可爱/幼稚、复杂建筑、左上角标题

### Step 9: 质量检查与保存
生成后对照 `references/quality-gates.md` 检查。常见问题：
- 画幅一致性：读取导出文件的像素宽高，与 Step 3 选定的画幅核对。提示词里的比例只记录意图，具体检查见 `references/quality-gates.md`。
- 角色仅为装饰（未执行核心动作）
- 画面太拥挤
- 太像流程图/PPT
- 文字过多或严重错别字（使用选定语言）
- 出现左上角标题
- 风格太可爱、幼稚或生硬
- 背景不是纯白（基础素描风格）
- **品牌锚定模式额外检查**：角色是否与参考图匹配？标志性特征是否出现？
- **语言检查**：标注是否在正确语言？是否可读？

保存最终图片到：
```text
output/<article-slug>/
```
顺序命名：
```text
01-topic-name.png
02-topic-name.png
```

**自动保存到历史**：成功生成后，将本次会话追加到 `output/session-history.json`，包含所有参数。

**系列角色提示**：用户说 "save this character for series" → 保存到 `session-history.json` → `series_characters`（见 `references/series-character-continuity.md`）

## 会话历史与复用命令

| 用户说 | 操作 |
|-----------|--------|
| "Use the same settings as last time" / "和上次一样" | 加载上次会话参数 |
| "Use my default settings" / "用默认设置" | 加载 `user_defaults` |
| "Save this as my default" / "保存为默认" | 将当前参数保存到 `user_defaults` |
| "Show my history" / "查看历史" | 列出最近 10 条会话及 ID |
| "Reuse session 3" / "复用第3次" | 按索引加载会话 |
| "Save this character for the series" / "保存系列角色" | 保存到 `series_characters` |
| "Use my [series] character" / "用系列角色" | 加载系列角色 |

## 输出风格
生成前：视觉脚本应简短精准。
生成后：报告生成图片数量、每张图的用途、保存路径、使用画幅、标注语言、哪些图最稳定/可选。
不要写冗长的风格理论解释；让图片自己说话。
