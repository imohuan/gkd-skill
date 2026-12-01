# 规则字段参考

来源：`@gkd-kit/api` 0.9.3 的类型定义，以及 <https://gkd.li/guide/subscription>。字段名区分大小写。

## 顶层：订阅

一条订阅就是一个 JSON5 文件，规则可以放在本地订阅里，也可以放进远程订阅。

| 字段 | 说明 |
|---|---|
| `id` | 订阅标识，更新时新旧必须一致。负数 id 被应用内部占用 |
| `name` | 订阅名称 |
| `version` | 版本号，只有新版本号更大才更新 |
| `author` | 作者 |
| `updateUrl` | 定时拉取的完整订阅地址 |
| `checkUpdateUrl` | 只含 id/version 的小文件，用来省流量 |
| `supportUri` | 用户点“反馈”时打开的地址 |
| `apps` | 应用规则数组 |
| `globalGroups` | 全局规则组数组 |
| `categories` | 规则分类数组 |

## 应用规则

```json5
{
  id: 'com.example.app',   // 包名，必填
  name: '示例应用',         // 没装应用时的显示名
  groups: [ /* 规则组 */ ],
}
```

## 规则组

组是给人看的开关单位。用户会在列表里按组启停，所以一组的规则要干同一件事。

| 字段 | 说明 |
|---|---|
| `key` | 必填，组内唯一，设定后不要改（改了用户的启停记录会错位） |
| `name` | 必填，显示名，建议“分类-具体场景”，如 `开屏广告`、`全屏广告-会员活动弹窗` |
| `desc` | 描述，写清楚触发条件和行为 |
| `enable` | 默认是否启用，默认 true |
| `rules` | 规则数组。也可以直接写字符串或字符串数组，等价于只写 `matches` |
| `scopeKeys` | 允许引用其它组的 rule key（用于 `preKeys` 等跨组配合） |
| `activityIds` | 组级界面范围，规则可以继承 |
| `ignoreGlobalGroupMatch` | 不让某个全局组匹配本应用 |

组上也可以直接写下面“通用控制字段”，会作用到组内所有规则。

## 规则

| 字段 | 说明 |
|---|---|
| `key` | 组内唯一 |
| `name` | 规则名 |
| `matches` | 一个选择器或选择器数组。数组时**全部命中**才触发，点最后一个的结果 |
| `anyMatches` | 任一命中即可，但最终仍然点 `matches` 的结果；和 `matches` 一起用时，`anyMatches` 全不命中就停止 |
| `excludeMatches` | 任一命中就放弃本条 |
| `excludeAllMatches` | 全部命中才放弃本条 |
| `preKeys` | 要求同组某些 key 刚刚执行过，用来串多步流程（关弹窗 → 选原因 → 确认） |
| `position` | 自定义点击位置，见下 |
| `swipeArg` | 滑动参数，见下 |
| `action` | 动作，见下 |

### 动作 action

| 值 | 行为 |
|---|---|
| `click` | 默认。目标可点就点节点，不可点就点中心；节点点击没被应用接收时退回点中心 |
| `clickNode` | 只点节点。节点在屏幕外或被遮挡也能点 |
| `clickCenter` | 只点节点中心坐标。坐标不在屏幕内算未匹配；被别的控件盖住会点到上层 |
| `longClick` / `longClickNode` / `longClickCenter` | 长按版本，中心长按 400ms |
| `back` | 按返回 |
| `swipe` | 滑动，必须配 `swipeArg` |
| `none` | 只匹配不动作，可当“出现即停止”的标记 |

有 `position` 时 action 默认 `clickCenter`；有 `swipeArg` 时默认 `swipe`。

### 位置 position

坐标相对**目标节点**，不是屏幕。水平方向取 `left/right/x` 之一，垂直方向取 `top/bottom/y` 之一。

```json5
{ left: 'width/2', top: 'height/2' }        // 节点中心
{ right: 'width*0.135', top: 'width*0.085' } // 节点右上角附近
{ x: 'screenWidth/2', y: 'screenHeight/2' }  // 屏幕中心
```

表达式里能用 `left/top/right/bottom/width/height`，以及 `screenWidth/screenHeight/random`。`random` 在一次表达式里是同一个值。小窗或分屏下 `x/y` 相对整个屏幕，可能点到应用窗口外面。

### 滑动 swipeArg

```json5
swipeArg: {
  start: { x: 'screenWidth/2', y: 'screenHeight*0.75' },
  end:   { x: 'screenWidth/2', y: 'screenHeight*0.25' },
  duration: 250,   // 毫秒，线性移动
}
```

`end` 不写等于原地，可以用来做“长按指定时长”。竖屏想稳妥滑动，0.7 屏到 0.3 屏、200–400ms 是比较通用的范围；横屏用同样的比例写法，不要抄像素。

## 通用控制字段

应用规则的 rule 和 group、全局规则的 rule 和 group 都能用。

