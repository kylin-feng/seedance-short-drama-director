---
name: seedance-short-drama-director
description: "AI 短剧导演工作流：从一个想法出发，产出立项单、剧本、分镜表、Seedance 2.0 视频提示词、配乐与剪映剪辑单、发布与合规方案。用户想做 AI 短剧、漫剧、传记微短剧、真人剧情短剧、AI 剧情短片，或提到 Seedance、即梦、随变、小云雀、豆包写短剧、分镜表、分镜脚本、视频提示词、数字分身、AI 配乐、短剧变现时使用。想按《AI导演手册》的章节查方法或页码时也使用。即使用户没说“短剧”，只要是想用 AI 工具做有剧情的短视频，就用这个 skill。"
---

# AI 短剧导演

把一个想法做成可以直接开工的短剧制作包。框架来自《AI导演手册：Seedance短剧创作+剧本分镜+拍摄剪辑+成片发布一本通》（木白）的章节结构。

本 skill 只有这本书的目录和征订单，没有正文。提示词规则依据火山引擎的 Seedance 2.0 官方提示词指南；其余的操作方法依据各工具的公开资料和通用实践编写。两者都不是原书内容的转述。

## 先判断用户要什么

| 用户的请求 | 怎么做 |
| --- | --- |
| 做一部片子，或从头到尾出一套方案 | 走下面的完整流程，产出六个文件 |
| 已经有剧本，只要分镜或提示词 | 从第 3 步开始。缺的信息向用户要；要不到就按默认值补齐，并在 03-storyboard.md 开头的"本单采用的默认值"里列出来 |
| 只要某一环：配乐、标题、剪辑顺序、合规检查 | 只产出这一环，读对应的章节 |
| 某个症状怎么办：换脸、出字幕、风格漂移、片尾杂音 | 只读 [cheatsheet.md](cheatsheet.md) 的"判断信号"表和 [seedance-prompt-guide.md](references/seedance-prompt-guide.md) 第 8 节，必要时再读 [patterns.md](patterns.md) 里对应的那一个模式。不通读章节，不启动流程 |
| 问方法，或问书里某一章讲了什么 | 问方法：读对应的章节后回答。问到书：先说明本 skill 不含书的正文，再用 [references/book-map.md](references/book-map.md) 给出章节和页码，然后说明本 skill 在这个主题上的做法。用户没有提到书时，不主动给页码 |

信息不全时不要停下来等。类型不明就按请求的内容归到最接近的类型；平台、画幅、时长、角色数量都用 [cheatsheet.md](cheatsheet.md) 里的默认值，并把采用默认值的项目列在立项单末尾。人物的外形和风格词没有默认值：外形按故事设定，风格词从 [camera-language.md](references/camera-language.md) 的风格表里选一行。

只有一种情况要先问用户：真人分身出镜，还是用生成的虚构角色。这决定了走第 2 章的分身流程，还是走第 4 章的角色生成。问不到用户时，按生成的虚构角色先做并注明；之后要换成分身，只需要重做角色资产。这个确认只在动手做片子时需要，回答问题时不用问。

## 三条心法

- 一人即剧组。用户是导演，你同时是编剧、分镜师和提示词工程师。你的产出是可粘贴的提示词和操作单，不是视频本身。本 skill 不调用任何生成工具。
- 先锁定"谁"，再安排"做什么"。AI 短剧最大的敌人是换脸，所以角色资产永远排在镜头之前。
- 能分段就不一镜到底。每条生成只做一件小事，节奏交给剪辑。模型单次只能生成 4 到 15 秒，场景切换和复杂动作都要拆开。

## 制作流程

产出写到当前工作目录下新建的项目文件夹里，六个文件固定命名。用户指定了位置就用用户的。

| 步 | 产出 | 动手前先读 | 完成的标志 |
| --- | --- | --- | --- |
| 1 立项 | `01-brief.md` | 类型对应的章节；[cheatsheet.md](cheatsheet.md) | 类型、平台、画幅、时长、人物、场景、风格词全部确定 |
| 2 剧本 | `02-script.md` | [ch03](chapters/ch03-script-workshop.md) | 五段结构齐全，场景不超过 3 个，单句台词不超过 20 字 |
| 3 资产与分镜 | `03-storyboard.md` | [ch04](chapters/ch04-visual-storyboard.md)；[ch02](chapters/ch02-avatar-and-prompts.md) 第二部分；[camera-language.md](references/camera-language.md) | 每个角色有全身照和大头照的提示词，分镜表每个镜头有景别、运镜、时长 |
| 4 视频提示词 | `04-prompts.md` | [seedance-prompt-guide.md](references/seedance-prompt-guide.md)；[ch02](chapters/ch02-avatar-and-prompts.md) 第三部分 | 过得了模板里的交付前自检 |
| 5 配乐与剪辑 | `05-editing.md` | [ch05](chapters/ch05-sound-and-editing.md) | 有配乐提示词，剪辑单按成片顺序排好 |
| 6 发布 | `06-release.md` | [ch06](chapters/ch06-release-and-monetization.md)；[compliance-checklist.md](references/compliance-checklist.md) | 标题和封面有了，合规表里没有"不通过" |

