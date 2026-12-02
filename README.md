# macOS / PlayCover 镜头优化补丁（绝区零）
<!-- PUBLIC-SCOPE:START -->
## Public compatibility scope

This block is mirrored to the public compatibility page. Keep it factual and free of implementation details.

- Official site: [NoFade](https://nocharacterfade.top/zenless-zone-zero-character-fade-mac/) — full compatibility scope and the free fix are on the official site.

- Platform: macOS on Apple Silicon (M-series) Macs, running the iOS game through PlayCover.
- Game: Zenless Zone Zero, iOS client version 3.3.0.
- Verified: in town scenes with several playable characters, the body and face no longer fade out at close camera angles; character, scene and combat rendering showed no visual regressions after applying the fix.
- Not verified or not covered: NPC characters, all skill sequences, all boss encounters, all UI scenes, and client versions other than 3.3.0.
- Version dependency: the fix is tied to a specific client build. Game updates, shader hotfixes or asset changes invalidate it, and it must be rebuilt for the new version.
- Scope of change: local visual presentation only. No game files, no artwork, no cheats, no competitive advantage. Single-player use only, and only where permitted by the game's terms of service.
<!-- PUBLIC-SCOPE:END -->



这是一个用于 macOS 环境下 PlayCover 运行版本《绝区零》的镜头表现优化补丁。原理是在运行时替换角色着色器，使角色贴近镜头时不再自动淡出或半透明。补丁只替换运行时加载的着色器库，不修改游戏资源文件、不修改清单、不写入账号数据，不包含自动安装脚本。使用者需要自行备份，并按说明手动放置文件。
<img width="1249" height="923" alt="ScreenShot_2026-11-29_025450_106@2x" src="https://github.com/user-attachments/assets/975e6206-9498-439a-9e10-8de5b288fe22" />

## 适用版本

| 项目 | 说明 |
| --- | --- |
| 运行环境 | macOS + PlayCover（Apple Silicon / arm64） |
| 游戏客户端 | 《绝区零》iOS 客户端 `3.3.0`（build 5） |
| Bundle ID | `com.HoYoverse.Nap` |
| 当前发布版本 | `v3.3.0-mac-playcover` |
| 运行时着色器目标 | `air64-apple-ios14.0.0` |

本补丁绑定 `3.3.0` 客户端的着色器内容哈希。**游戏一旦升版、热更新着色器或资源版本变化，全部哈希失效，补丁将不再生效，必须按新版本重新制作。**不同版本、不同服务器客户端请勿混用。

## 已验证范围

已实测生效：

- 城镇场景中多个可玩角色（身体与面部）贴近镜头不再虚化；
- 注入后角色、场景、战斗表现无异常穿帮。

未逐一验证或未覆盖：

- NPC 角色：补丁主要针对可玩角色的着色器，NPC 覆盖未逐一验证；
- 全部技能演出、全部首领演出、全部界面场景；
- 其他客户端版本。

如只关注上述已验证场景，可按本说明使用；如需覆盖更多场景或角色类型，需要按对应版本重新核对着色器集合。

## 包内容

Release 相关资产为一个 ZIP 文件：

```text
zzz-antifade-3.3.0-macos-playcover.zip
```

解压后的目录结构：

```text
UserPlugins/
  metal_probe_v10.dylib        # 运行时注入模块
  patch_<hash>.metallib        # 765 个着色器替换库，与 dylib 同级
```

| 文件 | 数量 | 用途 |
| --- | ---: | --- |
| `metal_probe_v10.dylib` | 1 | PlayCover 加载的注入模块，按哈希替换着色器库 |
| `patch_*.metallib` | 765 | 修改后的着色器库，使角色不淡出 |

> 注入模块只读取自身所在目录内的 `patch_*.metallib`，不读取子目录。因此全部补丁库必须与 `metal_probe_v10.dylib` 放在同一层级。

## 路径说明

下文 `/Users/<用户名>/` 表示当前 macOS 登录用户的主目录，`<用户名>` 为占位符，请按本机实际用户名替换。本文不记录任何具体账号名或机器名。

两个目标目录分别是：

```text
应用插件目录：
/Users/<用户名>/Library/Containers/io.playcover.PlayCover/Applications/com.HoYoverse.Nap.app/Frameworks/UserPlugins/

PlayTools 插件目录：
/Users/<用户名>/Library/Containers/io.playcover.PlayCover/PlayTools/UserPlugins/com.HoYoverse.Nap/
```

## 使用方式

1. 完整退出《绝区零》客户端与 PlayCover（确保游戏进程不在运行）。
2. 下载补丁 ZIP 并解压，得到 `UserPlugins/` 目录。
3. 备份两个目标目录中已存在的同名文件（尤其 `metal_probe_v10.dylib` 与任何 `patch_*.metallib`）。
4. 将解压得到的 `UserPlugins/` 目录内**全部文件**（`metal_probe_v10.dylib` 与 765 个 `patch_*.metallib`），一并复制到**应用插件目录**：
   `.../com.HoYoverse.Nap.app/Frameworks/UserPlugins/`
   > 补丁库必须与 dylib 同级，不要放入子目录，否则注入模块读取不到。
5. 另将 `metal_probe_v10.dylib` 单独复制一份到 **PlayTools 插件目录**：
   `.../PlayTools/UserPlugins/com.HoYoverse.Nap/`
   > 此目录只放 `metal_probe_v10.dylib` 一个文件，不需要放补丁库。
6. 确认文件已放置到位后，通过 **PlayCover 图形界面点击游戏图标启动**（不要用命令行直接运行游戏二进制，否则会触发沙箱校验导致闪退）。
7. 进入游戏，在城镇场景中让角色贴近镜头，确认淡出效果已消除。

如果目标目录结构与上述路径不一致，或客户端版本不是 `3.3.0`，请停止操作。

## 还原方式

1. 完整退出游戏与 PlayCover。
2. 删除两个目标目录中的 `metal_probe_v10.dylib`，以及应用插件目录中的全部 `patch_*.metallib` 文件。
3. 如第 3 步做过备份，用备份恢复原有同名文件。
4. 重新启动游戏即可恢复原版表现。

本补丁不修改游戏本体文件，移除上述文件即回到未安装状态。

## 完整性校验

当前 Release 资产的 SHA-256：

```text
801f5bd769b9b0d272f8336faaaf8cafa1bb195555419e383ae4c463c12107bc
```

下载后建议先校验 ZIP 完整性，再进行放置。

## 注意事项

- 本补丁仅适用于上述版本组合；后续客户端升版、资源热更或着色器变化都会导致补丁失效，需按新版本重新制作。
- 游戏若触发资源重新下载或更新，可能改变着色器内容，使补丁失效；此时请先按还原方式移除补丁，再确认是否需要新版本。
- 使用过程中若出现渲染异常、闪退或角色显示问题，请先按还原方式移除补丁，确认是否为补丁导致。
- 本文路径中的用户目录以 `<用户名>` 占位，不包含具体账号名或机器名；不提供自动执行脚本，也不引导修改游戏本体。
- 使用者应自行确认文件用途、备份状态与操作结果，并遵守所使用游戏的相关服务条款。