| 字段 | 默认 | 说明 |
|---|---|---|
| `actionCd` | 1000 | 两次动作的最小间隔（毫秒） |
| `actionDelay` | 无 | 找到节点后等这么久再执行，期间要能再次查到 |
| `matchDelay` | 无 | 规则被唤醒后先等一段时间再参与查询 |
| `matchTime` | 无 | 参与匹配的总时长，过后休眠。适合只在启动时出现的弹窗 |
| `actionMaximum` | 无 | 最多执行次数，到上限休眠 |
| `resetMatch` | `activity` | 何时重置上面的时间/次数：`activity` 界面刷新、`match` 从不匹配切到匹配、`app` 重进应用 |
| `actionCdKey` | 无 | 和指定 key 的规则共享冷却 |
| `actionMaximumKey` | 无 | 和指定 key 的规则共享次数 |
| `order` | 0 | 越小越先匹配 |
| `fastQuery` | false | 开启系统快速查找。选择器必须以 `[id=..]`/`[vid=..]`/`[text=..]` 开头才有效，返回顺序也可能变 |
| `matchRoot` | false | 每次从根节点开始匹配。节点变化慢、事件节点很小时需要 |
| `forcedTime` | 无 | 一段时间内主动查询屏幕，对付 Flutter/WebView 不发事件 |
| `priorityTime` | 无 | 这段时间内本规则优先匹配，可打断普通规则的匹配 |
| `priorityActionMaximum` | 1 | 优先执行几次后降为普通规则 |
| `snapshotUrls` | 无 | 对应快照，方便复查 |
| `excludeSnapshotUrls` | 无 | 明确不该匹配的快照 |
| `exampleUrls` | 无 | 手机上运行的动图/截图 |

## 应用规则的范围字段

| 字段 | 说明 |
|---|---|
| `activityIds` | 界面 ID 前缀匹配。不填或 `[]` 表示所有界面。以 `.` 开头时自动拼包名，如 `.MainActivity` |
| `excludeActivityIds` | 排除的界面，优先级高于 activityIds |
| `versionCode` | 版本代码匹配：`{ include: [], exclude: [], minimum, maximum }` |
| `versionName` | 版本名匹配：`{ include: [], exclude: [], pattern: '正则' }` |
| `versionCodes` / `versionNames` | 旧写法，已废弃 |
| `excludeVersionCodes` / `excludeVersionNames` | 旧写法，已废弃 |

## 全局规则

全局组不需要 `activityIds`，靠下面这些字段决定在哪些应用生效。

| 字段 | 默认 | 说明 |
|---|---|---|
| `matchAnyApp` | true | true 匹配所有应用；false 只匹配 `apps` 里的 |
| `matchLauncher` | false | 是否匹配桌面 |
| `matchSystemApp` | false | 是否匹配系统应用 |
| `apps` | 无 | 应用白/黑名单：`[{ id: '包名', enable: false }]` |
| `disableIfAppGroupMatch` | 无 | 应用里已有同名开头的规则组时，本全局组不生效 |

全局规则默认不匹配桌面和系统应用，写“开屏广告”这类全局规则时注意这点。

## 分类

```json5
{ key: 0, name: '开屏广告', enable: null }
```

分类按名称前缀把应用规则组收进来：名字以 `开屏广告` 开头的组都会归到这个分类。`enable: null` 跟随组自身默认值，true/false 强制全开或全关。分类不影响全局组。

## 本地输入位置

| 想加什么 | GKD 里的位置 |
|---|---|
| 整个应用规则 | 首页 → 订阅 → 本地订阅 → 应用规则 |
| 单个规则组 | 本地订阅 → 应用规则 → 选应用 |
| 禁用某些界面 | 规则组右侧三个点 → 编辑禁用 |
| 全局规则 | 本地订阅 → 全局规则 |
| 规则分类 | 本地订阅 → 规则类别 |

## 最小可用模板

```json5
{
  key: 1,
  name: '开屏广告',
  desc: '启动页出现“跳过”时点掉，最多一次',
  activityIds: ['com.example.app.SplashActivity'],
  actionCd: 1000,
  actionDelay: 300,
  actionMaximum: 1,
  matchTime: 10000,
  rules: [
    {
      key: 0,
      fastQuery: true,
      matches: '[text*="跳过"][text.length<10][visibleToUser=true]',
    },
  ],
  snapshotUrls: ['https://i.gkd.li/i/12345678'],
}
```

## 写字段时容易踩的坑

- `activityIds` 是**前缀**匹配。写短了会误伤同应用其它界面，写全最安全。
- `fastQuery` 只对特定开头格式生效；用了 `matches` 数组或 `||` 混合条件时，可能整条都退化成慢查询。
- `actionMaximum` 和 `matchTime` 到达后规则会休眠，靠 `resetMatch` 唤醒。开屏广告不去重置，很容易“第一次灵，第二次不灵”。
- `actionDelay` 期间节点消失就不执行。动画很快的界面别把延迟设太大。
- 同一组里的多个 rule 会平行匹配，谁先命中谁执行；需要顺序就用 `preKeys`。



