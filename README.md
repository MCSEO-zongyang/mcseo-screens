# MCSEO Screens — 更新发布仓库

这个仓库只干一件事：给 **mcseo_updater**（MCSEO 更新器）提供更新清单和模组包。
屏幕模组的源码不在这个仓库里。

## 玩家侧

1. 把 `mcseo-updater-<版本>.jar` 丢进 `mods/`
2. 启动游戏、进入世界后，更新器会读本仓库根目录的 `update.json`
3. 有新版本就在聊天栏提示：`[下载] [详情] [忽略]`
4. 点下载 → 校验 SHA-256 和 jar 里的 `fabric.mod.json`（id / 版本都要对得上）
5. 退出游戏时自动把新包换进 `mods/`，旧包挪到 `mods/.mcseo-updates/backup/`，下次启动就是新版

命令：

| 命令 | 作用 |
| --- | --- |
| `/msupdate` | 看当前状态 |
| `/msupdate check` | 立刻检查一次 |
| `/msupdate download` | 下载并校验 |
| `/msupdate info` | 看这次更新的说明 |
| `/msupdate snooze` | 24 小时内不再弹提示 |
| `/msupdate endpoint <url>` | 换清单地址（测试用） |

清单地址：

```
https://raw.githubusercontent.com/MCSEO-zongyang/mcseo-screens/main/update.json
```

## update.json

```json
{
  "id": "mcseo_screens",
  "version": "0.1.1",
  "notes": "这一版改了什么（可多行）",
  "size": 2230000,
  "sha256": "64 位十六进制小写",
  "url": "dist/mcseo-screens-0.1.1.jar"
}
```

- `url` 可以是相对本仓库的路径（`dist/...`），也可以是任意绝对地址
- `size` / `sha256` 缺省就不校验；**建议永远填**，客户端会拿它和下载结果比对
- 客户端还会打开 jar 读 `fabric.mod.json`，确认 `id` 是 `mcseo_screens`、版本号与清单一致

## 发一个新版本

1. 把 `mcseo-screens-<版本>.jar` 放进 `dist/`
2. 改 `update.json`：`version`、`size`、`sha256`、`notes`、`url`
3. 提交到 `main`

客户端下次启动就能看到。


> 账号改名为 **MCSEO-zongyang** 之后，客户端配置里的 "endpoints" 支持逗号分隔多个地址，按顺序回退；旧地址仍留在第二位兜底。

