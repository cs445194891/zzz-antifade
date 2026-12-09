# Zenless Zone Zero — Camera Fade Fix (macOS / PlayCover)

[English](#english) | [简体中文](#cn)

<!-- PUBLIC-SCOPE:START -->
## Public compatibility scope

This block is mirrored to the public compatibility page. Keep it factual and free of implementation details.

- Official site: [NoFade](https://nocharacterfade.top/zenless-zone-zero-character-fade-mac/) — full compatibility scope and the free fix are on the official site.
- Platform: macOS on Apple Silicon (M-series) Macs, running the iOS game through PlayCover.
- Game: Zenless Zone Zero, iOS client version 3.4.0 (built against resource build 21018674; re-verified on resource build 21131851).
- Verified: in town scenes, playable characters — including Lindverne Sunbringer and Dracaene Sunbringer — no longer fade out at close camera angles; NPC characters and Bangboo observed in those scenes also remained fully opaque; character movement and fade-out behavior showed no visual regressions after applying the fix.
- Not verified or not covered: objects and scenery (not part of the character no-fade scope), all skill sequences, all boss encounters, all UI scenes, and client versions other than 3.4.0.
- Version dependency: the fix is tied to specific shader content hashes, not to the resource build number itself. It was built against resource build 21018674 and re-verified on resource build 21131851, where the relevant shader hashes were unchanged. Updates that change shader content invalidate it and require a rebuild.
- Scope of change: local visual presentation only. No game files, no artwork, no cheats, no competitive advantage. Single-player use only, and only where permitted by the game's terms of service.
<!-- PUBLIC-SCOPE:END -->

<a id="english"></a>

## English

This is a camera-presentation fix for the PlayCover build of Zenless Zone Zero on macOS. It works by replacing character shaders at runtime so that characters no longer automatically fade out or turn translucent when the camera moves close. It only replaces shader libraries loaded at runtime; it does not modify game asset files, manifests, or account data, and it includes no automatic installer. You are responsible for making backups and placing the files manually according to the instructions below.

<img width="1249" height="923" alt="Zenless Zone Zero 3.4.0 — character close to camera, no fade-out" src="https://github.com/cs445194891/zzz-antifade/releases/download/v3.4.0-mac-playcover/screenshot-3.4.0.jpg" />

### Compatibility

| Item | Details |
| --- | --- |
| Runtime | macOS + PlayCover (Apple Silicon / arm64) |
| Game client | Zenless Zone Zero iOS `3.4.0` (built against resource build `21018674`, re-verified on `21131851`) |
| Bundle ID | `com.HoYoverse.Nap` |
| Current release | `v3.4.0-21131851-r1-mac-playcover` |
| Shader target | `air64-apple-ios14.0.0` |

This patch is bound to the shader content hashes of the `3.4.0` client, first built against resource build `21018674`. A subsequent resource hotfix moved the client to resource build `21131851` without changing the relevant shader hashes; the patch was re-tested and remains effective there. This `r1` release for resource build `21131851` reuses the identical patch and injector assets; only the version label and the README text changed, so the downloadable ZIP has a different SHA-256 (see the official site manifest). **A future update that changes shader content invalidates every hash — the patch will stop working and must be rebuilt for the new version.** Do not mix files from different versions or different server clients.

### Verified scope

Verified working:

- In town scenes, multiple playable characters (body and face) no longer fade out at close camera angles, including Lindverne Sunbringer and Dracaene Sunbringer;
- NPC characters and Bangboo observed in town scenes also stayed fully opaque;
- After injection, character movement, fade-out behavior, scene, and combat rendering showed no visual regressions.

Not individually verified or not covered:

- Objects and scenery: not part of the character no-fade scope;
- All skill sequences, all boss encounters, all UI scenes;
- Other client versions or resource builds.

If you only care about the verified scenarios above, follow this document as-is. For broader coverage of scenes or character types, the shader set must be re-verified for the corresponding version.

### Package contents

The release asset is a single ZIP file:

```text
zzz-antifade-3.4.0-21131851-r1-macos-playcover.zip
```

Extracted layout:

```text
UserPlugins/
  metal_probe_v10.dylib        # runtime injection module
  patch_<hash>.metallib        # 1575 shader replacement libraries, same level as the dylib
```

| File | Count | Purpose |
| --- | ---: | --- |
| `metal_probe_v10.dylib` | 1 | PlayCover injection module, replaces shader libraries by hash |
| `patch_*.metallib` | 1575 | Modified shader libraries that prevent the character fade-out |

> The injection module only reads `patch_*.metallib` files in its own directory, not from subdirectories. All patch libraries must be placed at the same level as `metal_probe_v10.dylib`.

### Path notes

In the paths below, `/Users/<username>/` means the current macOS login user's home directory; `<username>` is a placeholder — replace it with your actual local username. This document records no specific account or machine name.

The two target directories are:

```text
App plugin directory:
/Users/<username>/Library/Containers/io.playcover.PlayCover/Applications/com.HoYoverse.Nap.app/Frameworks/UserPlugins/

PlayTools plugin directory:
/Users/<username>/Library/Containers/io.playcover.PlayCover/PlayTools/UserPlugins/com.HoYoverse.Nap/
```

### Installation

1. Fully quit the Zenless Zone Zero client and PlayCover (make sure the game process is not running).
2. Download the patch ZIP and extract it to get the `UserPlugins/` directory.
3. Back up any existing files with the same names in both target directories (especially `metal_probe_v10.dylib` and any `patch_*.metallib`).
4. Copy **all files** from the extracted `UserPlugins/` directory (`metal_probe_v10.dylib` and all 1575 `patch_*.metallib`) into the **app plugin directory**:
   `.../com.HoYoverse.Nap.app/Frameworks/UserPlugins/`
   > Patch libraries must be at the same level as the dylib — do not put them in a subdirectory, or the injection module will not find them.
5. Also copy `metal_probe_v10.dylib` on its own into the **PlayTools plugin directory**:
   `.../PlayTools/UserPlugins/com.HoYoverse.Nap/`
   > This directory needs only `metal_probe_v10.dylib` — no patch libraries.
6. Once the files are in place, launch the game by **clicking its icon in the PlayCover GUI** (do not run the game binary from the command line — that triggers sandbox validation and causes a crash on startup).
7. Enter the game and move a character close to the camera in a town scene to confirm the fade-out is gone.

If your directory structure does not match the paths above, or your client is not `3.4.0`, stop here.

### Uninstall

1. Fully quit the game and PlayCover.
2. Delete `metal_probe_v10.dylib` from both target directories, and all `patch_*.metallib` files from the app plugin directory.
3. If you made backups in step 3 of Installation, restore the original files.
4. Restart the game to return to the original behavior.

The patch does not modify game binary files — removing the above files returns you to the unpatched state.

### Integrity check

SHA-256 of the downloadable ZIP (also listed in the official site manifest):

```text
9903428cc8a1922061ed6ac2fae0d7008743286ac7ac15bbc3d61912d55a5c02
```

Verify the ZIP before placing the files.

### Notes

- This patch only applies to the version combination described above. Client upgrades or hotfixes that change shader content invalidate it and require a rebuild for the new version.
- If the game triggers a resource re-download or update, shader content may change and break the patch. Remove the patch first, then check whether a new version is needed.
- If you encounter rendering glitches, crashes, or character display issues, remove the patch first to confirm whether the patch is the cause.
- User directories are written with a `<username>` placeholder — no specific account or machine name is included. No auto-execution script is provided, and the game binary is never modified.
- You are responsible for confirming file purpose, backup status, and results, and for complying with the game's terms of service.

---

<a id="cn"></a>

## 简体中文

这是一个用于 macOS 环境下 PlayCover 运行版本《绝区零》的镜头表现优化补丁。原理是在运行时替换角色着色器，使角色贴近镜头时不再自动淡出或半透明。补丁只替换运行时加载的着色器库，不修改游戏资源文件、不修改清单、不写入账号数据，不包含自动安装脚本。使用者需要自行备份，并按说明手动放置文件。

<img width="1249" height="923" alt="绝区零 3.4.0 — 角色贴近镜头不虚化" src="https://github.com/cs445194891/zzz-antifade/releases/download/v3.4.0-mac-playcover/screenshot-3.4.0.jpg" />

### 适用版本

| 项目 | 说明 |
| --- | --- |
| 运行环境 | macOS + PlayCover（Apple Silicon / arm64） |
| 游戏客户端 | 《绝区零》iOS 客户端 `3.4.0`（制作时资源版本 `21018674`，已在 `21131851` 复测生效） |
| Bundle ID | `com.HoYoverse.Nap` |
| 当前发布版本 | `v3.4.0-21131851-r1-mac-playcover` |
| 运行时着色器目标 | `air64-apple-ios14.0.0` |

本补丁绑定 `3.4.0` 客户端的着色器内容哈希，制作时资源版本为 `21018674`。后续资源热更将客户端推进到资源版本 `21131851`，相关着色器哈希未发生变化，补丁已在该版本复测仍然生效。面向 `21131851` 的 `r1` 版本沿用完全相同的补丁与注入器资产，仅版本号与 README 文案变更，因此 ZIP 的 SHA-256 不同（以官网 manifest 为准）。**若后续更新改变了着色器内容，全部哈希即失效，补丁将不再生效，必须按新版本重新制作。**不同版本、不同服务器客户端请勿混用。

### 已验证范围

已实测生效：

- 城镇场景中多个可玩角色（身体与面部）贴近镜头不再虚化，包含林德薇恩与德蕾琪娜；
- 城镇场景中所见到的 NPC 与邦布同样不再虚化；
- 注入后角色跑动、淡出、场景与战斗表现无异常穿帮。

未逐一验证或未覆盖：

- 物体与景观：不属于角色不虚化的适配范围；
- 全部技能演出、全部首领演出、全部界面场景；
- 其他客户端版本或资源版本。

如只关注上述已验证场景，可按本说明使用；如需覆盖更多场景或角色类型，需要按对应版本重新核对着色器集合。

### 包内容

Release 相关资产为一个 ZIP 文件：

```text
zzz-antifade-3.4.0-21131851-r1-macos-playcover.zip
```

解压后的目录结构：

```text
UserPlugins/
  metal_probe_v10.dylib        # 运行时注入模块
  patch_<hash>.metallib        # 1575 个着色器替换库，与 dylib 同级
```

| 文件 | 数量 | 用途 |
| --- | ---: | --- |
| `metal_probe_v10.dylib` | 1 | PlayCover 加载的注入模块，按哈希替换着色器库 |
| `patch_*.metallib` | 1575 | 修改后的着色器库，使角色不淡出 |

> 注入模块只读取自身所在目录内的 `patch_*.metallib`，不读取子目录。因此全部补丁库必须与 `metal_probe_v10.dylib` 放在同一层级。

### 路径说明

下文 `/Users/<用户名>/` 表示当前 macOS 登录用户的主目录，`<用户名>` 为占位符，请按本机实际用户名替换。本文不记录任何具体账号名或机器名。

两个目标目录分别是：

```text
应用插件目录：
/Users/<用户名>/Library/Containers/io.playcover.PlayCover/Applications/com.HoYoverse.Nap.app/Frameworks/UserPlugins/

PlayTools 插件目录：
/Users/<用户名>/Library/Containers/io.playcover.PlayCover/PlayTools/UserPlugins/com.HoYoverse.Nap/
```

### 使用方式

1. 完整退出《绝区零》客户端与 PlayCover（确保游戏进程不在运行）。
2. 下载补丁 ZIP 并解压，得到 `UserPlugins/` 目录。
3. 备份两个目标目录中已存在的同名文件（尤其 `metal_probe_v10.dylib` 与任何 `patch_*.metallib`）。
4. 将解压得到的 `UserPlugins/` 目录内**全部文件**（`metal_probe_v10.dylib` 与 1575 个 `patch_*.metallib`），一并复制到**应用插件目录**：
   `.../com.HoYoverse.Nap.app/Frameworks/UserPlugins/`
   > 补丁库必须与 dylib 同级，不要放入子目录，否则注入模块读取不到。
5. 另将 `metal_probe_v10.dylib` 单独复制一份到 **PlayTools 插件目录**：
   `.../PlayTools/UserPlugins/com.HoYoverse.Nap/`
   > 此目录只放 `metal_probe_v10.dylib` 一个文件，不需要放补丁库。
6. 确认文件已放置到位后，通过 **PlayCover 图形界面点击游戏图标启动**（不要用命令行直接运行游戏二进制，否则会触发沙箱校验导致闪退）。
7. 进入游戏，在城镇场景中让角色贴近镜头，确认淡出效果已消除。

如果目标目录结构与上述路径不一致，或客户端版本不是 `3.4.0`，请停止操作。

### 还原方式

1. 完整退出游戏与 PlayCover。
2. 删除两个目标目录中的 `metal_probe_v10.dylib`，以及应用插件目录中的全部 `patch_*.metallib` 文件。
3. 如第 3 步做过备份，用备份恢复原有同名文件。
4. 重新启动游戏即可恢复原版表现。

本补丁不修改游戏本体文件，移除上述文件即回到未安装状态。

### 完整性校验

可下载 ZIP 的 SHA-256（官网 manifest 亦列出）：

```text
9903428cc8a1922061ed6ac2fae0d7008743286ac7ac15bbc3d61912d55a5c02
```

下载后建议先校验 ZIP 完整性，再进行放置。

### 注意事项

- 本补丁仅适用于上述版本组合；客户端升版或改变着色器内容的热更会导致补丁失效，需按新版本重新制作。
- 游戏若触发资源重新下载或更新，可能改变着色器内容，使补丁失效；此时请先按还原方式移除补丁，再确认是否需要新版本。
- 使用过程中若出现渲染异常、闪退或角色显示问题，请先按还原方式移除补丁，确认是否为补丁导致。
- 本文路径中的用户目录以 `<用户名>` 占位，不包含具体账号名或机器名；不提供自动执行脚本，也不引导修改游戏本体。
- 使用者应自行确认文件用途、备份状态与操作结果，并遵守所使用游戏的相关服务条款。
