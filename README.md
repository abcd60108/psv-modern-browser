# PSV 現代瀏覽器（自製 .vpk）

[繁體中文](#繁體中文) · [简体中文](#简体中文) · [English](#english)

## 繁體中文

PS Vita 自製現代瀏覽器改版 **VitaSurf MuseMod v24**，目標是支援網頁、網頁播放器與多語言。`.vpk` 放在 GitHub Releases，可直接下載安裝。PSV 資訊的版本跟版號對應：v24 顯示 24.00。

> ⚠️ **會當機版本，不要裝**：v19、v20、v21 在真實 PSV 開機當機（C2-12828-1）。請用 **v22 或更新**。其他版本沒有證據會這樣當機。

| 版本 | 狀態 |
|---|---|
| v19 | ❌ 會當機，不要裝 |
| v20 | ❌ 會當機，不要裝 |
| v21 | ❌ 會當機，不要裝 |
| v22+ | ✅ 修復版，請用這個 |

### 功能
- PSV 自製 `.vpk`，用 VitaShell 安裝
- 現代瀏覽器：HTTP/HTTPS、HTTP/2、JavaScript（QuickJS）、WebAssembly、CSS、圖片、連結、表單、Cookie、書籤、歷史、下載、多視窗、檔案瀏覽、設定與縮放
- 網頁播放器：MP4、MP3、AAC、WAV（主機解碼器），WebM/Ogg（VP8/VP9/Opus/Vorbis，依上游支援），含 Media Source Extensions
- 多語言首頁：繁體中文、简体中文、English、日本語，大按鈕切換；預設 Accept-Language 以繁體中文優先
- 首頁快捷：Google 搜尋、YouTube、中文維基百科、網頁播放器測試影片
- 電腦版／手機版切換（選單與設定，四語，保存，切換重新載入）：手機版 PSV 身分；電腦版桌面身分、1280 寬版面
- 本地時間同步：Asia/Taipei 跟系統時區，JS Date 跟著；設定／工具可和網路時間比對
- 當機修復：記憶體退回安全預算（快取 24 MB、JS 96 MB 封頂 128、堆積保留 32 MB），不要超過
- 按鍵與觸控操作，960×544

### 已知限制
- PSV 只有 512 MB 記憶體、CPU 有限，大型網站可能慢、載不完或當機
- 全部網頁盡量支援，**不能保證全部網站都能開或顯示正確**
- DRM 影片（例如 Netflix）不播
- Alpha 軟體；本改版尚未在真實 PSV 上實測，首頁語言切換不會保存（每次開啟預設繁體中文首頁）

### 下載與安裝
1. 從本儲存庫的 **Releases** 下載 `VitaSurf-MuseMod-v24.vpk`。
2. PSV 需要 HENkaku 或 Ensō，並安裝 VitaShell。
3. 在 HENkaku 設定打開 **Enable Unsafe Homebrew**。
4. 把 `.vpk` 複製到 PSV 的 `ux0:`（USB 或 FTP）。
5. 在 VitaShell 開啟 `.vpk` 並確認安裝。Title ID 為 `VSRF00001`，會覆蓋上游 VitaSurf 安裝，保留 `ux0:data/VitaSurf` 資料。

### 實測狀態
- 已檢查：原始碼功能存在、四種首頁語言連結與搜尋／播放器入口、`.vpk` 封裝內容（發布版以 Release 附件的 SHA-256 為準）。
- 未實測：尚未在真實 PSV 安裝、開網頁、播放 YouTube／MP4／WebM；這些要等真機回報，不能宣稱全部網站都正常。

### 上游與授權
本改版以 VitaSurf（NetSurf 的 PS Vita 移植）為基礎，GPL-2.0。
上游：https://github.com/Breezyslasher/VitaSurf
NetSurf：https://www.netsurf-browser.org/
我們的修改（多語言首頁、Accept-Language 預設、名稱）以 patch 形式附在本儲存庫；編譯方式照上游 README 的 Building 章節，使用 VitaSDK。

---

## 简体中文

PS Vita 自制现代浏览器改版 **VitaSurf MuseMod v24**，目标是支持网页、网页播放器与多语言。`.vpk` 放在 GitHub Releases，可直接下载安装。PSV 信息的版本跟版号对应：v24 显示 24.00。

> ⚠️ **会崩溃版本，不要装**：v19、v20、v21 在真实 PSV 开机崩溃（C2-12828-1）。请用 **v22 或更新**。其他版本没有证据会这样崩溃。

| 版本 | 状态 |
|---|---|
| v19 | ❌ 会崩溃，不要装 |
| v20 | ❌ 会崩溃，不要装 |
| v21 | ❌ 会崩溃，不要装 |
| v22+ | ✅ 修复版，请用这个 |

### 功能
- PSV 自制 `.vpk`，用 VitaShell 安装
- 现代浏览器：HTTP/HTTPS、HTTP/2、JavaScript（QuickJS）、WebAssembly、CSS、图片、链接、表单、Cookie、书签、历史、下载、多窗口、文件浏览、设置与缩放
- 网页播放器：MP4、MP3、AAC、WAV（主机解码器），WebM/Ogg（VP8/VP9/Opus/Vorbis，依上游支持），含 Media Source Extensions
- 多语言首页：繁體中文、简体中文、English、日本語，大按钮切换；默认 Accept-Language 以繁体中文优先
- 首页快捷：Google 搜索、YouTube、中文维基百科、网页播放器测试视频
- 电脑版／手机版切换（菜单与设置，四语，保存，切换重新载入）：手机版 PSV 身份；电脑版桌面身份、1280 宽版面
- 本地时间同步：Asia/Taipei 跟系统时区，JS Date 跟着；设置／工具可和网络时间比对
- 崩溃修复：内存退回安全预算（缓存 24 MB、JS 96 MB 封顶 128、堆保留 32 MB），不要超过
- 按键与触控操作，960×544

### 已知限制
- PSV 只有 512 MB 内存、CPU 有限，大型网站可能慢、载不完或死机
- 全部网页尽量支持，**不能保证全部网站都能打开或显示正确**
- DRM 视频（例如 Netflix）不播
- Alpha 软件；本改版尚未在真实 PSV 上实测，首页语言切换不会保存（每次打开默认繁体中文首页）

### 下载与安装
1. 从本仓库的 **Releases** 下载 `VitaSurf-MuseMod-v24.vpk`。
2. PSV 需要 HENkaku 或 Ensō，并安装 VitaShell。
3. 在 HENkaku 设置打开 **Enable Unsafe Homebrew**。
4. 把 `.vpk` 复制到 PSV 的 `ux0:`（USB 或 FTP）。
5. 在 VitaShell 打开 `.vpk` 并确认安装。Title ID 为 `VSRF00001`，会覆盖上游 VitaSurf 安装，保留 `ux0:data/VitaSurf` 数据。

### 实测状态
- 已检查：源代码功能存在、四种首页语言链接与搜索／播放器入口、`.vpk` 封装内容（发布版以 Release 附件的 SHA-256 为准）。
- 未实测：尚未在真实 PSV 安装、打开网页、播放 YouTube／MP4／WebM；这些要等真机回报，不能宣称全部网站都正常。

### 上游与授权
本改版以 VitaSurf（NetSurf 的 PS Vita 移植）为基础，GPL-2.0。
上游：https://github.com/Breezyslasher/VitaSurf
NetSurf：https://www.netsurf-browser.org/
我们的修改（多语言首页、Accept-Language 默认、名称）以 patch 形式附在本仓库；编译方式照上游 README 的 Building 章节，使用 VitaSDK。

---

## English

**VitaSurf MuseMod v24** is a modified PS Vita homebrew web browser aiming for modern web pages, web media playback, and a multilingual start page. The `.vpk` is downloadable from GitHub Releases. The PSV info version matches the release number: v24 shows 24.00.

> ⚠️ **Crashing versions — do not install**: v19, v20, and v21 crash on startup on a real PSV (C2-12828-1). Use **v22 or newer**. No evidence other versions crash this way.

| Version | Status |
|---|---|
| v19 | ❌ Crashes, do not install |
| v20 | ❌ Crashes, do not install |
| v21 | ❌ Crashes, do not install |
| v22+ | ✅ Fixed, use this |

### Features
- PS Vita homebrew `.vpk`, installed with VitaShell
- Modern browser: HTTP/HTTPS, HTTP/2, JavaScript (QuickJS), WebAssembly, CSS, images, links, forms, cookies, bookmarks, history, downloads, multiple windows, file browsing, settings, and zoom
- Web media player: MP4, MP3, AAC, WAV (console decoders), WebM/Ogg (VP8/VP9/Opus/Vorbis, as supported upstream), including Media Source Extensions
- Multilingual start page: 繁體中文, 简体中文, English, 日本語 with large touch targets; default Accept-Language prefers Traditional Chinese
- Start-page shortcuts: Google Search, YouTube, Wikipedia, and a web-player test video
- Desktop/mobile site switching (menu + settings, four languages, persisted, reloads): mobile PSV identity; desktop identity, 1280-wide layout
- Local time sync: Asia/Taipei system zone, JS Date follows; compare with network time in Settings/Tools
- Crash fix: memory back to safe budgets (24 MB cache, JS 96 MB capped 128, 32 MB heap reserve), never exceed
- Button and touch controls at 960×544

### Known limits
- The Vita has 512 MB of RAM and a limited CPU; large sites may be slow, fail to finish loading, or crash
- As many websites as possible are supported, but **not every website is guaranteed to load or render correctly**
- DRM video (for example Netflix) does not play
- Alpha software; this modified build has not yet been tested on a real PSV, and the start-page language choice is not persisted (it opens on the Traditional Chinese page)

### Download and install
1. Download `VitaSurf-MuseMod-v24.vpk` from this repository's **Releases**.
2. Your Vita needs HENkaku or Ensō and VitaShell.
3. Turn on **Enable Unsafe Homebrew** in HENkaku Settings.
4. Copy the `.vpk` to `ux0:` on the Vita (USB or FTP).
5. Open the `.vpk` in VitaShell and confirm installation. Title ID `VSRF00001` replaces an upstream VitaSurf install and keeps `ux0:data/VitaSurf` data.

### Testing status
- Checked: feature code is present, all four start-page language links and the search/player entries exist, and the `.vpk` package contents are inspected (use the Release asset SHA-256 for the published file).
- Not tested: installation, web browsing, and YouTube/MP4/WebM playback on a real PSV. Those need real-device feedback; this is not a claim that every website works.

### Upstream and licence
Based on VitaSurf, a PS Vita port of NetSurf, GPL-2.0.
Upstream: https://github.com/Breezyslasher/VitaSurf
NetSurf: https://www.netsurf-browser.org/
Our changes (multilingual start page, default Accept-Language, app name) are included as a patch in this repository; build with VitaSDK following the upstream README's Building section.

---

## 操作 / 操作 / Controls

繁體中文：方向鍵移動焦點，○／✕ 確認（依主機設定），△ 輸入網址或搜尋，□ 重新整理，L／R 上一頁／下一頁，左搖桿捲動，右搖桿移動指標，Start 開選單（書籤、歷史、下載、視窗、縮放、設定），Select 切換指標模式，觸控點按／拖動／雙指縮放，Select+Start 離開。

简体中文：方向键移动焦点，○／✕ 确认（依主机设置），△ 输入网址或搜索，□ 刷新，L／R 上一页／下一页，左摇杆滚动，右摇杆移动指针，Start 开菜单（书签、历史、下载、窗口、缩放、设置），Select 切换指针模式，触控点按／拖动／双指缩放，Select+Start 退出。

English: D-pad moves focus; Cross/Circle activates (per console setting); Triangle enters an address or search; Square reloads; L/R back/forward; left stick scrolls; right stick moves the pointer; Start opens the menu (bookmarks, history, downloads, windows, zoom, settings); Select toggles pointer mode; touch to tap, drag and pinch-zoom; Select+Start quits.

## 編譯 / 编译 / Build

繁體中文：需要 VitaSDK。先安裝 vdpm 套件並初始化子模組，再依上游 `.github/workflows/build.yml` 順序執行 `scripts/build-*.sh`，最後用 VitaSDK toolchain 以 CMake 建置，產出 `.vpk`。我們的修改見 `musemod.patch`。

简体中文：需要 VitaSDK。先安装 vdpm 套件并初始化子模块，再依上游 `.github/workflows/build.yml` 顺序执行 `scripts/build-*.sh`，最后用 VitaSDK toolchain 以 CMake 构建，产出 `.vpk`。我们的修改见 `musemod.patch`。

English: Requires VitaSDK. Install the vdpm packages, initialise submodules, run `scripts/build-*.sh` in the order used by upstream `.github/workflows/build.yml`, then build with CMake and the VitaSDK toolchain to produce the `.vpk`. See `musemod.patch` for our changes.

## v2 更新（繁體中文）

- 真機回報：Google 搜尋進驗證頁、驗證方框空白、字被切掉。預設搜尋改 **Bing**（首頁搜尋框、△ 搜尋、快捷），不用驗證；Google 保留選用連結，可能要驗證。
- Google 驗證說明加進首頁：等載完點方框、空白等幾秒或重新整理、雙指縮小或 Zoom 回 100%、Settings 開 Phone layouts／試 Ask for mobile sites。驗證不一定能完成，這個引擎可能跑不完 Google 驗證，不保證。
- 預設縮放 100%、手機版面開，頁面較合 960×544。舊設定可能覆蓋，請在 Start 選單把 Zoom 改回 100%。
- 主選單與設定選單多語言：繁體中文（預設）／简体中文／English／日本語，設定第一列「語言」切換，保存在 `ux0:data/VitaSurf/language`，重開一樣。Widevine 下載列等少數文字仍英文。
- v2 尚未在真實 PSV 實測；全部網站不能保證，DRM 影片不播。

## v2 更新（简体中文）

- 真机回报：Google 搜索进验证页、验证方框空白、字被切掉。默认搜索改 **Bing**（首页搜索框、△ 搜索、快捷），不用验证；Google 保留选用链接，可能要验证。
- Google 验证说明加进首页：等载完点方框、空白等几秒或刷新、双指缩小或 Zoom 回 100%、Settings 开 Phone layouts／试 Ask for mobile sites。验证不一定能完成，这个引擎可能跑不完 Google 验证，不保证。
- 默认缩放 100%、手机版面开，页面较合 960×544。旧设置可能覆盖，请在 Start 菜单把 Zoom 改回 100%。
- 主菜单与设置菜单多语言：繁體中文（默认）／简体中文／English／日本語，设置第一列「语言」切换，保存在 `ux0:data/VitaSurf/language`，重开一样。Widevine 下载列等少数文字仍英文。
- v2 尚未在真实 PSV 实测；全部网站不能保证，DRM 视频不播。

## v2 changes (English)

- Real-device report: Google search landed on a verification page, empty checkbox, text cut off. Default search is now **Bing** (start-page search box, Triangle search, shortcut), no verification; Google stays as an optional link and may ask to verify.
- Google verification help added to the start page: let it load, tap the checkbox, wait/reload if empty, pinch out or Zoom back to 100%, Phone layouts on / try Ask for mobile sites in Settings. Verification may not complete; this engine may not finish Google verification. No guarantee.
- Default zoom 100% with phone layouts, fitting 960x544 better. Old saved settings may override; set Zoom back to 100% in the Start menu.
- Main menu and Settings are multilingual: Traditional Chinese (default) / Simplified Chinese / English / Japanese. Switch with the first Settings row, "Language"; saved in `ux0:data/VitaSurf/language`. A few strings (e.g. the Widevine download row) remain English.
- v2 is not yet tested on a real PSV; not every website is guaranteed, DRM video does not play.

## v3 更新（繁體中文）
- 修 Google 驗證碼白畫面：`visibility:hidden` 的 iframe 以前不建立載入描述，reCAPTCHA 挑戰框先隱藏後顯示時就成了永遠空白的白框；v3 讓隱藏 iframe 也載入，顯示時有內容可點。
- 主選單／設定多語言、Bing 搜尋維持 v2（主選單繁體中文已在 PSV 確認）。
- v3 尚未在真實 PSV 實測 Google 驗證；驗證能否完成要真機確認，不能保證。全部網站不能保證，DRM 影片不播。

## v3 更新（简体中文）
- 修 Google 验证码白画面：`visibility:hidden` 的 iframe 以前不建立加载描述，reCAPTCHA 挑战框先隐藏后显示时就成了永远空白的白框；v3 让隐藏 iframe 也加载，显示时有内容可点。
- 主菜单／设置多语言、Bing 搜索维持 v2（主菜单繁体中文已在 PSV 确认）。
- v3 尚未在真实 PSV 实测 Google 验证；验证能否完成要真机确认，不能保证。全部网站不能保证，DRM 视频不播。

## v3 update (English)
- Fixes the Google captcha white screen: `visibility:hidden` iframes got no load descriptor, so reCAPTCHA's challenge frame, hidden first and shown later, stayed a blank white box that never loaded. v3 loads hidden iframes so the challenge has content when shown.
- Multilingual menus/settings and Bing search from v2 are unchanged (Traditional Chinese main menu confirmed on a real PSV).
- v3 Google verification is not yet tested on a real PSV; completion is not guaranteed. Not all websites are guaranteed; DRM video does not play.

## v4 更新（繁體中文）
- v3 真機仍白。v4 再修驗證碼白畫面：挑戰框在 absolute/fixed 容器裡，舊重繪矩形用頁面座標算、落在畫面外，載好的內容沒重畫到顯示位置；v4 這類 iframe 改全視窗重繪，顯示時先把 iframe 尺寸同步成 box 尺寸再畫。診斷寫入 `ux0:data/VitaSurf/log.txt`（Tools 的 Log 可看，只記 host/path，不記 query token）。
- 主選單／設定多語言（繁體預設）、Bing 搜尋、播放器／首頁維持。
- v4 尚未在真實 PSV 實測 Google 驗證；能否完成要真機確認，不能保證。全部網站不能保證，DRM 影片不播。

## v4 更新（简体中文）
- v3 真机仍白。v4 再修验证码白画面：挑战框在 absolute/fixed 容器里，旧重绘矩形用页面坐标算、落在画面外，载好的内容没重画到显示位置；v4 这类 iframe 改全视窗重绘，显示时先把 iframe 尺寸同步成 box 尺寸再画。诊断写入 `ux0:data/VitaSurf/log.txt`（Tools 的 Log 可看，只记 host/path，不记 query token）。
- 主菜单／设置多语言（繁体默认）、Bing 搜索、播放器／首页维持。
- v4 尚未在真实 PSV 实测 Google 验证；能否完成要真机确认，不能保证。全部网站不能保证，DRM 视频不播。

## v4 update (English)
- v3 was still white on a real PSV. v4 fixes the captcha white screen again: the challenge frame sits in an absolute/fixed container, and the old redraw rectangle was computed in page coordinates, landing off screen, so loaded content was never repainted where it shows. v4 repaints the whole window for such iframes and syncs the iframe size to its box before painting. Diagnostics go to `ux0:data/VitaSurf/log.txt` (Tools > Log; host/path only, no query tokens).
- Multilingual menus/settings (Traditional Chinese default), Bing search, player/home pages unchanged.
- v4 Google verification is not yet tested on a real PSV; completion is not guaranteed. Not all websites are guaranteed; DRM video does not play.

## v5 更新（繁體中文）
- 修語言無法切換（卡在简体中文）：切換時先清空語言檔再讀舊值，永遠存回简体。v5 先讀再寫，語言列點一下或按確認鍵依序切換繁體中文→简体中文→English→日本語，立即生效並保存。設定說明文字換行留邊距，不被右邊切掉。v4 Google 驗證已真機確認正常。v5 語言切換尚未真機實測。

## v5 更新（简体中文）
- 修语言无法切换（卡在简体中文）：切换时先清空语言档再读旧值，永远存回简体。v5 先读再写，语言列点一下或按确认键依序切换繁體中文→简体中文→English→日本語，立即生效并保存。设置说明文字换行留边距，不被右边切掉。v4 Google 验证已真机确认正常。v5 语言切换尚未真机实测。

## v5 update (English)
- Fixes language switching stuck on Simplified Chinese: the language file was truncated before the current value was read, so Simplified was always saved again. v5 reads first, then writes; tap the language row or press confirm to cycle Traditional Chinese → Simplified Chinese → English → Japanese, applied at once and saved. Settings descriptions wrap with a margin. v4 Google verification confirmed normal on device. v5 switching not yet device-tested.

## v6 更新（繁體中文）
- 名稱改成 **VitaSurf MuseMod**：開機畫面、LiveArea 啟動圖、桌面名稱、主選單標題、結束項目（四種語言）都顯示新名稱。Title ID 與資料目錄不變，覆蓋安裝保留語言、書籤等資料。基於 VitaSurf / NetSurf 的標示保留。
- v4 Google 驗證已真機確認正常、v5 語言切換修復、選單多語言、Bing 搜尋維持。v6 改名尚未真機實測。

## v6 更新（简体中文）
- 名称改成 **VitaSurf MuseMod**：开机画面、LiveArea 启动图、桌面名称、主菜单标题、退出项目（四种语言）都显示新名称。Title ID 与数据目录不变，覆盖安装保留语言、书签等数据。基于 VitaSurf / NetSurf 的标示保留。
- v4 Google 验证已真机确认正常、v5 语言切换修复、菜单多语言、Bing 搜索维持。v6 改名尚未真机实测。

## v6 update (English)
- Renamed to **VitaSurf MuseMod** everywhere the user sees it: splash screen, LiveArea startup image, bubble title, main menu header and Quit item in all four languages. Title ID and data directory unchanged, so upgrading keeps language, bookmarks and other data. Based-on VitaSurf / NetSurf credit kept.
- v4 Google verification confirmed normal on device, v5 language-switch fix, multilingual menus and Bing search unchanged. v6 rename not yet device-tested.
