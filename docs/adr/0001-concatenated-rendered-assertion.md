# ADR 0001：拼接句以登记的界面定稿逐字校验

- 状态：采用

## 决定

`data/rules.json` 的每个 `concatenated` 组必须登记 `rendered`（界面最终显示的一句话）。`reviewConcatenated` 把各段译文与运行时插入位拼成实际整句，与 `rendered` 比较；比较前只折叠占位符、实体写法与不换行空格，不折叠普通空格。

不一致以 `concat-rendered` 报 error；定稿明确不带标点却补了句末标点报 `concat-punct`；显式 `requireSeparator` 的组两段汉字直接相邻报 `concat-join`。缺译的段由 missing 规则处理，不重复报拼接错误。

## 理由

只检查空格形态无法证明界面读起来就是定稿措辞。把「最终那句话」写进规则并由机器逐字校验，文案改写时才不会悄悄漂移。
