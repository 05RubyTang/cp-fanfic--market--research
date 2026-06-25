# fanfic-market-research

> 同人文市场调研 Skill —— 输入 CP 名，自动从 AO3、微博、豆瓣、抖音等多平台检索同人生态数据，输出一份结构化的市场情报报告。

适用于同人创作者动笔前的市场调研、CP 热度分析、同人圈生态研究。

## ✨ 功能概览

- **CP 身份识别**：自动确认 CP 涉及的角色、所属 IP，以及别名/变体写法
- **AO3 数据抓取**：作品总数、Kudos / Hits / Comments、高频 Additional Tags、Warning 与 Rating 分布
- **多平台社区补充**：微博、豆瓣、抖音、Lofter、小红书的推荐合集、梗、人设、糖刀、雷点
- **结构化报告输出**：自动生成 Markdown 报告，包含 Top 高热度作品直达链接与给创作者的建议

## 📂 目录结构

```
fanfic-market-research/
├── SKILL.md                       # Skill 主入口，定义触发词、流程、报告模板
├── references/
│   └── ao3-search.md              # AO3 搜索 / URL 构建参考资料
└── dist/
    └── fanfic-market-research.skill   # 打包好的 Skill 文件
```

## 🚀 使用方式

### 方式一：以 Skill 文件直接安装

把 [`dist/fanfic-market-research.skill`](dist/fanfic-market-research.skill) 文件导入到支持 Skill 的客户端（如 Claude Desktop / 兼容 Skill 协议的工具）。

### 方式二：在 Claude Code / Cursor 中作为本地 Skill 使用

将整个 `fanfic-market-research/` 目录放进你的 skills 工作区，Agent 会自动读取 [`SKILL.md`](SKILL.md) 中声明的触发词与流程。

## 🔑 触发词示例

- 「同人文调研」
- 「调研一下 XX CP」
- 「XX CP 的同人文市场」
- 「帮我调研橹穆」
- 「AO3 调研」
- 「同人文市场分析」
- 「同人圈调研」

## 📊 报告输出

调研报告默认保存到：

```
同人文调研/{YYYY-MM-DD}-{CP名}市场情报.md
```

报告包含以下章节：

1. 📊 总览
2. 🔥 圈内流行梗 & 高频 Tropes
3. 💕 糖点 & 🔪 刀点
4. 🎭 名场面盘点
5. ✍️ 文风 & 写作要求
6. 🚫 雷区警示
7. 🏆 Top 高热度作品（含直达链接）
8. 💡 给创作者的建议
9. 📌 调研技术备注

## ⚙️ 数据源与限制

| 平台 | 访问方式 | 可获取数据 | 限制 |
|------|---------|------------|------|
| AO3 | `web_fetch` 直抓 | 作品列表 / tag / summary / stats | 免登录可抓 |
| 微博超话 | `web_search` 摘要 | 推荐合集 / 讨论 | 仅搜索摘要 |
| 豆瓣 | `web_search` 摘要 | 必吃榜 / 书评 | 页面有验证码 |
| 抖音 | `web_search` 摘要 | 推文视频 / 标题 | 仅搜索摘要 |
| Lofter | `web_search` 摘要 | 部分标题 | tag 页需登录 |
| 小红书 | `web_search` | 讨论帖 | 仅搜索摘要 |

详细的 AO3 URL 构建规则、频率控制、链接规范见 [`SKILL.md`](SKILL.md)。

## 📝 License

MIT
