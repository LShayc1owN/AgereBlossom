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

在目标项目目录运行。下方以 Cursor 为例，使用 Claude Code 时指定 `--agent claude-code`，使用 Codex 时指定 `--agent codex`。 [Skills CLI 文档](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)

```bash
npx skills add LShayc1owN/AgereBlossom --skill agere-blossom --agent cursor
```

手动安装时，将 Skill 文件放到客户端的发现目录下，保留 `SKILL.md`、`references/` 和 `agents/`。例如 Cursor 使用项目的 `.cursor/skills/agere-blossom/`，Claude Code 使用 `.claude/skills/agere-blossom/`，Codex 使用 `.agents/skills/agere-blossom/`。其他客户端及用户级目录见 [AgereSkills 安装指南](https://github.com/LShayc1owN/AgereSkills#安装)。

在 Codex 中用 `$agere-blossom`，在 Claude Code 中用 `/agere-blossom`。其他客户端可以从技能列表选择，或在提示词里明确指定技能名称。

```text
用 AgereBlossom 设计这个上传面板的待上传、上传中、成功和失败状态。动效跟随实际进度，并提供减少动态效果时的静态版本。
```

同时处理构图与交互时，用 Boom 定好页面层级、网格和阅读顺序，再让 Blossom 在这个布局里呈现色彩变化、状态转换和操作反馈。 [AgereBoom](https://github.com/LShayc1owN/AgereBoom)

## 风格来源

Research-Lab Editorial 是 Agere 为这套风格取的名字。研究笔记以早期 AI 研究机构的公开网页和设计案例为学习材料，早期 OpenAI 公开网页是其中一组样本。Blossom 从这些材料中提炼主题色、几何变化和媒体过渡的用法，再用项目自身的配色和视觉素材表达实际的界面状态。 [Research-Lab Editorial 视觉档案研究](references/research-lab-editorial-study.md)

## 参考

- [Skill 完整说明](SKILL.md)
- [不同页面类型的动效用法](references/mode-motion.md)
- [界面状态与反馈矩阵](references/visual-state-matrix.md)
- [相邻学习样本研究](references/adjacent-reference-study.md)
- [Google 研究网站细节研究](references/google-research-detail-study.md)
- [Agere 官方 Skills 列表](https://github.com/LShayc1owN/AgereSkills)

## 许可

本仓库的原创内容采用 [MIT License](LICENSE)。研究笔记引用的外部资料在各自文档中标明出处。
