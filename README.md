# CMFA Builder（仅用于 GitHub Actions 构建）

这个仓库只负责在 GitHub Actions 上构建 ClashMetaForAndroid（CMFA），并允许你在手动触发时指定：

- CMFA 上游仓库与 ref（分支 / tag / commit）
- mihomo（core）仓库与 ref（分支 / tag / commit）
- 要执行的 Gradle 任务（默认 `app:assembleAlphaRelease`）

构建产物会通过 `actions/upload-artifact` 上传到当前 workflow run 的 Artifacts。

## 使用方式

1. 在 GitHub 上创建空仓库并推送本目录内容。
2. 打开 Actions → `Build CMFA (custom core)` → Run workflow
3. 按需填写：
   - `cmfa_repo`: 例如 `MetaCubeX/ClashMetaForAndroid`
   - `cmfa_ref`: 建议填 commit hash 以保证可复现
   - `core_repo`: 例如 `ImoutoHeaven/mihomo`
   - `core_ref`: 你的分支名或 commit hash（建议 commit hash）
   - `gradle_task`: 例如 `app:assembleAlphaRelease` 或 `app:assembleMetaRelease`

## 关于签名

当前 workflow 不注入 `signing.properties`，因此 CMFA 会回退使用 debug 签名来打包（可安装、适合测试/自用）。
如果你需要“稳定的发布签名”（便于覆盖安装/发布到商店），再把 keystore 与密码以 Secrets 形式注入，并在 workflow 里生成 `signing.properties` 即可。

