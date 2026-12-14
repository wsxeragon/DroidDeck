# 个人构建与上游同步

这份文档记录如何在 `wsxeragon/DroidDeck` 这个 fork 里长期维护手柄 fd 修复，并在每次上游发版后产出可与官方版并存的测试 APK。

本文只描述个人 fork 的流程，不代表上游 Droid-Deck 的发布方式。

## 当前补丁

| 提交 | 内容 | 是否适合上游 |
|---|---|---|
| `eb90098b7` `fix(handoff): place every guest fd in the spawn shell` | guest handoff 的所有 fd 交给 spawn shell 放置，避免 app 其他线程在 `dup2` 与 `exec` 之间关掉低编号 fd | 是 |
| `fd9ab5cf0` `build: install fork test builds beside stable` | release 使用 `.dev` 后缀、`-dev` 版本名和独立 app 名称，testkey 包可与官方版并存 | 否，仅 fork 测试 |

修复复用了 #3876 已有的 `DDH_FD_MOVES` / `PLACE_FDS`，没有引入第二套 shell 前导。关键代码在：

- `app/src/main/java/com/droiddeck/launcher/runtime/GuestWorkers.kt`
  - `DEFER_FDS_VAR = "DDH_DEFER_FDS"`
  - `deferAll`
  - `GuestWorkers.handleRequest` 里设置 `DDH_DEFER_FDS=1`
- `app/build.gradle` 的 `release` 块
  - `applicationIdSuffix ".dev"`
  - `versionNameSuffix "-dev"`
  - `resValue 'string', 'app_name', 'DroidDeck XR Dev'`

提交哈希在 rebase 后会变化。找不到时用提交标题检索：

```bash
git log --oneline --all --grep 'place every guest fd'
git log --oneline --all --grep 'install fork test builds beside stable'
```

## 一次性配置

```bash
git remote add upstream https://github.com/Droid-Deck/DroidDeck.git
git fetch upstream --tags
```

确认远程：

```bash
git remote -v
```

上游发版标签是 `0.8.0`、`0.8.0085` 这种格式，不是 `v0.8.0085`：

```bash
git tag -l '0.8.*' --sort=-v:refname | head
```

## 每次上游发版

假设新版本是 `0.8.0100`：

```bash
TAG=0.8.0100

git fetch upstream --tags
git switch -c personal/$TAG $TAG

FIX=$(git log --format=%H --all --grep 'place every guest fd' -1)
DEV=$(git log --format=%H --all --grep 'install fork test builds beside stable' -1)

git cherry-pick "$FIX" "$DEV"
git push -u origin personal/$TAG
```

如果同名分支已经存在，先确认没有需要保留的改动，再重建：

```bash
git branch -D personal/$TAG
```

不要在 `main` 上直接合上游。`main` 只保留这份个人文档，补丁分支从上游 tag 创建。

## 冲突处理

通常只会冲突两个文件：

- `GuestWorkers.kt`
- `app/build.gradle`

查看冲突：

```bash
git status
```

解决后继续：

```bash
git add app/src/main/java/com/droiddeck/launcher/runtime/GuestWorkers.kt app/build.gradle
git cherry-pick --continue
```

放弃本次 cherry-pick：

```bash
git cherry-pick --abort
```

### GuestWorkers.kt 要保留的内容

上游可能已经改过 `exec()` 或 `handleRequest()` 的结构。按语义放，不要按行号硬套：

1. `GuestWorker` companion 里的 `DEFER_FDS_VAR = "DDH_DEFER_FDS"`
2. `exec()` 里 `val deferAll = env.any { it.startsWith("$DEFER_FDS_VAR=") }`
3. 延后条件：`!fillBinderFd && (deferAll || targets[i] in liveBinderFds)`
4. `execve` 的环境过滤里排除 `DDH_DEFER_FDS`
5. `handleRequest()` 在 `env.keys.removeAll { it.startsWith("DDH_") }` 之后设置 `env[GuestWorker.DEFER_FDS_VAR] = "1"`
6. 保留 `tableAt` / `DDH_TABLE`、`BASH_ENV`、`moves` 逻辑

不要重新引入 #3819 的 `DDH_FDMAP` + `FDMAP_SHELL`。那会和现有 `PLACE_FDS` 重复，并且容易绕过 `DDH_TABLE` 和 `BASH_ENV` 的处理。

### app/build.gradle 要保留的内容

`release` 块里：

```gradle
applicationIdSuffix ".dev"
versionNameSuffix "-dev"
resValue 'string', 'app_name', 'DroidDeck XR Dev'
```

这个提交只用于个人测试。给上游提 PR 时不要带上。

## 触发 CI

推送 `personal/<tag>` 后，在 fork 的 Actions 里手动运行：

1. 打开 `Build APK` workflow
2. `Run workflow`
3. 分支选 `personal/<tag>`
4. **取消勾选** `Rebuild preloads instead of reusing the approved binary snapshot`
5. 运行

构建完成后下载 artifact `droiddeck-apk`。它是 testkey 签名的 release APK。

fork 里不要期待官方签名包：

- `PR Release Publish` 的 `sign` job 依赖 `signing-main` 环境的 `RELEASE_KEYSTORE_B64` 等 secrets
- fork 没有这些 secrets
- `trusted-test-builds.txt` 也不包含 `wsxeragon`

所以 `sign` job 可能报 “environment has no signing key” 或跳过，这是预期行为。以 `Build APK` 的 artifact 为准。

## 安装与验证

```bash
adb install -r app-release.apk
```

包名是 `com.droiddeck.launcher.dev`，可以和官方版并存，数据独立。首次打开需要重新初始化运行时和 Steam。

如果报 `INSTALL_FAILED_UPDATE_INCOMPATIBLE`：

- 确认安装的是 `.dev` 包，不是 `com.droiddeck.launcher`
- 确认没有把官方包和 testkey 包混装
- 不要为了省事卸载官方版，除非接受数据清空

真机验证：

1. 用 DYSMANTLE（AppID 846770）或其他之前复现过的 Wine 游戏
2. 连续启动至少 5 次
3. 每次导出日志后检查 `session.log`，`Bad server socket` 应为 0
4. 每次启动后在日志里应看到新的 `Adding ring-backed controller`，并且不被立即移除
5. 顺带启动一次非 Wine 的 guest，确认没有回归

验收标准不是只看 `Bad server socket` 为 0，还要看 Wine 侧是否真的创建了虚拟手柄。

## 需要给上游提 PR 时

只保留修复提交，不要带 `.dev` 提交：

```bash
git fetch upstream --tags
git switch -c upstream/handoff-fd upstream/main
git cherry-pick "$FIX"
```

提交前：

```bash
python3 tools/release/check_authorship.py origin/main..HEAD
```

再按 `AGENTS.md` 的要求处理编译、测试和 PR 描述。提交信息里不要带 `Co-Authored-By` 或其他 bot trailer。

## 维护原则

- 补丁尽量小，只改 `GuestWorkers.kt`；`.dev` 配置单独一个提交。
- 每次上游发版都重新验证，不要假设旧补丁在新代码上仍然正确。
- 如果上游已经修复同类问题，先比较 `GuestWorkers.kt` 的 handoff 逻辑；覆盖了就删掉本地补丁。
- 不要把游戏文件、Steam 凭据、`prod.keys` 或签名私钥提交到仓库。
- 如果要分发修改版 APK，遵守 GPL-3.0：提供对应源码、保留声明、注明非官方。
