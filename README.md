<div align="right"><a href="#english">English ↓</a></div>

# Vice City 手机相册

从 GTA6 民间移植版（VODKA / LarpCity 系）存档目录里，把游戏内手机相册的照片导出成**原始 JPG** 的单文件网页工具——不重编码、不损画质。

纯前端、零依赖、无构建、无后端。不用安装任何东西。

**不想下载？[点这里直接用在线版](https://chakbing.github.io/gta6-photo-tool/) →**

![相册界面（中文）](docs/ui.zh.jpg)

## 它能做什么

- 扫描存档 `storage` 目录里 `GA411_` / `GA412_` / `GA811_` / `GA812_` 开头的相册槽位文件
- 从槽位里逐字节抠出内嵌的原始 JPEG（导出即最高保真）
- 预览、按横版/方形筛选、按游戏内拍摄时间或名称排序（双向）
- 多选 + 全选 + 一次选目标文件夹批量导出（只弹一次窗口）
- **收藏**：点心形把原始 JPG 存进浏览器本地，换存档、关工具都还在
- **已导出标记**：导出过的照片带文字标识，避免重复导出
- 界面支持**中英切换**（右上角按钮）

## 浏览器支持（实测）

| 浏览器 | 状态 | 说明 |
|---|---|---|
| Chrome / Edge（桌面版） | 完整可用 | 原生目录访问、跨会话记住目录、一次选文件夹批量写入 |
| Firefox（桌面版） | 可用（降级） | 走经典文件夹选择降级通道：每次会话重选目录、导出为逐张下载 |
| Safari（macOS） | 可用（降级） | 同上 |
| Opera / 其他 Chromium 系 | 完整可用 | 与 Chrome 同引擎 |
| 移动端浏览器 | 可用（降级） | 同降级通道 |

「降级」不是残废：浏览、预览、收藏、筛选、排序、单张/批量导出**全部可用**，只有两件事是降级模式做不到的——跨会话记住目录、一次选文件夹批量写入（降级导出=浏览器逐张下载，功能等价只是多几个弹窗）。

## 怎么用

### 路线 A：在线版（推荐，什么都不用下载）

1. 用 **Chrome 或 Edge** 打开在线版：**<https://chakbing.github.io/gta6-photo-tool/>**
2. 页面中间有个粉色大按钮「**连接存档目录**」，点它
3. 在弹出的窗口里找到你的存档，选中里面的 `storage` 文件夹，点「选择文件夹」
4. 照片就出来了：点照片看大图，勾选后点底部「导出当前 N」
5. 选错了文件夹？相册会是空的，点顶部「更换」重选
6. 找不到存档在哪？工具空态里有「找不到存档目录？」四步指引

### 路线 B：下载到本地（断网也能用）

1. 点本页右上角绿色的 **`Code`** 按钮 → **`Download ZIP`**
2. 解压下载的 zip
3. 双击解压出来的 `index.html`，之后的步骤同路线 A

> 直接在 GitHub 页面上点 `index.html` 只会看到源码，不会运行——必须下载解压后双击。

存档目录结构（相对路径，跨机通用）：

```
<存档根目录>/data/<一串数字>/storage/
```

`storage` 里面应该有 `GA411_...` / `GA412_...` / `GA811_...` / `GA812_...` 这些文件。**选 `storage` 这一层，不是它的上一层。**

## 重要说明

- **每次打开都要重新授权？** Chrome/Edge **122 起**的授权弹窗里有**「允许每次访问」**选项，勾选后浏览器会记住，以后免授权；旧版浏览器每次会话需要授权一次——这是浏览器的安全模型，不是工具的问题。
- **本地版和在线版的数据不互通**：浏览器本地存储按源（origin）隔离，`file://` 和 `https://xxx.github.io` 是两个不同的源。收藏和目录记忆各存一份，目录也要各选一次。
- **收藏存在浏览器里**：数据在这个浏览器的 IndexedDB 中，清浏览器数据会丢。要长期留底，请用「导出」存到自己的文件夹。
- **不联网、不上传**：照片只在你的浏览器和你的磁盘之间流动，工具没有服务器，也不会把照片发到任何地方。
- 数据实测：针对 960×536（横版）和 536×536（方形）两种槽位；未发现游戏存档会产出「高>宽」的竖版照片，所以筛选器只有横版/方形两档。

## 格式要点（实测）

- 槽位文件头是 `ASAV`（十六进制 `41534156`），JPEG 数据固定从偏移 `396`（0x18C）开始
- JPEG 边界：`FF D8 FF` 起，到最后一个 `FF D9` 止
- 槽位尾部零填充区里嵌有 JSON 元数据，含游戏内拍摄时间、宽高、uid 等；「最新」排序用的就是游戏内时间
- Chrome/Edge 里 `Uint8Array.indexOf(Uint8Array)` 不可靠，必须逐字节扫 `FFD8FF`
- `file://` 下 `isSecureContext === true`，`showDirectoryPicker` 可用

## 作者与许可

Made by **chakbing** · <https://github.com/chakbing>

代码采用 [MIT License](LICENSE)。

## 免责声明

本项目是**非官方、非商业的个人粉丝项目**，与 Rockstar Games、Take-Two Interactive 及其子公司**无任何关联、背书或赞助关系**。

Grand Theft Auto、GTA、GTA VI、Vice City、Leonida 及相关名称、标识均为各自权利人的商标。本项目不包含、也不分发任何 Rockstar 的游戏文件、贴图、音乐、字体或官方素材；界面中的文字、星级与图标均为代码自绘，仅用于功能表达。

使用本项目需自行持有合法的游戏副本，并遵守当地法律与游戏服务条款。

---

<a id="english"></a>

# Vice City Photo Album

A single-file web tool that extracts and exports the in-game phone photos from GTA VI fan-port save folders (VODKA / LarpCity line), as original JPGs — no re-encoding, no quality loss.

Pure frontend: one HTML file, zero dependencies, no build step, no backend. Nothing to install.

**Don't want to download anything? [Open the hosted version here](https://chakbing.github.io/gta6-photo-tool/) →**

![Album UI (English)](docs/ui.en.jpg)

## What it does

- Scans a save's `storage` folder for photo slot files (`GA411_` / `GA412_` / `GA811_` / `GA812_` prefixes)
- Carves the embedded original JPEG out of each slot (byte-for-byte, highest possible fidelity)
- Preview, landscape/square filters, sort by in-game shot time or by name
- Multi-select + select-all + batch export to a folder of your choice (one dialog, once)
- **Favorites**: keep the original JPG bytes inside your browser — they survive save switches and restarts
- **Exported badge**: photos you've exported through this tool get a small tag, so you don't export twice

## Browser support (tested)

| Browser | Status | Notes |
|---|---|---|
| Chrome / Edge (desktop) | Full | Native folder access, remembered across visits, batch export to a folder in one dialog |
| Firefox (desktop) | Works (degraded) | Classic folder-picker fallback: re-pick the folder each session, exports arrive as individual downloads |
| Safari (macOS) | Works (degraded) | Same fallback path |
| Opera / other Chromium | Full | Same engine as Chrome |
| Mobile browsers | Works (degraded) | Same fallback path |

"Degraded" means everything works — browsing, previews, favorites, filters, sorting, single/batch export — except two things only modern Chromium can do: remembering the folder across sessions, and writing exports straight into a folder you pick once (degraded export = sequential downloads, which browsers handle fine).

## How to use

### Route A: hosted version (recommended, nothing to download)

1. Open the hosted version in **Chrome or Edge**: **<https://chakbing.github.io/gta6-photo-tool/>**
2. Click the big pink **Connect save folder** button in the middle of the page
3. In the picker, find your save and select the `storage` folder inside it, then click Select Folder
4. That's it: click a photo to view it large, tick the ones you want, hit **Export current N**
5. Picked the wrong folder? The album will be empty — hit Change at the top and re-pick
6. Not sure where the save lives? The empty state has a collapsed "Can't find it?" 4-step guide

### Route B: download and run locally (works offline)

1. Click the green **`Code`** button at the top right of this page → **`Download ZIP`**
2. Unzip the archive
3. Double-click the extracted `index.html`, then follow Route A

> Clicking `index.html` here on GitHub only shows the source code — it does not run. Download, unzip, then double-click.

Save folder layout (relative path, works on any machine):

```
<save root>/data/<numeric id>/storage/
```

You should see files like `GA411_...` / `GA412_...` / `GA811_...` / `GA812_...` inside. **Pick the `storage` folder itself, not its parent.**

## Good to know

- **Asked to re-authorize every time you open the tool?** From Chrome/Edge 122, the permission popup offers **"Allow on every visit"** — tick it and the browser remembers, no more prompts. Older versions ask once per session; that's the browser's security model, not a bug.
- **Local and hosted versions don't share data.** Browser storage is per-origin: `file://` and `https://…github.io` are different origins, so favorites and the remembered folder are separate — pick the folder again, once, per version.
- **Favorites live in your browser** (IndexedDB). Clearing browser data clears them. For a durable backup, use Export.
- **No network.** Photos only move between your browser and your disk. The tool has no server and uploads nothing.
- Data notes: slots are 960×536 (landscape) and 536×536 (square); no evidence the save format ever produces portrait shots, so there is no portrait filter.

## Format notes (from hands-on analysis)

- Slot files start with an `ASAV` header (`41534156`); JPEG data starts at offset `396` (0x18C)
- JPEG extent: from the first `FF D8 FF` to the last `FF D9`
- A JSON blob (in-game shoot time, dimensions, uid) sits in the zero-padding tail after the JPEG — the "newest" sort uses the in-game time
- In Chrome/Edge, `Uint8Array.indexOf(Uint8Array)` is unreliable — scan for `FFD8FF` byte by byte
- On `file://`, `isSecureContext === true`, so `showDirectoryPicker` is available

## Author & license

Made by **chakbing** · <https://github.com/chakbing>

Code under the [MIT License](LICENSE).

## Disclaimer

This is an **unofficial, non-commercial fan project**, not affiliated with, endorsed by, or sponsored by Rockstar Games, Take-Two Interactive, or any subsidiaries.

Grand Theft Auto, GTA, GTA VI, Vice City, Leonida and related names/marks are trademarks of their respective owners. This project does not include or distribute any Rockstar game files, textures, music, fonts, or official assets; all visuals in the UI are drawn in code.

Use requires a legitimately owned copy of the game, and compliance with local law and the game's terms of service.
