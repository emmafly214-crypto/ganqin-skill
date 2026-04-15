# ganqin-invitation

新产品发布邀请函 + LOGO 提示词生成器。一个面向 **豆包 / 即梦** 工具链的 Claude Code Skill，输入产品信息和 DNA 选型，输出：

- 精炼中文提示词（LOGO + 邀请函主视觉）
- 双版输出（不带文字版 / 带文字版）
- 可跨任务复用的 LOGO 方案（供主视觉 / 视频等后续物料用参考图模式复用）
- 基于生成结果的迭代优化清单

## 核心理念

- **80% 负空间** + 单一焦点 + 2-4 词主 slogan
- **LOGO 双版生成**：纯符号版（无文字）+ 带品牌名版，确保跨物料可复用
- **禁忌词清单**：基于 Apple 25 年 40+ 条 slogan 研究提炼，零感叹号、克制感优先
- **DNA 三选一**：A 科技 / B 国潮 / C 温暖

## 安装使用

Clone 到 Claude Code 的 skills 目录：

```bash
# macOS / Linux
git clone https://github.com/emmafly214-crypto/ganqin-skill.git ~/.claude/skills/ganqin-invitation

# Windows (Git Bash)
git clone https://github.com/emmafly214-crypto/ganqin-skill.git ~/.claude/skills/ganqin-invitation
```

然后在 Claude Code 里直接说：

```
ganqin 邀请函，产品是 [你的产品]，DNA 选 [A/B/C]
```

Claude 会自动加载 skill 并输出完整提示词包。

## 文件结构

```
ganqin-invitation/
├── SKILL.md                    # Skill 主入口（方法论 + 提示词模板）
├── README.md                   # 本文件
└── references/
    └── research/               # 方法论研究材料（6 份）
        ├── 01-writings.md      # 原著来源（28 条）
        ├── 02-conversations.md # 研究对象访谈
        ├── 03-expression-dna.md # Apple slogan 分类 + 禁忌词
        ├── 04-external-views.md # 批判与反驳 + 神经科学证据
        ├── 05-decisions.md     # 品牌决策案例
        └── 06-timeline.md      # 精确日期时间线
```

## 适用场景

- 新品发布会邀请函设计
- 品牌 LOGO 提示词生成
- 跨物料视觉一致性（邀请函 → 主视觉 → 发布视频）
- 发布会文案 slogan 与说明文档骨架

## 工具链要求

- **静态海报 / 邀请函**：即梦 4.0+ / Seedream 4.5+
- **文案与说明文档**：豆包大模型 1.6+
- 其他 AI 绘图工具（MJ/SD/DALL-E）可用，但需调整 prompt 参数

## 许可

MIT License

## 贡献

欢迎提 Issue 或 PR。如果你在使用中发现：
- 新的 Apple slogan 禁忌词
- 更好的 DNA 分类模板
- 新的工具链组合

都可以提出来一起迭代。
