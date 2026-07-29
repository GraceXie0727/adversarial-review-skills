# grace-no-yesman：不让 AI 顺着你

这个 skill 专治 AI 的"讨好型人格"。把方案发给它，它不鼓掌，只挑逻辑漏洞，最后给一个干脆的结论：**可推进 / 得先改这几处 / 建议推翻重来**。

## 它怎么挑毛病

| 怎么查 | 查什么 | 来自 |
|---|---|---|
| 证伪 | 问"什么情况下算失败"——说不出就是信念不是方案 | 波普尔 |
| 拆因果 | 看"主张→依据→推理"这条链，哪一环断了 | 图尔敏 |
| 追问 | 连环问"为什么"，逼出没说出口的默认假设 | 苏格拉底 |
| 反过来想 | 如果想让这个方案失败，最先从哪下手 | 芒格 |
| 查谬误 | 以偏概全、虚假两难、幸存者偏差、循环论证…… | 经典谬误清单 |

---

## 安装

前提：你在用 [Claude Code](https://claude.com/claude-code) 或其他支持 Agent Skills 的工具。

### 方式一：一行命令安装（推荐）

```
npx skills add https://github.com/GraceXie0727/grace-no-yesman --skill grace-no-yesman
```

### 方式二：把下面这段话直接发给 AI

> 帮我安装 `grace-no-yesman` 这个 Claude Code skill。请：
> 1. 确保 `~/.claude/skills/` 目录存在（不存在就创建）
> 2. 执行 `git clone https://github.com/GraceXie0727/grace-no-yesman.git` 到临时目录
> 3. 把临时目录里的 `grace-no-yesman/` 文件夹复制到 `~/.claude/skills/`
> 4. 验证：`ls ~/.claude/skills/grace-no-yesman/` 应该能看到 `SKILL.md`
> 5. 告诉我装好了，之后我说"审审这个方案"就会触发它

把这段复制粘贴给 Claude Code / Cursor / 任何有 shell 权限的 AI Agent，它会自动装好。

### 方式三：手动

点本页右上角绿色的「Code」按钮 →「Download ZIP」，解压后把 `grace-no-yesman` 文件夹（里面有 `SKILL.md`）复制到 `~/.claude/skills/`（Windows 是 `C:\Users\你的用户名\.claude\skills\`），重启 Claude Code。

装完后目录长这样：

```
~/.claude/skills/
└── grace-no-yesman/
    └── SKILL.md
```

## 使用

把方案发给 Claude Code，说「审审这个方案」或 `/grace-no-yesman`。

```
这是我们下季度的增长方案，审审有没有逻辑漏洞
```

```
我在考虑转行，这是我的分析和计划，给我些建议
```

```
AI 刚给我出了个方案，帮我看看逻辑上有没有问题
```

## 致谢

- 批评者这个角色最初的灵感来自 [Greg Isenberg (@gregisenberg)](https://x.com/gregisenberg) 关于 Builder vs Critic 对打模式的推文
- 逻辑审查方法致敬苏格拉底、波普尔、图尔敏、芒格，以及经典逻辑谬误清单

## 授权

[CC BY-NC 4.0](LICENSE) © 2026 [Grace](https://github.com/GraceXie0727)

可免费使用、修改、分享，须保留署名；不可商用（放进付费产品或课程出售）。有商业需求请联系作者取得授权。

---

作者：Grace（[X @Gracexie0727](https://x.com/Gracexie0727)），有问题欢迎提 [Issue](../../issues)~
