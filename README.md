# Tailscale Android 汉化助手（@yjwffgsfm/tailscale-android-zh-cn）

> 给维护 tailscale-android 简体中文资源的用户：把体检、查术语、补译、写入译文和配置发布链路交给模型工具，默认只出计划，不直接改你的仓库。

它面向本地检出的 `tailscale-android` 仓库，提供只读体检、差异比对、术语查询、译文写入和 release 变体 APK 的 GitHub Actions 发布模板。插件只做本地汉化与模板写入，不代替你提交、推送或打 tag。

## 功能

- **资源体检**：检查占位符、必需 key、空串、XML 转义、`string-array` 条目数、MDM 限制文案覆盖和异常资源文件。
- **文案复核**：还原拼接句、核对定稿与空格，检查术语、措辞和标点一致性；英文与中文可按缺失项逐条 diff。
- **受控写入**：按条目写入 `values-zh-rCN/strings.xml`，默认 dry-run，`write=true` 才落盘，写前自动备份并复查 XML。
- **发布链路助手**：生成或核对 `.github/workflows/release.yml`，只接受 `release` 变体，包含签名检查与 APK 校验门禁；模板写入默认 dry-run、可重复执行且幂等。
- **技能随包提供**：宿主有 skills 服务时注册 `tailscale-android-zh-cn` 技能，正文取自 [使用手册](docs/playbook.md)。

两个模型工具：

| 工具 | 权限 | 用途 |
| --- | --- | --- |
| `tailscale_zh_cn` | 只读；`release-setup` 可写 workflow | `check`、`diff`、`terms`、`untranslated` 体检与查询；`release-setup` / `release-check` 配置或核对发布链路。 |
| `tailscale_zh_cn_apply` | 写入 `values-zh-rCN/strings.xml` | 写入指定条目译文或清理备份；默认 dry-run，`write=true` 才落盘。 |

## 安装与要求

- 面向 DSH `0.3.x`，使用宿主的 `tools`、`cordis`、`schemastery` 服务；纯 JavaScript，无运行时依赖，无需构建或联网。
- 在 DSH「插件 → 发现」安装 `@yjwffgsfm/tailscale-android-zh-cn`，或在「插件 → 添加插件」粘贴：

```text
https://github.com/yjwffgsfm/tailscale-android-zh-cn
```

安装后新开会话即可看到两个工具与技能。目标 `root` 默认取当前会话工作目录，也可以显式传入你的 `tailscale-android` 检出路径。

## 使用

### 体检与查询

```text
tailscale_zh_cn action=check
tailscale_zh_cn action=check tag=v1.0.0
tailscale_zh_cn action=diff only=missing
tailscale_zh_cn action=terms term="exit node"
tailscale_zh_cn action=untranslated root="D:\src\tailscale-android"
```

`check` 只报告问题，不改文件；传 `tag` 时同时模拟该版本标签能否触发发布构建。`diff only=missing` 只看缺失译文。具体规则与代码含义由 `data/glossary.json`、`data/rules.json` 维护，本 README 不逐条复述。

### 写入译文

```text
tailscale_zh_cn_apply action=apply entries=[{name:"log_in", value:"登录"}]
tailscale_zh_cn_apply action=apply entries=[{name:"log_in", value:"登录"}] write=true root="D:\src\tailscale-android"
```

第一次不带 `write=true` 只返回计划。确认后带 `write=true` 写入 `android/src/main/res/values-zh-rCN/strings.xml`；写入前按规则校验，写入后仍是合法 XML。备份在目标仓库根 `.zh-cn-backup/`，`keepBackups` 默认保留最近 3 份，设为 `0` 清空；资源目录里的旧 `.bak-*` 会被清理。

### 配置发布链路

```text
tailscale_zh_cn action=release-check root="D:\src\tailscale-android"
tailscale_zh_cn action=release-setup root="D:\src\tailscale-android"
tailscale_zh_cn action=release-setup root="D:\src\tailscale-android" write=true
```

