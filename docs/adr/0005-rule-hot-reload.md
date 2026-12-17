# ADR 0005：规则文件按 mtime 热加载

- 状态：采用

## 决定

`lib/resources.js` 按文件 `mtimeMs` 缓存读取结果；`lib/rules.js` 不再叠加模块级缓存。`data/rules.json` 或 `data/glossary.json` 被修改后，下一次调用立即读取新内容。

## 理由

双层缓存会让刚修改的规则不可见，且调用方无法可靠失效。单层按 mtime 失效足够快，也便于 `test/rule-reload.mjs` 验证。