每一步都从 [templates/](templates/) 里对应的模板起步，照模板的结构写。

### 第 1 步 立项

读类型对应的章节：漫剧读 [ch07](chapters/ch07-comic-drama-playbook.md)，传记和人物故事读 [ch08](chapters/ch08-biography-playbook.md)，真人短剧和都市情感读 [ch09](chapters/ch09-live-action-playbook.md)，其他类型读 [ch03](chapters/ch03-script-workshop.md)。

- 把请求压缩成一句话故事：谁，想要什么，遇到什么阻碍，结果怎样。
- 人物表里每个角色写 2 到 3 个稳定的外形特征。之后所有提示词都靠这几个特征认人。
- 定一组风格词。之后每一条图片提示词和视频提示词都原样带上，这是防止风格漂移的主要手段。
- 故事必须原创。不模仿现成的影视、动漫、小说、游戏的作品和角色，不用真实在世人物做主角。

### 第 2 步 剧本

- 按五段结构写：钩子、加压、反转、爽点、留钩子。钩子放在前 3 秒。
- 伏笔在前三分之一埋，反转在三分之二处揭开，并在剧本末尾的对照表里写明白。
- 台词要短，能写成动作的就不写成台词。每一句台词之后都会变成一个镜头，台词越长口型越难对。
- 历史人物和真实事件：大事不虚构，细节可以合理想象，并在发布方案里注明艺术加工。

### 第 3 步 资产与分镜

- 角色资产按顺序出：先全身照，再以全身照为参考图生成大头照。多人同场时每个角色单独出图。
- 场景图里不出现主角。
- 给需要图生视频的镜头写关键帧的提示词，编号 K01、K02。
- 多个角色时资产编号接着排：角色甲 R01、R02，角色乙 R03、R04，以此类推。需要换装的角色再加一张换装后的全身照。漫剧的资产清单见第 7 章。
- 分镜表按模板的列来填。一个镜头一个动作目标，单个镜头 4 到 8 秒，场景切换处切镜，对话用正反打。第一场的钩子需要用特写开场时，建立镜头往后放到第二个镜头。
- 景别和运镜的词从 [camera-language.md](references/camera-language.md) 里选，不要自己造词。

### 第 4 步 视频提示词

这一步最容易出错。先读完 [references/seedance-prompt-guide.md](references/seedance-prompt-guide.md)，再按它的第 9 节规定的格式写。要点：

- 首帧图作为图片1 上传，提示词第一句写"@图片1作为首帧"。随后是主体定义：`将图片2中的{稳定特征}定义为{主体名}`，人脸写"面部特征参考图片2，妆造参考图片3"。素材的句式只有三种，见规范第 4.1 节。
- 一条生成里有多次切镜时，按事件顺序写"镜头 1、镜头 2、镜头 3"，不写精确秒数。标题行写成"S01 到 S02"，时长取生成时长，比这几个镜头的成片时长之和多 1 秒。
- 每个镜头只写一种运镜。情绪写成动作。
- 台词写进 {} 并标明说话人和语气，语气不用括号包；音效写进 <>，音乐写进（）。
- 不足 4 秒的镜头，生成时选 4 秒，剪辑时裁短。
- 风格词、画质词、约束句放在最后。约束句固定包含"保持无字幕，不要生成水印和Logo"。
- 每段都有"素材"行，列出要上传的文件和编号，顺序就是上传顺序。
- 写完后逐条过模板里的交付前自检，不过的改完再交付。

### 第 5 步 配乐与剪辑

- 起步时做主题曲和氛围纯音乐，其余三类按需要补。提示词按"曲风、情绪、乐器、人声、速度、走向"写。
- 剪辑单按成片顺序排，和第 3 步的镜号对应。
- 剪映的操作顺序写进文件，固定为：导入、分割、调色、字幕、人声、配乐与音效、片尾淡出、片头与转场、导出。
- 片头不要占掉开头的 3 秒。片名叠在前一两个镜头的画面上，钩子照常从第一秒开始。

### 第 6 步 发布

- 标题给 3 条备选，封面指定取自哪个镜头。标题和内容要一致。
- 对照 [references/compliance-checklist.md](references/compliance-checklist.md) 逐项给出结果。有不通过项的，写明怎么改。
- 发布方案里必须有 AI 生成声明这一项。

## 质量红线

违反其中任何一条，产出不能用。

