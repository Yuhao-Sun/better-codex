# better-codex

两项个人 Codex 技能，适合在多台电脑上使用。

| 调用方式 | 用途 |
| --- | --- |
| [$project-manager](skills/project-manager/SKILL.md) | 根据任务安排分工，协调并行工作，核验并汇总成果 |
| [$start-paper-research](skills/start-paper-research/SKILL.md) | 核查文献和数据，按需在本机运行实验，撰写与复核论文 |

## 在新电脑安装

先确认新电脑上的 Git 可以访问这个私有仓库。打开 Codex，粘贴下面一段话。

```text
请使用 $skill-installer 从 GitHub 仓库 Yuhao-Sun/better-codex 的 main 分支安装 skills/project-manager 和 skills/start-paper-research 两个技能。保留本机其他配置，若有同名技能先比较差异，不要直接覆盖。安装后检查两个技能及其附属文件是否完整。
```

如果只有浏览器能访问私有仓库，登录 GitHub 后[下载 ZIP](https://github.com/Yuhao-Sun/better-codex/archive/refs/heads/main.zip)，解压并把整个文件夹交给 Codex，请它将 `skills` 下的两个目录安装到当前用户的 Codex 技能目录。

## 验证安装

打开新对话，输入 `$` 搜索技能。可以分别试试以下两条消息。

- `$project-manager 帮我规划一个网站改版项目，列出分工和验收标准，先不要执行。`
- `$start-paper-research 请基于我提供的论文，找出最需要补证据的三处论断，先不要运行实验。`

技能显示名为 `@project manager` 和 `@start paper research`。直接用上面的 `$` 名称调用即可。若也想用带空格的快捷短语，可让 Codex 将以下两条规则合并到自己的全局 AGENTS.md，保留原有内容。

```markdown
- 消息以“@project manager”开头时，调用 project-manager 技能，按后续要求执行。
- 消息以“@start paper research”开头时，调用 start-paper-research 技能，按后续要求执行。
```

仓库只包含这两项技能和使用说明。模型配置、登录信息、实验数据与运行环境留在各自电脑上。仓库有更新时，在目标电脑让 Codex 比较版本并合并变化。
