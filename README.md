<p align="center">
  <img src="docs/images/book-cover.jpg" alt="《AI导演手册：Seedance短剧创作+剧本分镜+拍摄剪辑+成片发布一本通》封面" width="220">
</p>
<p align="center"><sub>《AI导演手册：Seedance短剧创作+剧本分镜+拍摄剪辑+成片发布一本通》<br>木白 编著，北京大学出版社</sub></p>

# seedance-short-drama-director

AI 短剧导演 Agent Skill。给它一个想法，它产出一套可以直接开工的短剧制作包：立项单、剧本、分镜表、Seedance 2.0 视频提示词、配乐与剪映剪辑单、发布与合规方案。

工作流按《AI导演手册：Seedance短剧创作+剧本分镜+拍摄剪辑+成片发布一本通》（木白，北京大学出版社）的 9 章结构组织。

## 来源说明

- 本 skill 依据这本书的新书征订单和目录搭建。书的正文没有拿到，也不在本仓库里。
- 章节骨架、流程顺序和各章主题来自目录。各章的具体方法、示例和提示词由本仓库依据公开资料编写，不是原书内容的转述。对照表见 [references/book-map.md](references/book-map.md)。
- Seedance 2.0 提示词的规则依据[火山引擎官方的提示词指南](https://docs.volcengine.com/docs/ark/seedance-2-0-prompt-guide)，其余操作方法来自各工具的公开说明和通用实践。
- 三个案例是原创故事，与原书的三个案例无关。
- 本项目是非官方作品，与原作者和出版社无关。

## 能做什么

| 你说 | 它产出 |
| --- | --- |
| 一个想法，比如"修伞少年其实是高手" | 从立项到发布的六个文件 |
| 已有剧本 | 分镜表和逐镜的 Seedance 2.0 提示词 |
| 只要配乐、标题、剪辑顺序 | 单独的一环 |
| "角色每换一个镜头就换一张脸" | 对照判断信号表给出改法 |
| "书里第 4 章讲什么" | 章节主题和页码，并说明本仓库不含正文 |

它不调用生成工具。产出是可以粘贴到豆包、即梦、Seedance、海绵音乐里直接用的提示词，和照着做的操作单。

## 安装

```
npx skills add kylin-feng/seedance-short-drama-director
```

或手动克隆到各 agent 通用的 skills 目录：

```
git clone https://github.com/kylin-feng/seedance-short-drama-director.git ~/.agents/skills/seedance-short-drama-director
```

ZCode、Codex、Copilot CLI、Amp 会读取 `~/.agents/skills/`。Claude Code 读取 `~/.claude/skills/`，把仓库克隆到那里，或建一个指向上面目录的链接。

## 使用

装好后直接说需求：

```
我想做个国风武侠漫剧，主角是个在江南雨巷修伞的少年，看着胆小其实身怀绝技。
第一集 60 秒左右，竖屏发抖音。帮我从头到尾出一套能直接用的方案。
```

```
剧本写好了，帮我拆分镜，再出每个镜头的 Seedance 提示词。
```

```
我的 AI 短剧每个镜头的脸都不一样，怎么办？
```

## 产出

每个项目一个文件夹，六个文件：

| 文件 | 内容 |
| --- | --- |
| `01-brief.md` | 立项单：类型、受众、平台、画幅、人物表、场景表、资产清单 |
| `02-script.md` | 剧本：五段结构、分场剧本、伏笔对照 |
| `03-storyboard.md` | 角色与场景的图片提示词、分镜关键帧、分镜表 |
| `04-prompts.md` | 逐镜的 Seedance 2.0 提示词，带素材清单和交付前自检 |
| `05-editing.md` | 配乐提示词、剪辑单、剪映操作顺序、导出参数 |
| `06-release.md` | 标题封面、平台与节奏、合规自检、复盘表 |

## 仓库结构

```
SKILL.md              流程、规则、索引
chapters/             9 章，对应原书 9 章，按需加载
references/
  seedance-prompt-guide.md   提示词规范
  camera-language.md         景别、运镜、光影、转场词库
  compliance-checklist.md    发布前合规自检
  book-map.md                原书目录与页码对照
patterns.md           17 个可复用的做法
cheatsheet.md         选择表、默认值、判断信号
glossary.md           术语
templates/            六个产出文件的模板
examples/             三个原创案例的完整制作包
docs/images/          封面和运行结果的截图
```

## 案例

三个案例对应三条真实请求，故事均为原创，按 skill 的流程和模板产出。

| 案例 | 请求 | 规模 | 对应流程 |
| --- | --- | --- | --- |
| [雨巷开伞人](examples/01-comic-drama/README.md) | 国风武侠漫剧，江南雨巷的修伞少年，60 秒竖屏 | 60 秒，14 个镜头 | 第 7 章 |
| [醉里挑灯·五十骑](examples/02-biography/README.md) | 辛弃疾传记微短剧，青年与晚年对照，90 秒以内 | 85 秒，17 个镜头 | 第 8 章 |
| [七点钟的糖](examples/03-live-action/README.md) | 都市职场治愈，加班文案与保洁阿姨，四段约两分钟 | 114 秒，25 个镜头 | 第 9 章 |

总览见 [examples/README.md](examples/README.md)。

## 运行结果

skill 写成后做了一次完整流程的测试：一个独立的 agent 会话只按 skill 的说明，处理一条"国风武侠漫剧"的请求，产出《雨巷开伞人》的整套制作包。运行记录如下。

[![一次完整流程的运行记录](docs/images/run-log.png)](docs/images/run-log.png)

图里的请求、步骤、文件行数、用时和令牌数取自本地的会话日志和运行元数据，画面是按这些数据渲染的，不是界面截图。会话最后汇报的 5 处没写清楚的地方，测试结束后已经修进 skill。

三个案例的产出节选，由案例文件原样渲染，点开可以看原图。

[![分镜表](docs/images/storyboard.png)](docs/images/storyboard.png)

《雨巷开伞人》的分镜表，对应第 3 步。

[![逐镜提示词](docs/images/prompts.png)](docs/images/prompts.png)

《醉里挑灯·五十骑》的逐镜提示词，对应第 4 步。

[![标题与合规自检](docs/images/release.png)](docs/images/release.png)

《七点钟的糖》的标题、封面和合规自检，对应第 6 步。

### 验证情况

- 完整流程测了一次，就是上面那次运行。另外用三种非完整流程的请求各测了一次：只给剧本要分镜和提示词、问换脸怎么办、问书里某一节的页码。四种请求的分流都正确。
- 测试暴露的问题已经修进 skill：指代素材的句式前后不一致，首帧图在模板里没有位置，语气和音乐都用括号，默认值表缺平台，问不到用户时没有默认做法，剪辑模板的片头占掉了钩子的 3 秒。
- 截图里是产出的文档，不是生成出来的视频。案例里的提示词没有经过实际生成的验证。

## 几条关键规则

- 角色资产先行：每个角色先出全身照，再图生图得到大头照，之后每个镜头都引用这两张图。
- 有固定角色的镜头用图生视频，先出关键帧。
- 一个镜头一种运镜、一个动作目标。提示词里不写精确秒数。
- 上传的每个素材都要用 @图片N 之类的写法引用，并说明用途。
- 想象中的"真人"是生成的虚构写实人物。真人分身只用本人或已授权的人。
- 发布时声明 AI 生成。

完整的规则在 [SKILL.md](SKILL.md) 和 [references/seedance-prompt-guide.md](references/seedance-prompt-guide.md)。

## 相关项目

- [dexhunter/seedance2-skill](https://github.com/dexhunter/seedance2-skill)：专做 Seedance 2.0 提示词撰写，和本仓库的提示词部分互补。
- [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill)：把书转换成 skill 的转换器。本仓库沿用了它的文件结构。

## 许可

本仓库的原创内容以 [MIT 许可](LICENSE)发布。原书的标题、目录和封面的权利归原作者和出版社，封面只用来说明本仓库依据的是哪本书。