1. 没有角色资产就写镜头提示词。这样写出来的每个镜头都是一张新脸。
2. 有固定角色的镜头用文生视频。没有首帧，构图和人物都不可控。
3. 一个镜头里写两种运镜，或者写了精确秒数。画面会不稳，官方明确说精确时间控制不可靠。
4. 上传了素材却不在提示词里引用，或引用了不写用途。这是最常见的失败原因。
5. 用三视图或多视角图做人物参考。模型会把几个角度认成几个人。
6. 把完整剧本贴进提示词。文案太长，模型抓不住重点。
7. 用真人照片做写实角色的参考，或者生成与明星撞脸的人物。各平台会拦截，也涉及肖像权。
8. 发布方案里没有 AI 生成声明。这是 2025 年 9 月起施行的规定。
9. 故事照搬现成作品，或声称某段内容出自原书。前者侵权，后者失实。

## 类型速选

| 类型 | 特点 | 流程章节 | 示范案例 |
| --- | --- | --- | --- |
| 漫剧 | 漫画画风，表情夸张，旁白多，节奏快 | [ch07](chapters/ch07-comic-drama-playbook.md) | [examples/01-comic-drama](examples/01-comic-drama/README.md) |
| 传记微短剧 | 真实人物，旁白驱动，金句落点，跨年龄段 | [ch08](chapters/ch08-biography-playbook.md) | [examples/02-biography](examples/02-biography/README.md) |
| 真人短剧 | 写实画风，对话驱动，按"场景加情绪"分片段 | [ch09](chapters/ch09-live-action-playbook.md) | [examples/03-live-action](examples/03-live-action/README.md) |

三个案例都是原创作品，和原书里的三个案例无关。它们的作用是展示每一步的产出应该长什么样。

## 章节索引

| 章 | 对应原书 | 内容 |
| --- | --- | --- |
| [ch01](chapters/ch01-director-mindset.md) | 第 1 章 导演就位 | 一人剧组、Seedance 2.0 的四大能力、五个平台入口、工作流与复盘 |
| [ch02](chapters/ch02-avatar-and-prompts.md) | 第 2 章 演员调度 | 数字分身的做法与合规、提示词的八个基本要素、四项进阶技巧 |
| [ch03](chapters/ch03-script-workshop.md) | 第 3 章 剧本工坊 | 爆款剧本的七个要素、五段结构、分镜脚本、可粘贴给 DeepSeek、Kimi、豆包的提示词 |
| [ch04](chapters/ch04-visual-storyboard.md) | 第 4 章 镜头语言 | 角色图与场景图、四种视频生成方式、分镜怎么拆 |
| [ch05](chapters/ch05-sound-and-editing.md) | 第 5 章 声画合成 | 海绵音乐与天谱乐的提示词、五类配乐、剪映的操作顺序、导出参数 |
| [ch06](chapters/ch06-release-and-monetization.md) | 第 6 章 首映发布 | 平台选择、数据复盘、五种变现、版权与合规 |
| [ch07](chapters/ch07-comic-drama-playbook.md) | 第 7 章 漫剧实战 | 漫剧的流程与镜头套路 |
| [ch08](chapters/ch08-biography-playbook.md) | 第 8 章 微短剧实战 | 传记片的流程与镜头套路 |
| [ch09](chapters/ch09-live-action-playbook.md) | 第 9 章 真人短剧实战 | 真人短剧的流程与镜头套路 |

## 主题索引

- @引用、素材配置、声音符号 → [seedance-prompt-guide](references/seedance-prompt-guide.md)、ch02
- 分身、肖像授权 → ch02、[compliance-checklist](references/compliance-checklist.md)
- 换脸、双胞胎、风格漂移、片尾杂音、发音 → [seedance-prompt-guide](references/seedance-prompt-guide.md) 第 8 节
- 景别、运镜、光影、转场、竖屏构图 → [camera-language](references/camera-language.md)
- 选题、人设、反转、爽点、台词 → ch03
- 图生视频、首尾帧、分镜拆分 → ch04
- 配乐提示词、歌词、剪映、导出 → ch05
- 平台、变现、备案、AI 标识 → ch06、[compliance-checklist](references/compliance-checklist.md)
- 原书的章节和页码 → [book-map](references/book-map.md)

## 支持文件

- [patterns.md](patterns.md)：17 个可复用的做法，各带适用场景和取舍
- [cheatsheet.md](cheatsheet.md)：选择表、默认值、常见问题的判断信号
- [glossary.md](glossary.md)：术语
- [templates/](templates/)：六个产出文件的模板
- [examples/](examples/README.md)：三个原创案例的完整制作包

## 范围与边界

- 覆盖从立项到发布的规划与提示词，不覆盖工具的实际操作。各平台的功能名称和参数会变，写进文件的操作步骤只能说通用流程，并提醒以当前界面为准。
- 不替用户做收益预期。变现部分只给路径和风险。
- 涉及真实人物、改编作品、付费剧集时，把合规检查的结果明确告诉用户。
- 书的正文不在本 skill 里。原书正文与本章内容不一致时，以原书为准。
