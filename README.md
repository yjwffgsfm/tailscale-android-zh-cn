# tailscale-android汉化助手（tailscale-android-zh-cn）

DSH 插件：**Tailscale Android 简体中文汉化与发布链路助手**。覆盖中文资源校验与写入、术语查询、文案复核，以及 release 变体 APK 的 GitHub Actions 发布链路配置。

## 安装

在 DSH 的 **插件 → 添加插件** 里直接粘贴 Git 地址即可，也可选择本地目录或让 agent 用 `plugin_manager` 的 `install_bundle` 指向绝对路径：

```
https://github.com/yjwffgsfm/tailscale-android-zh-cn
```

安装后新开会话生效。

## 提供什么

| 工具 | 权限 | 作用 |
| --- | --- | --- |
| `tailscale_zh_cn` | 只读 + workflow 写入 | `check` 完整体检 / `diff` 英文与中文逐条比对 / `terms` 查术语 / `untranslated` 列未译 key / `release-setup` 写入发布链路 / `release-check` 只读核对 |
| `tailscale_zh_cn_apply` | 写入 | 往 `values-zh-rCN/strings.xml` 写译文；默认 dry-run，`write:true` 才落盘，落盘前自检并自动备份 |

`release-setup` 默认 dry-run，`write:true` 才写入 `.github/workflows/release.yml`；已存在且链路完整时保持不变（幂等）。宿主提供 skills 服务时还会注册同名技能，正文取自 `docs/playbook.md`。

## 检查覆盖范围

**构建期硬伤**

| 项 | 说明 |
| --- | --- |
| 占位符 | `%s`、`%1$s`、`%.1f` 等须与英文逐位一致，否则 `lint warningsAsErrors=true` 触发 `StringFormatInvalid` |
| 必需 key 缺失 | `requiredKeys` 里的 key 在中文目录缺失会静默回退英文（`required-key-missing`，error） |
| 空串形态 | 定稿要求空串的 key 含空白字符会被解析成可见空档（`required-key-blank`，error） |
| XML 字面量 | 裸 `<`、未转义 `&`、裸单引号、不合法的资源名都会破坏 XML 或使 AAPT2 失败 |
| 良构性 | 写入后整份文件仍须是合法 XML |
| `string-array` | 条目数须与英文一致 |
| MDM 文案 | `app_restrictions.xml` 引用的 41 处应用限制文案须有中文覆盖 |
| 资源目录 | `res/values-*/` 下出现非 `.xml` 文件（如旧备份）会被 AAPT2 判错 |

**发布链路红线**（`lib/release.js`）

| 代码 | 含义 |
| --- | --- |
| `debug-variant-build` | 构建命令是 `tailscale-debug.apk` / `assembleDebug`：会带出仅 debug 可见的 MDM 菜单与 `DebugPolicies` 策略覆盖 |
| `not-release-variant` | 没有 `assembleRelease` |
| `forbidden-build-command` | 出现 `zip -d` / `jarsigner`（构建后重签会丢失证书声明）或 `bundleRelease`（产出 `.aab`，不能直接安装） |
| `no-signature-gate` | 缺 `apksigner verify` 门禁 |
| `tag-not-triggered` | push 触发器只有 `branches:`，推 tag 不会触发构建 |
| `no-contents-write` | 缺 `permissions.contents: write`，创建 Release 会被 403 拒绝 |

**文案质量**

| 检查 | 说明 |
| --- | --- |
| 拼接句还原 | 按 `data/rules.json` 的 `concatenated` 还原界面上实际显示的整句 |
| 定稿对齐 | 拼接结果与 `concatenated[].rendered` 逐字比对，不符即 error |
| 空格形态 | 拼接段首尾空格、`&#160;` 与普通空格混用 |
| 术语 / 措辞 / 标点 | 术语回潮、半角括号、「点击」与「点按」不一致等 |

只报 `warn` 的字面量 `>`：上游 `Machines > Add device` 本身如此，可正常构建。

## 用法

```
tailscale_zh_cn action=check
tailscale_zh_cn action=check tag=v1.0.0        # 同时模拟该 tag 能否触发构建
tailscale_zh_cn action=diff only=missing
tailscale_zh_cn action=terms term="exit node"
tailscale_zh_cn_apply action=apply entries=[{name:"log_in", value:"登录"}]
tailscale_zh_cn_apply action=apply entries=[...] write=true
```

发版链路：

```
tailscale_zh_cn action=release-setup            # 只出计划
tailscale_zh_cn action=release-setup write=true # 写入 release.yml
tailscale_zh_cn action=release-check            # 只读核对
```

根目录默认取当前会话工作目录，可用 `root` 参数指定真实 `tailscale-android` 检出。

