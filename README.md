# MCSEO Updater

MCSEO Screens 的自动更新器。Fabric 1.21.6 / 客户端模组，和屏幕模组分开是两个 jar。

## 它做什么

1. **客户端一启动就查**（初始化后 1 秒，还在标题界面），读 GitHub 上的 `update.json`
2. 和本地 `mcseo_screens` 的版本号比，有新版就弹一个模态框（照 Xaero 小地图的样子）：
   `有模组可以更新` / `MCSEO Screens 0.1.1（本地 0.1.0）` / `要现在下载吗？`，下面 **是 / 否 / 这个版本不再提示**
3. 点「是」→ 后台下载并校验；点「否」→ 这次不装，下次启动还会问；点「这个版本不再提示」→ 版本号写进 `ignored_versions`，以后不再为它弹窗
4. 如果玩家没在标题界面停留（或者启动时已经进了世界），退回右上角 Toast + 聊天栏 `[下载] [详情] [忽略]` 按钮；启动时已查过就不再重复请求
5. 下载 → 存到 `mods/.mcseo-updates/download.jar` → 校验大小、SHA-256、以及 jar 里的 `fabric.mod.json`（id 必须是 `mcseo_screens`，版本号要和清单一致）
6. 校验通过后登记成"待装"，**退出游戏时**把旧 jar 挪进 `mods/.mcseo-updates/backup/`、新 jar 换进 `mods/`
7. 下次启动就是新版

> 为什么退出时才换：两个 jar 声明同一个 mod id，Fabric 会直接报 duplicate mod id 拒绝启动；运行中的 jar 在 Windows 上也常常换不动。退出时是最干净的时机，换不动就留到下次启动再换（先挪旧的再放新的）。

启动那次没查成（断网、加速器没起来），进世界后还会补查一次；`/msupdate check` 随时手动重试。

## 命令

| 命令 | 作用 |
| --- | --- |
| `/msupdate` | 状态：更新器版本 / 屏幕模组版本 / 有没有待装包 |
| `/msupdate check` | 立刻检查 |
| `/msupdate download` | 下载并校验 |
| `/msupdate info` | 这次更新的说明 |
| `/msupdate snooze` | 24 小时不再提示 |
| `/msupdate endpoint <url>` | 换清单地址（测试用，写进配置；会覆盖整个地址列表） |

## 配置

`config/mcseo-updater.properties`

```properties
endpoints=https://raw.githubusercontent.com/MCSEO-zongyang/mcseo-screens/main/update.json,https://raw.githubusercontent.com/3037551153/mcseo-screens/main/update.json
enabled=true
check_on_start=true
start_delay_seconds=4
auto_download=false
snooze_until_millis=0
ignored_versions=
```

`endpoints` 是**按顺序回退**的地址表：第一个失败就试第二个。2026-12-07 账号由 `3037551153` 改名为 `MCSEO-zongyang`，旧地址 GitHub 仍会跳转（实测 200），所以留在第二位兜底。旧格式的单条 `endpoint=` 仍然兼容，会被读成只有一个地址的列表。

## 构建与自检

```powershell
$env:JAVA_HOME='G:\Java21'
cd 'G:\MCSEO Updater'
.\gradlew.bat build --console=plain
.\gradlew.bat updaterTest --console=plain    # 本地起 HTTP 服务跑完整链路：检查→下载→校验→换包
```

产物：`build\libs\mcseo-updater-0.1.5.jar`

## 发一个新版本

1. 构建屏幕模组，拿到 `mcseo-screens-<版本>.jar`
2. `.\tools\publish.ps1 -Jar <jar路径> -Version <版本> -Notes "改了什么"`
3. 把 `publish\dist\mcseo-screens-<版本>.jar` 传进 GitHub 仓库的 `dist/`
4. 把 `publish\update.json` 覆盖仓库根目录的 `update.json`

客户端下次启动就能看到。

## 目录

```
src/main/java/com/mcseo/updater/
├── UpdateMod.java          客户端入口：读配置、换残留包、注册退出钩子
├── UpdateClient.java       命令 / 聊天栏按钮 / 异步检查与下载
├── UpdateConfig.java       config/mcseo-updater.properties
└── core/                   纯 Java，不碰 Minecraft，可离线自检
    ├── SemVer.java         宽松版本比较
    ├── UpdateManifest.java update.json 模型
    ├── UpdateChecker.java  拉清单 + 比版本 + 解析相对 URL
    ├── UpdateInfo.java     一次检查的结果
    ├── Http.java           JDK HttpClient（跟随重定向 / UA / .part 落盘）
    ├── Verify.java         大小 / SHA-256 / jar 内 fabric.mod.json
    └── Stager.java         stage → 换包 → 备份
harness/UpdaterTest.java    本地 HTTP 端到端自检
```

