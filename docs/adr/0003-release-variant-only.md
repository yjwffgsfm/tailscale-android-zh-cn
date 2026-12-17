# ADR 0003：交付物只允许 release 变体

- 状态：采用

## 决定

发布链路固定为：`v*` tag 或手动触发 → `assembleRelease` → AGP `signingConfig` 签名 → `apksigner verify` 门禁 → GitHub Release 上传 APK 与 SHA-256。`release-setup` 整份写入 `.github/workflows/release.yml`，不修改上游 `android.yml`；已就绪时 noop，存在 error 或缺失时才写入，覆盖前备份。

## 理由

debug 包会显示仅 debug 可见的 MDM 菜单，并让 `DebugPolicies` 覆盖真实 MDM 策略，改变组网行为；`bundleRelease` 产出 `.aab`，不能直接侧载安装。签名必须由 AGP 构建期完成，构建后删 `META-INF` 再重签容易丢失证书声明。