## 安全边界

- 只写 `android/src/main/res/values-zh-rCN/strings.xml`；英文 `values/strings.xml` 一律拒写。
- 写入条目的 `name` 必须匹配 `^[A-Za-z_][A-Za-z0-9_.]*$`，译文拒绝控制字符，防止 XML 注入与损坏。
- 目标或资源目录是符号链接时拒绝写入；`release-setup` 同样拒绝通过符号链接覆盖 workflow。
- 备份写到仓库根 `.zh-cn-backup/`，不落在 `res/` 内；资源目录里的残留 `.bak-*` 无条件清理，备份目录按 `keepBackups` 保留最近若干份（默认 3，0 为全清）。
- `release-setup` 只写 `.github/workflows/release.yml`，改前备份，幂等。
- 发布模板的签名密钥仅注入构建步骤，不写入 `GITHUB_ENV`；checkout 不保留凭据；所有第三方 Action 固定到完整提交 SHA。

## 发布模板说明

`templates/release.yml` 的链路：`v*` tag push 或手动触发 → Makefile 生成依赖 → `./gradlew --no-daemon assembleRelease` → `apksigner verify` 门禁 → 上传 APK 与 SHA-256 到 GitHub Release。

- 构建必须走 `assembleRelease`；`debug` 包会多出 MDM 菜单并让 debug 策略覆盖真实 MDM 策略。
- 签名由 AGP `signingConfig` 完成；构建后 `zip -d` + `jarsigner` 重签会破坏证书链。
- 可选仓库密钥：`ANDROID_KEYSTORE_BASE64`、`ANDROID_KEYSTORE_PASSWORD`、`ANDROID_KEY_ALIAS`、`ANDROID_KEY_PASSWORD`。未配置 keystore 时回落 AGP debug 签名，可侧载但不能覆盖官方版本。
- 只上传附件，不自动生成或覆盖 Release 标题与正文。

## 测试

```
node test/all.mjs
```

套件默认读取仓库内自包含 fixture `test/fixtures/android`（取自上游 BSD-3-Clause 授权资源，许可见该目录 `LICENSE`），不依赖本机其他仓库；设置 `TSZH_REPO` 可改为对真实检出执行同样的检查。`selftest`、`negative`、`apply-guard`、`whitespace-report` 只在临时副本上改写，不改 fixture 或真实检出。

| 套件 | 覆盖 |
| --- | --- |
| `selftest.mjs` | 工具契约 / fixture 体检 / dry-run / 写盘 / 备份 |
| `harness.mjs` | 构建期风险与误报回归 |
| `review.mjs` | 文案复核正反例（含拼接句定稿对齐） |
| `negative.mjs` | 故意改坏占位符、空格、必需 key、XML 等，验证全部能抓到 |
| `apply-guard.mjs` | 写入闸门、XML 注入防护、备份裁剪 |
| `ci.mjs` | CI 触发链路（tag 触发、debug 变体、产物出口） |
| `release.mjs` | 发布模板红线、create/noop/overwrite、幂等与备份 |
| `ssot.mjs` | 文档不复述 `rules.json` / `glossary.json` 的可执行清单 |
| `audit-exports.mjs` | 静态分析无未使用导出 |
| `whitespace-report.mjs` | 核对首尾空白敏感清单与 fixture 英文资源一致 |
| `rule-reload.mjs` | 改 `rules.json` 无需重启即生效 |

demo：`node test/demo-concat-fail.mjs` 演示把定稿改坏后 `check` 如何报错。

## 目录

```
index.js               插件入口（注册工具与技能）
cordis.patch.yml       Loader 挂载行
lib/xml.js             资源 XML 解析、转义/反转义、占位符提取
lib/rules.js           术语与规则加载（按 mtime 热加载）
lib/check.js           体检与文案复核汇总
lib/review.js          文案复核规则
lib/harness.js         构建期风险检查
lib/ci.js              CI 触发与构建变体分析
lib/diff.js            英文/中文逐条比对
lib/apply.js           资源写入、备份与清理
lib/resources.js       包内资源读取（按 mtime 失效）
lib/release.js         发布链路模板写入与核对
lib/tool-check.js      只读工具定义
lib/tool-apply.js      写入工具定义
templates/release.yml  发布 workflow 模板
data/                  术语表与规则（可执行事实的唯一来源）
docs/playbook.md       汉化手册与技能正文
docs/adr/              设计决策记录
locale/                插件页显示名称与说明
test/                  自测试与 fixture
```

文档只解释判定方式与原因，具体清单以 `data/glossary.json` 与 `data/rules.json` 为准，由 `test/ssot.mjs` 守护一致性。
