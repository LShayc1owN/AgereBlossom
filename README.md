# AgereBlossom

AgereBlossom 是 Agere **Research-Lab Editorial**（研究实验室编辑风格）中的动态视觉设计 Skill。它用色彩、图像和动效把界面的变化与实际操作联系起来，让用户看清当前状态、刚发生的变化和接下来能做什么。

## 设计立场

> 设计其实最需要的不是约束，而是约束之前的考虑，应该引导模型往哪个方向去想。

AgereBlossom 会先让模型理解用户看到了什么状态变化、什么信息必须稳定、什么属性最适合表达变化，以及用户下一步要做什么，再决定颜色、几何形状、裁切和动效。规则帮助模型思考，状态语义决定最终的表达。

## 适用场景

- **界面视觉语言** — 为主题、强调色、渐变、图像和形状分配明确的用途。
- **组件与交互** — 设计悬停、键盘焦点、按压、加载、成功和错误等状态的反馈。
- **页面与媒体过渡** — 用共享的形状、位置或色彩维持上下文，并为减少动态效果提供静态呈现。

## 安装与使用

AgereBlossom 遵循 [Agent Skills 规范](https://agentskills.io/specification)。在要使用它的项目目录运行下面的命令。`-a` 后可以填写一个或多个 Agent ID，完整的目录对照见 [AgereSkills 安装指南](https://github.com/LShayc1owN/AgereSkills#安装)。

```sh
npx skills add LShayc1owN/AgereBlossom --skill agere-blossom -a cursor -a claude-code -a codex
```

安装到用户目录时加入 `-g`。通过 Git 共享项目时加入 `--copy`，将文件复制到客户端目录。

```sh
npx skills add LShayc1owN/AgereBlossom --skill agere-blossom -g -a cursor -a claude-code -a codex
```

手动安装时，把完整的 `agere-blossom` 文件夹复制到客户端对应的目录，保留 `SKILL.md`、`references/`、`agents/` 和 `LICENSE`。

| Agent | Agent ID | 项目内技能目录 | 用户级技能目录 |
| --- | --- | --- | --- |
| [Cursor](https://cursor.com/docs/context/skills) | `cursor` | `.cursor/skills/` | `~/.cursor/skills/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `claude-code` | `.claude/skills/` | `~/.claude/skills/` |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `codex` | `.agents/skills/` | `~/.agents/skills/` |
| [GitHub Copilot / VS Code](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) | `github-copilot` | `.github/skills/` | `~/.copilot/skills/` |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `gemini-cli` | `.gemini/skills/` | `~/.gemini/skills/` |
| [OpenCode](https://opencode.ai/docs/skills/) | `opencode` | `.opencode/skills/` | `~/.config/opencode/skills/` |
| [Cline](https://docs.cline.bot/customization/skills) | `cline` | `.cline/skills/` | `~/.cline/skills/` |

安装后刷新客户端的 Skills 列表，或新开一个会话。可以运行 `npx skills ls -a cursor -a claude-code -a codex` 检查安装结果。在 Codex 中输入 `$agere-blossom`，在 Claude Code 中输入 `/agere-blossom`。

```text
用 AgereBlossom 设计这个上传面板的待上传、上传中、成功和失败状态。动效跟随实际进度，并提供减少动态效果时的静态版本。
```

同时处理构图与交互时，用 Boom 定好页面层级、网格和阅读顺序，再让 Blossom 在这个布局里呈现色彩变化、状态转换和操作反馈。 [AgereBoom](https://github.com/LShayc1owN/AgereBoom)

### 更新

通过 Skills CLI 从 GitHub 安装后，按安装范围执行更新。项目级命令在原项目目录运行。需要先查看是否有新版时，把 `update` 换成 `check`。 [Skills CLI 更新文档](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-update)

```sh
# 项目级安装
npx skills update -p agere-blossom

# 用户级安装
npx skills update -g agere-blossom
```

手动安装时，重新下载仓库源码，用新的完整 `agere-blossom` 目录替换原目录。从本地路径用 CLI 安装时，先更新该路径下的源码，再运行原来的 `skills add` 命令。更新后如果会话仍在使用旧内容，重新开启会话。

## 风格来源

Research-Lab Editorial 是 Agere 为这套风格取的名字。研究笔记以早期 AI 研究机构的公开网页和设计案例为学习材料，早期 OpenAI 公开网页是其中一组样本。Blossom 从这些材料中提炼主题色、几何变化和媒体过渡的用法，再用项目自身的配色和视觉素材表达实际的界面状态。 [Research-Lab Editorial 视觉档案研究](references/research-lab-editorial-study.md)

## 参考

- [Skill 完整说明](SKILL.md)
- [不同页面类型的动效用法](references/mode-motion.md)
- [界面状态与反馈矩阵](references/visual-state-matrix.md)
- [相邻学习样本研究](references/adjacent-reference-study.md)
- [Google 研究网站细节研究](references/google-research-detail-study.md)
- [字体选择与字体设计研究](references/typography-study.md)
- [Agere 官方 Skills 列表](https://github.com/LShayc1owN/AgereSkills)

## 参考来源

本仓库的研究笔记显式使用过以下网站和公开资料。它们用于提炼主题色、媒体处理、视觉状态、交互反馈、响应式行为和设计系统判断。使用本 Skill 时应采用项目自身的品牌标识、配色和视觉素材。

- [Vox Media relaunch notes](https://medium.com/vox-media-product-team/if-were-going-to-relaunch-the-verge-we-might-as-well-reinvent-the-whole-media-stack-d523ace2c3b1)
- [The Verge relaunch announcement](https://hesam.pages.dev/2022/9/13/23349876/the-verge-website-redesign-new-newsfeed-blogs-logo)
- [Vox design-system case study](https://allypalanzi.com/work/verge.html)
- [WIRED site redesign notes](https://www.wired.com/2015/03/our-new-site/)
- [WIRED type project](https://www.abbrprojects.com/projects/wired)
- [WIRED editorial design notes](https://www.wired.com/story/why-wiredcom-looks-different-today/)
- [Pentagram MIT Technology Review identity and editorial design](https://www.pentagram.com/work/mit-technology-review?rel=discipline&rel-id=1)
- [MIT Technology Review homepage redesign case study](https://delaney.design/mit-tech-review/)
- [Vercel Web Interface Guidelines](https://vercel.com/design/guidelines)
- [Figma design-system material](https://static.figma.com/uploads/b45ca996363483a82c3ab9ef6e3bcf072ade549c#page=1)
- [Google Research](https://research.google/)
- [Google Research research areas](https://www.research.google/research-areas/)
- [Google Research measured layout study](https://www.designmdpro.app/websites/google-research)
- [Google DeepMind research](https://deepmind.google/research/)
- [Google DeepMind publications](https://deepmind.google/research/publications/)
- [Google DeepMind projects](https://deepmind.google/research/projects/)
- [Google Design](https://design.google/about)
- [Google Research brand event case study](https://jjmdjr.com/google-research-brandevent/)
- [OpenAI 2022 homepage archive](https://web.archive.org/web/20220914190303/https://openai.com/)
- [OpenAI brand guidelines PDF](https://archive.area17.com/directory/2023_openai/36_brand-guidelines-OLD-2022.pdf)
- [OpenAI brand-guidelines deck summary](https://pano.vasa.works/item/slide-decks/openai-brand-guidelines)
- [OpenAI June 2023 homepage archive](https://web.archive.org/web/20230615185155id_/https://openai.com/)
- [2022 ChatGPT announcement design retrospective](https://static1.squarespace.com/static/650b6c745cc1f834355aa0bb/t/6532d5ba15425c49be0d6d47/1697830371176/Stop%2Bthe%2BPresses%2B-%2BWhat%2Bis%2BYour%2BAI%2BStrategy%2B%28Steve%2BMetcalf%2C%2BIMAGINE%2BAI%2BLIVE%29%2BPrinted.pdf#page=5)
- [OpenAI 2022 news index](https://openai.com/news/?tags=2022)
- [OpenAI January 2020 homepage archive](https://web.archive.org/web/20200102111537/https://openai.com/)
- [OpenAI January 2020 Resources archive](https://web.archive.org/web/20200102130504/https://openai.com/resources/)
- [OpenAI January 2020 About archive](https://web.archive.org/web/20200111090737/https://openai.com/about/)
- [DALL·E 2 product page archive](https://web.archive.org/web/20220914155501/https://openai.com/dall-e-2/)
- [Area Technology AI identity exploration](https://www.area.tech/openai)
- [Play Studio OpenAI DevDay design system](https://play.studio/work/open-ai-dev)

## 许可

本仓库的原创内容采用 [MIT License](LICENSE)。研究笔记引用的外部资料在各自文档中标明出处。
