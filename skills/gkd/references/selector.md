# 选择器参考

整理自 <https://gkd.li/guide/selector>、<https://gkd.li/guide/node>、<https://gkd.li/guide/example>、<https://gkd.li/guide/optimize>。

## 整体结构

选择器由属性和关系交替组成，开头结尾都是属性选择器：

```text
属性 关系 属性 [关系 属性 ...]
```

属性和关系之间**必须有空格**。`A>B` 非法，必须写成 `A > B`。

```text
@TextView[a=1][b^='2'][c*='a'||d.length>7&&e=false][!(f=true)]
```

- `@` 标记最终要选的节点；不写时取最后一个属性选择器。
- `TextView` 等价 `[name='TextView'||name$='.TextView']`，`*` 匹配任意类型。
- 相邻的方括号是“且”：`[a=1][b=1]` 等于 `[a=1&&b=1]`。
- 表达式里 `&&` 比 `||` 优先。
- 取反必须带括号：`!(...)`，`!!()` 非法。

## 属性

| 属性 | 类型 | 说明 |
|---|---|---|
| `id` | string | 完整资源 id |
| `vid` | string | 资源 id 的短名 |
| `name` | string | 类名，如 `android.view.ViewGroup` |
| `text` | string | 文本 |
| `desc` | string | 无障碍描述 |
| `clickable/focusable/checkable/checked/editable/longClickable` | boolean | 交互状态 |
| `visibleToUser` | boolean | 用户是否真的看得到 |
| `left/top/right/bottom` | int | 相对屏幕的坐标 |
| `width/height` | int | 尺寸 |
| `childCount` | int | 子节点数 |
| `index` | int | 在父节点里的序号，从 0 开始 |
| `depth` | int | 层级，根为 0 |
| `parent` | node | 父节点 |
| `_id/_pid` | int | **只在网页快照里存在**，真机不可用 |

## 操作符

| 写法 | 含义 | 适用类型 |
|---|---|---|
| `=` / `!=` | 等于 / 不等于 | 全部 |
| `>` `>=` `<` `<=` | 大小比较 | int |
| `^=` / `!^=` | 开头是 / 不是 | string |
| `*=` / `!*=` | 包含 / 不包含 | string |
| `$=` / `!$=` | 结尾是 / 不是 | string |
| `~=` / `!~=` | 正则匹配 / 不匹配 | string，右侧必须是字面量 |

除 `=`/`!=` 外，左值为 null 时结果为 false。所以 `[a!$='x']` 在 `a=null` 时不会命中，想兼容隐藏控件用 `!(a$='x')`。

## 关系

| 符号 | 含义 | 例子 |
|---|---|---|
| `>` | 右侧的祖先 | `FrameLayout > TextView` |
| `<` | 左侧的父节点 | `TextView < FrameLayout` |
| `+` | 左侧是右侧前面的兄弟 | `A + B` |
| `-` | 左侧是右侧后面的兄弟 | `A - B` |
| `<<` | 左侧是右侧的子孙，按深度优先 | `@[text="直播"] <<n [vid="bar"]` |
| `->` | 回到查询过程中前一个节点再查 | 少见，复杂组合时用 |

数字可加距离：`A >2 B`（隔两层的祖先）、`A +2 B`、`A <<3 B`。也支持 `(1,3,5)` 和 `(2n)` 这种元组写法。

## 常用组合

```text
// 有文字的跳过按钮
[text*="跳过"][visibleToUser=true]

// 名字叫“关闭”的图标
[desc="关闭"][clickable=true]

// 目标没文字：从旁边的标签往左找
[desc="广告"] < [childCount=2] - [visibleToUser=true][width>100]

// 从父节点往下找最后一个子节点
ViewGroup[vid="title"] > @TextView[index=parent.childCount.minus(1)]

// 多个候选，任一命中即可
(TextView[text="跳过"]) || (ImageView[desc="关闭"])

// 大范围兜底，但要求短文本、可见
[text*="跳过"][text.length<10][visibleToUser=true]

// 排除某个区域
[text="关闭"][visibleToUser=true] && !([parent.name="android.widget.RecyclerView"])
```

最后一条只是写法示意：`&&` 两侧的选择器都要能各自成立，排查时先单独试每一边。

## 属性方法

属性不是字段时当成方法调用，常见的有：

| 写法 | 作用 |
|---|---|
| `[index=parent.childCount.minus(1)]` | 最后一个子节点 |
| `[getChild(0).vid="icon"]` | 第 0 个子节点满足条件 |
| `[text.length>3]` | 文本长度 |
| `[text.substring(1)="跳过"]` | 截取 |
| `[name$=".TextView"]` | 类名后缀 |
| `[right < getPrev(1).width.div(2)]` | 用右侧节点拿屏幕宽度做判断 |

`context` 上的 `prev`/`getPrev(n)` 能拿到右侧已查到的节点，`current` 是当前节点。用它们可以把屏幕宽高带进左侧条件。

## 快速查询 fastQuery

想用 `fastQuery`，选择器末端的**第一个条件**必须是这几种：

```text
[id='x']  [vid='x']  [text='x']  [text^='x']  [text*='x']  [text$='x']
```

或者用 `||` 连起来的同格式组合。`[childCount=2][id='x']` 不算，顺序要换过来。

- ``||`` 分支里只要有一条不带快速条件，整个全局快查就关掉。
- ``&&`` 分支里任意一条带快速条件就能用。
- 外层套了 `!(...)` 会取消内部的快查。
- 中间节点后面接 `<<n` 时可以局部快查，如 `A[id='x'] <<n B`。
- 开 `fastQuery` 后返回顺序不保证和深度优先一致。要严格顺序就别开。

## 从根节点查更快的写法

- `[parent=null] >n TextView` 这类写法让引擎直接取根节点，少走很多层。
- 一般 `A > B` 等价于 `A > @B <<n [parent=null]`，但后者少做无效遍历。
- `TextView <<n [parent=null]` 虽然只判断一次，但内部仍要遍历，不如写成 `[parent=null] >n TextView`。

## 验证选择器的顺序

1. 在审查页的选择器框里只贴选择器，按 Enter，看“N 个节点”。
2. 命中 0 个：把条件一条条删，找出哪条不成立。常见是 `text` 实际是 `desc`，或大小写、空格不同。
3. 命中多个：加 `index`、`width`、`height`、`visibleToUser`、父节点范围。
4. 命中 1 个但不确定是不是对的：看属性表的 `left/top/right/bottom` 和画面位置对不对得上。
5. 换到 `?state=` 别的链接再试一次，确认不是快照状态限制了范围。

## 转义

选择器写在 JSON5 字符串里，引号要转义。正则里的 `\d` 在 GKD 字符串中会被再转义一次，网页里直接输入会提示非法，写成 `\\d` 或改用不用正则的写法。

反例：`[text~="\d+"]`；写法：`[text~="\\d+"]`。能在不用正则时就不用，`text*=` 够用了。



