# AgereBlossom

AgereBlossom 是 Agere **Research-Lab Editorial**（研究实验室编辑风格）中的动态视觉设计 Skill。它用色彩、图像和动效把界面的变化与实际操作联系起来，让用户看清当前状态、刚发生的变化和接下来能做什么。

## 适用场景

- **界面视觉语言** — 为主题、强调色、渐变、图像和形状分配明确的用途。
- **组件与交互** — 设计悬停、键盘焦点、按压、加载、成功和错误等状态的反馈。
- **页面与媒体过渡** — 用共享的形状、位置或色彩维持上下文，并为减少动态效果提供静态呈现。

## 安装与使用

将仓库内容放到项目的 `.agents/skills/agere-blossom/`，或放到 `~/.agents/skills/agere-blossom/` 供本机各项目使用。目录应直接包含 `SKILL.md`，并保留 `references/` 和 `agents/`。在 Codex 中输入 `$agere-blossom` 调用。 [Codex Skills 文档](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

```text
用 $agere-blossom 设计这个上传面板的待上传、上传中、成功和失败状态。动效跟随实际进度，并提供减少动态效果时的静态版本。
```

同时处理构图与交互时，用 Boom 定好页面层级、网格和阅读顺序，再让 Blossom 在这个布局里呈现色彩变化、状态转换和操作反馈。 [AgereBoom](https://github.com/LShayc1owN/AgereBoom)

## 风格来源

Research-Lab Editorial 是 Agere 为这套风格取的名字。研究笔记以早期 AI 研究机构的公开网页和设计案例为学习材料，早期 OpenAI 公开网页是其中一组样本。Blossom 从这些材料中提炼主题色、几何变化和媒体过渡的用法，再用项目自身的配色和视觉素材表达实际的界面状态。 [Research-Lab Editorial 视觉档案研究](references/research-lab-editorial-study.md)

## 参考

- [Skill 完整说明](SKILL.md)
- [不同页面类型的动效用法](references/mode-motion.md)
- [界面状态与反馈矩阵](references/visual-state-matrix.md)
- [Agere 官方 Skills 列表](https://github.com/LShayc1owN/AgereSkills)

## 许可

本仓库的原创内容采用 [MIT License](LICENSE)。研究笔记引用的外部资料在各自文档中标明出处。
