# ADR 0006：动态计数输出对 schema 开放

- 状态：采用

## 决定

工具输出中的 `reviewCounts` 与 `ciCounts` 声明为对象且 `additionalProperties: true`，只要求 `total` 为整数；各错误码计数作为额外动态键返回。其他工具输出继续使用 `additionalProperties: false` 的严格结构。

## 理由

规则检测会产生任意错误码计数，固定字段无法覆盖。若严格关闭，DSH 会拒收整次工具结果；只对动态计数字段开放，可兼顾兼容与约束。
