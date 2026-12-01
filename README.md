# gkd skill

[![skills.sh](https://skills.sh/b/imohuan/gkd-skill)](https://skills.sh/imohuan/gkd-skill)

给 Android 应用 **GKD** 写点击、滑动规则的 Agent 技能。

[GKD](https://gkd.li) 会根据屏幕上的控件树，在指定界面里帮你点一下、往上滑一下，用来跳过开屏广告、关闭弹窗、翻短剧。这个技能把"在哪看、看什么、做什么"这三步变成可验证的流程：手机开快照和 HTTP 服务，电脑用 [i.gkd.li](https://i.gkd.li/device) 审查工具选节点、写选择器、跑静态诊断，最后交付可直接粘贴的 JSON5 规则和快照链接。

## 安装

```bash
npx skills add imohuan/gkd-skill
```

只装到 Codex：

```bash
npx skills add imohuan/gkd-skill --skill gkd -a codex -y
```

## 需要准备什么

- 一台装了 GKD 的 Android 手机，和电脑连同一个 Wi-Fi。
- 手机 GKD 里打开 **设置 → 高级设置 → HTTP 服务** 和 **悬浮窗服务**。
- 电脑上有能连上的 Chrome（技能通过浏览器控制审查网页）。

## 技能里有什么

| 文件 | 内容 |
| --- | --- |
| `SKILL.md` | 完整流程：开快照、选节点、写选择器、包规则外壳、静态诊断、真机验证 |
| `references/rule-fields.md` | 规则字段全表 |
| `references/selector.md` | 选择器语法、操作符、属性方法 |
| `references/web-tool.md` | 审查页每个面板和按钮的位置与行为 |

技能里带了一个真实例子：横屏短剧页的"上滑继续观看"按钮没有文字，只能从旁边的"广告"节点走关系找到它。这类"网上抄来的规则不生效"的情况，文档里给了可复用的排查顺序。

## 已知边界

网页审查工具只能验证选择器命中和 `activityIds`。保存格式、冷却时间、动作是否真的执行，必须在手机上开日志确认。技能里写清了哪些必须在真机做，避免把"网页诊断通过"误当成"规则可用"。

## 许可

MIT