模板链路：`v*` 标签触发或手动触发 → Makefile 生成依赖 → `./gradlew --no-daemon assembleRelease` → `apksigner verify` 门禁 → 上传 APK 与 SHA-256 到 GitHub Release。`release-check` 只读列出缺口；`release-setup` 默认只给计划，已有完整链路时不重写。

## 配置

| 配置 | 默认 | 说明 |
| --- | --- | --- |
| `registerSkill` | `true` | 宿主提供 skills 服务时是否注册同名汉化技能。 |

发布构建需要 Android 签名材料时，在你的 GitHub 仓库配置 Actions Secrets：`ANDROID_KEYSTORE_BASE64`、`ANDROID_KEYSTORE_PASSWORD`、`ANDROID_KEY_ALIAS`、`ANDROID_KEY_PASSWORD`。未配置 keystore 时模板回退到 AGP debug 签名，只能侧载，不能覆盖官方版本；正式发布应配置自己的 release 签名。

## 数据与安全边界

- **只改中文资源**：写入目标固定为 `android/src/main/res/values-zh-rCN/strings.xml`，英文 `values/strings.xml` 和其他源文件一律拒写；`release-setup` 只写 `.github/workflows/release.yml`。
- **输入校验**：资源名必须匹配 `^[A-Za-z_][A-Za-z0-9_.]*$`，译文拒绝控制字符，写入前检查并在写入后重新解析，防止 XML 注入或损坏。
- **不跟符号链接**：目标或资源目录是符号链接时拒绝写入；发布模板也不能通过符号链接覆盖 workflow。
- **备份可恢复**：资源写入前把原文件备份到仓库根 `.zh-cn-backup/`，不在资源目录留非 XML 文件；`keepBackups` 控制保留份数。`release-setup` 改前备份已有 workflow，重复执行保持幂等。
- **发布红线**：交付物必须是 release 变体；debug 包会带出仅调试可见的 MDM 菜单，并用 `DebugPolicies` 覆盖真实 MDM 策略。构建后不要 `zip -d` + `jarsigner` 重签，否则会破坏证书声明。模板只用 `assembleRelease`，不生成 `.aab`，不自动覆盖 Release 标题或正文。
- **凭据与供应链**：签名密钥仅注入构建步骤，不写进 `GITHUB_ENV`；checkout 不保留凭据；模板里的第三方 Actions 固定到完整提交 SHA。插件本身不读取 Android 签名密钥、不执行 git 操作，也不上传你的译文。

各检查项与发布错误的完整说明见 [汉化与发布手册](docs/playbook.md)。

## 已知限制

- 插件做静态体检和模板配置，不编译 APK、不代跑 Gradle、不推送代码，也不自动打标签或创建 Release；实际构建由 GitHub Actions 完成。
- 体检规则依赖内置 fixture 和规则库；上游资源新增、措辞变化或 Android 构建行为改变后需更新规则并重跑测试。
- `release-setup` 只管理标准发布模板；如果你的仓库有自定义签名、渠道或额外构建步骤，应先审阅计划再合并。
- 未配置 release keystore 时只能得到 debug 签名的 release 变体，适合侧载验证，不适合正式分发。
- 本机测试使用包内自包含 fixture，不连接真机；最终 APK 的安装、MDM 行为与签名链仍需在发布环境验证。

## 开发与测试

```sh
node test/all.mjs
```

测试套件共 11 组，覆盖 XML 与文案规则、写入闸门、备份与恢复、发布模板红线和幂等性、技能注册、规则热加载及自包含资源一致性；默认只读 `test/fixtures/android`，需要针对真实检出时设置 `TSZH_REPO`。fixture 取自上游 BSD-3-Clause 授权资源，许可见 `test/fixtures/android/LICENSE`。规则数据是唯一事实来源，修改后跑同一命令即可验证。

## 文档与反馈

使用手册见 [docs/playbook.md](docs/playbook.md)，关键取舍见 [docs/adr/](docs/adr/)。问题反馈：[GitHub Issues](https://github.com/yjwffgsfm/tailscale-android-zh-cn/issues)。
