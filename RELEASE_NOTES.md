# VitaSurf MuseMod v27

Asset: `VitaSurf-MuseMod-v27.vpk`
Size: 22032419 bytes (21.0 MiB)
SHA-256: c70723c30d6b7ff4018291cad47684cce36cafe23820d392fdd94f016c3febf3

## 繁體中文
- Google 登入（PSV 身分）：JS Date/Intl 時區改跟 PSV 系統時鐘設定一致（原本 libc 預設 UTC，頁面看到 UTC、裝置與 IP 是 UTC+8，指紋不一致，Google 支援頁判 JS/瀏覽器不支援）。啟動時由本地與 UTC 時鐘差推算時區，無介面、無網路時間同步。不動 v23 載入。
- 版本 **27.00**，首頁 v27，Title ID `VSRF00001` 覆蓋 v26。安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝。
- 限制：尚未在真實 PSV 實測；Google 登入未保證；全部網站不能保證，DRM 不播，Alpha。
## 简体中文
- Google 登录（PSV 身份）：JS Date/Intl 时区改跟 PSV 系统时钟设置一致（原本 libc 默认 UTC，页面看到 UTC、装置与 IP 是 UTC+8，指纹不一致）。启动时由本地与 UTC 时钟差推算时区，无界面、无网络时间同步。不动 v23 载入。
- 版本 **27.00**，首页 v27，Title ID `VSRF00001` 覆盖 v26。安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装。
- 限制：尚未真机实测；Google 登录未保证；全部网站不能保证，DRM 不播，Alpha。
## English
- Google sign-in (PSV identity): JS Date/Intl timezone now matches the PSV system clock setting (libc defaulted to UTC, so pages saw UTC while device/IP are UTC+8, a fingerprint mismatch behind Google's unsupported-browser page). Offset derived at startup from local vs UTC clock; no UI, no network time sync. v23 loading untouched.
- Version **27.00**, home v27, Title ID `VSRF00001`, installs over v26. Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:.
- Limits: not yet tested on real PSV; Google sign-in not guaranteed; not all sites guaranteed, DRM does not play, Alpha.

---

# VitaSurf MuseMod v26

Asset: `VitaSurf-MuseMod-v26.vpk`
Size: 22032162 bytes (21.0 MiB)
SHA-256: 6faae8b2a30c937d2192b6d86558797b62716627f23dd292d7930a71c3595b0b

## 繁體中文
- Google 登入＋二次驗證（PSV 身分）：驗證碼欄位（autocomplete one-time-code）用數字鍵盤、標題「輸入驗證碼」；二次驗證挑戰頁腳本預算跟登入頁一樣 60 秒（accounts.google.com／accounts.youtube.com），手機提示／簡訊／驗證器代碼流程不被腳本上限切斷。不繞過二次驗證；通行金鑰不在此裝置，Google 會走其他驗證方式。不動 v23 載入。
- 版本 **26.00**，首頁 v26，Title ID `VSRF00001` 覆蓋 v25。安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝。
- 限制：尚未在真實 PSV 實測；Google 登入未保證；全部網站不能保證，DRM 不播，Alpha。
## 简体中文
- Google 登录＋二次验证（PSV 身份）：验证码栏位（autocomplete one-time-code）用数字键盘、标题「输入验证码」；二次验证挑战页脚本预算跟登录页一样 60 秒，手机提示／短信／验证器代码流程不被脚本上限切断。不绕过二次验证；通行密钥不在此装置，Google 会走其他验证方式。不动 v23 载入。
- 版本 **26.00**，首页 v26，Title ID `VSRF00001` 覆盖 v25。安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装。
- 限制：尚未真机实测；Google 登录未保证；全部网站不能保证，DRM 不播，Alpha。
## English
- Google sign-in + 2-step verification (PSV identity): one-time-code fields get the digits keyboard with a verification-code title; 2FA challenge pages get the same 60s script budget as sign-in (accounts.google.com / accounts.youtube.com) so prompt/SMS/authenticator flows are not cut off. No 2FA bypass; no passkey on this device, Google falls back to other methods. v23 loading untouched.
- Version **26.00**, home v26, Title ID `VSRF00001`, installs over v25. Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:.
- Limits: not yet tested on real PSV; Google sign-in not guaranteed; not all sites guaranteed, DRM does not play, Alpha.

---

# VitaSurf MuseMod v25

Asset: `VitaSurf-MuseMod-v25.vpk`
Size: 22035775 bytes (21.0 MiB)
SHA-256: 2296dd2cac64666454a3d963ca6c57295fc0a63781a8c1c2812c57fc53502e53

## 繁體中文
- 修復 Google 登入深入（PSV 身分）：`navigator.languages` 原本帶 `;q=0.9` 無效值、Accept-Language 重複權重，全部修正；補齊登入頁會探測的 navigator API（permissions／storage／clipboard／vibrate／share／getGamepads，照裝置誠實回答）。不動 v23 載入（TLS、HTTP/2、timer、逾時都不改）。
- 工具選單「登入 Wi-Fi」拿掉。
- 版本 **25.00**，首頁 v25，Title ID `VSRF00001` 覆蓋 v24。安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝。
- 限制：尚未在真實 PSV 實測；Google 登入未保證；全部網站不能保證，DRM 不播，Alpha。
## 简体中文
- 修复 Google 登录深入（PSV 身份）：`navigator.languages` 原本带 `;q=0.9` 无效值、Accept-Language 重复权重，全部修正；补齐登录页会探测的 navigator API（permissions／storage／clipboard／vibrate／share／getGamepads，照装置诚实回答）。不动 v23 载入（TLS、HTTP/2、timer、超时都不改）。
- 工具菜单「登录 Wi-Fi」拿掉。
- 版本 **25.00**，首页 v25，Title ID `VSRF00001` 覆盖 v24。安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装。
- 限制：尚未真机实测；Google 登录未保证；全部网站不能保证，DRM 不播，Alpha。
## English
- Deeper Google sign-in fix (PSV identity): `navigator.languages` carried invalid `;q=0.9` values and Accept-Language duplicated weights; both fixed. Navigator APIs sign-in pages probe (permissions, storage, clipboard, vibrate, share, getGamepads) now answer honestly for this device. v23 loading untouched (no TLS, HTTP/2, timer or timeout changes).
- Tools menu "Sign in to Wi-Fi" row removed.
- Version **25.00**, home v25, Title ID `VSRF00001`, installs over v24. Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:.
- Limits: not yet tested on real PSV; Google sign-in not guaranteed; not all sites guaranteed, DRM does not play, Alpha.

---

# VitaSurf MuseMod v24

Asset: `VitaSurf-MuseMod-v24.vpk`
Size: 22034900 bytes (21.0 MiB)
SHA-256: 676c6dc49ac89f2d0d70f905fe89bd177b1ab9ef7a531f106f8d20ef63bc2cf3

## 繁體中文
- 從 v23 重新開始：v23 正常開網頁，載入方式不動（TLS、HTTP/2、timer、逾時都不改）。
- 修復 Google 登入（PSV 身分）：真機 log 有 `cannot read property 'subtle' of undefined`，crypto 在 window／self／globalThis 都放好，subtle 不為 undefined。只改 JS，不碰載入。
- 本地時間同步取消：設定／工具列、網路時間比對、TZ 強制全部移除，系統時間照舊。
- 版本 **24.00**，首頁 v24，Title ID `VSRF00001` 覆蓋 v23。安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝。
- 限制：尚未在真實 PSV 實測；Google 登入未保證；全部網站不能保證，DRM 不播，Alpha。
## 简体中文
- 从 v23 重新开始：v23 正常开网页，载入方式不动（TLS、HTTP/2、timer、超时都不改）。
- 修复 Google 登录（PSV 身份）：真机 log 有 `cannot read property 'subtle' of undefined`，crypto 在 window／self／globalThis 都放好。只改 JS，不碰载入。
- 本地时间同步取消：设置／工具行、网络时间比对、TZ 强制全部移除，系统时间照旧。
- 版本 **24.00**，首页 v24，Title ID `VSRF00001` 覆盖 v23。安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装。
- 限制：尚未真机实测；Google 登录未保证；全部网站不能保证，DRM 不播，Alpha。
## English
- Restart from v23: v23 loads pages normally, loading untouched (no TLS, HTTP/2, timer or timeout changes).
- Google sign-in fix (PSV identity): device log showed `cannot read property 'subtle' of undefined`; crypto is installed on window, self and globalThis. JS-only, loading untouched.
- Local time sync removed: Settings/Tools rows, network-time check and TZ forcing gone; system time as-is.
- Version **24.00**, home v24, Title ID `VSRF00001`, installs over v23. Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:.
- Limits: not yet tested on real PSV; Google sign-in not guaranteed; not all sites guaranteed, DRM does not play, Alpha.

---

# VitaSurf MuseMod v23

Asset: `VitaSurf-MuseMod-v23.vpk`
Size: 22032471 bytes (21.0 MiB)
SHA-256: 43e245aaa798b41bcc0d1d1dd7d38b630f87433d63a556576d2d212e47a0aeb1

## 繁體中文
- **Google 登入深入修（PSV 手機版身分，不靠切換）**：切換電腦版／身分對登入沒用，改修 PSV 本身。真實硬體值：`hardwareConcurrency=4`（四核心）、`deviceMemory=0.5`（512MB）、`maxTouchPoints=2`。登入頁 JS 錯誤寫入 log（`google-signin:` 前綴），script 60 秒預算保留。
- **切換修復**：載入中（Processing）切電腦版／手機版時，重新載入原本被擋下、看起來沒用；v23 先停止再重新載入，新版面／UA 生效。
- 全面重編全部物件，無舊檔。版本 **23.00**，首頁 v23。Title ID `VSRF00001` 覆蓋 v22 保留資料。
- 安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝。
- 限制：v23 尚未在真實 PSV 實測；Google 可能仍因指紋拒絕登入，未保證；全部網站不能保證，DRM 不播，Alpha。

## 简体中文
- **Google 登录深入修（PSV 手机版身份，不靠切换）**：切换电脑版／身份对登录没用，改修 PSV 本身。真实硬件值：`hardwareConcurrency=4`、`deviceMemory=0.5`、`maxTouchPoints=2`。登录页 JS 错误写入 log（`google-signin:` 前缀），script 60 秒预算保留。
- **切换修复**：加载中切换电脑版／手机版时重新加载原本被挡下；v23 先停止再重新加载。
- 全面重编，版本 **23.00**，首页 v23。Title ID `VSRF00001` 覆盖 v22。
- 安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装。
- 限制：v23 尚未在真实 PSV 实测；Google 可能仍因指纹拒绝登录，未保证；全部网站不能保证，DRM 不播，Alpha。

## English
- **Deeper Google sign-in fix in PSV mobile identity (no switching)**: switching desktop/identity did not help login, so PSV itself is fixed. Honest hardware values: `hardwareConcurrency=4`, `deviceMemory=0.5`, `maxTouchPoints=2`. Sign-in JS errors are logged with a `google-signin:` prefix; 60s script budget kept.
- **Switch fix**: desktop/mobile switching during Processing previously had its reload refused and looked broken; v23 stops then reloads so layout/UA change.
- Full rebuild, no stale objects. Version **23.00**, home v23. Title ID `VSRF00001`, installs over v22.
- Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:, install.
- Limits: v23 not yet tested on a real PSV; Google may still reject sign-in by fingerprint, not guaranteed; not all websites guaranteed; DRM does not play; alpha.

Upstream VitaSurf/NetSurf, GPL-2.0: https://github.com/Breezyslasher/VitaSurf

---

# VitaSurf MuseMod v22

Asset: `VitaSurf-MuseMod-v22.vpk`
Size: 22031112 bytes (21.0 MiB)
SHA-256: 93dadb96a2872f4e4c01a6f52c81ee574979a009edd4b2f8a2f096f8e5d21946

## 繁體中文
- **當機根因修復 C2-12828-1**：core dump 證實啟動時 `strlen(0x8b1a55)` 當機。舊物件未重編，option index 差 2，把 sys_colour 顏色值當 log filter 字串。v22 全面重編 NetSurf 與 Vita 物件，並加型別保護：非字串 option 不當 filter。
- v21 時間同步懶載入、breadcrumb、電腦版／手機版、本地時間同步、憑證、驗證碼、多語言、Bing、視窗、卡修復保留。版本 **22.00**，首頁 v22。Title ID `VSRF00001` 覆蓋 v21 保留資料。
- 安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝。
- 限制：v22 尚未在真實 PSV 實測，不宣稱已修好；全部網站不能保證，DRM 不播，Alpha，Google 登入未保證。

## 简体中文
- **崩溃根因修复 C2-12828-1**：core dump 证实启动时 `strlen(0x8b1a55)` 崩溃。旧对象未重编，option index 差 2，把 sys_colour 颜色值当 log filter 字符串。v22 全面重编 NetSurf 与 Vita 对象，并加类型保护。
- v21 时间同步懒加载、breadcrumb、电脑版／手机版、本地时间同步、证书、验证码、多语言、Bing、窗口、卡修复保留。版本 **22.00**，首页 v22。Title ID `VSRF00001` 覆盖 v21 保留数据。
- 安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装。
- 限制：v22 尚未在真实 PSV 实测，不宣称已修好；全部网站不能保证，DRM 不播，Alpha，Google 登录未保证。

## English
- **Crash root-cause fix C2-12828-1**: the core dump shows startup crashing in `strlen(0x8b1a55)`. A stale object had an option index off by two and treated a sys_colour value as the log-filter string. v22 clean-rebuilds all NetSurf and Vita objects and adds a type guard.
- v21 lazy time sync, breadcrumbs, desktop/mobile switching, local time sync, certificates, captcha, multilingual UI, Bing, windows, lag fix kept. Version **22.00**, home v22. Title ID `VSRF00001`, installs over v21 keeping data.
- Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:, install.
- Limits: v22 not yet tested on a real PSV, not claimed fixed; not all websites guaranteed; DRM does not play; alpha; Google login not guaranteed.

Upstream VitaSurf/NetSurf, GPL-2.0: https://github.com/Breezyslasher/VitaSurf

---

# VitaSurf MuseMod v21 ❌ 會當機，不要裝 / 会崩溃，不要装 / Crashes, do not install

Asset: `VitaSurf-MuseMod-v21.vpk`
Size: 22031751 bytes (21.0 MiB)
SHA-256: 824fc24e4e1ac32faf05de9c4dd5d57edc6f21d44564ee1358d4d283c271ed74

## 繁體中文
- **當機修復深入版 C2-12828-1**：v20 退回安全記憶體仍當機。v21 查 v19 新程式：時間同步改懶載入（選單／設定標籤不再每次查網路時間，按下才查、失敗有保護），時區偏移夾在合理範圍、TZ 在記錄開啟後才設定，選單槽位與多語言字串加邊界保護。
- **啟動記錄**：每個初始化階段與選單／設定開啟都同步寫 `ux0:data/VitaSurf/log.txt`（breadcrumb），再當機可看最後階段。
- 電腦版／手機版切換、本地時間同步、憑證、驗證碼、多語言、Bing、視窗、卡修復、無橫幅圈圈會動無 X 保留。版本 **21.00**，首頁 v21。Title ID `VSRF00001` 覆蓋 v20 保留資料。
- 安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝。
- 限制：v21 尚未在真實 PSV 實測，不宣稱已修好；全部網站不能保證，DRM 不播，Alpha，Google 登入未保證。再當機請傳 log.txt。

## 简体中文
- **崩溃修复深入版 C2-12828-1**：v20 退回安全内存仍崩溃。v21 查 v19 新程序：时间同步改懒加载（菜单／设置标签不再每次查网络时间，按下才查、失败有保护），时区偏移夹在合理范围、TZ 在记录开启后才设置，菜单槽位与多语言字符串加边界保护。
- **启动记录**：每个初始化阶段与菜单／设置开启都同步写 `ux0:data/VitaSurf/log.txt`（breadcrumb），再崩溃可看最后阶段。
- 电脑版／手机版切换、本地时间同步、证书、验证码、多语言、Bing、窗口、卡修复保留。版本 **21.00**，首页 v21。Title ID `VSRF00001` 覆盖 v20 保留数据。
- 安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装。
- 限制：v21 尚未在真实 PSV 实测，不宣称已修好；全部网站不能保证，DRM 不播，Alpha，Google 登录未保证。再崩溃请传 log.txt。

## English
- **Deeper crash fix C2-12828-1**: v20 still crashed after safe memory budgets. v21 audits v19 code: time sync is lazy (menu/settings labels no longer query network time on every draw; only on press, guarded), timezone offset clamped, TZ set after the log opens, menu slots and i18n strings bounds-checked.
- **Startup breadcrumbs**: every init stage and menu/settings open is synchronously logged to `ux0:data/VitaSurf/log.txt`, so a further crash shows the last stage.
- Desktop/mobile switching, local time sync, certificates, captcha, multilingual UI, Bing, windows, lag fix kept. Version **21.00**, home v21. Title ID `VSRF00001`, installs over v20 keeping data.
- Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:, install.
- Limits: v21 not yet tested on a real PSV, not claimed fixed; not all websites guaranteed; DRM does not play; alpha; Google login not guaranteed. If it crashes again, send log.txt.

Upstream VitaSurf/NetSurf, GPL-2.0: https://github.com/Breezyslasher/VitaSurf

---

# VitaSurf MuseMod v20 ❌ 會當機，不要裝 / 会崩溃，不要装 / Crashes, do not install

Asset: `VitaSurf-MuseMod-v20.vpk`
Size: 22030332 bytes (21.0 MiB)
SHA-256: ec2a17db9a9e94b31b42fd4cb8caa292c1882b87d331004053156792f7b2809d

## 繁體中文
- **當機修復 C2-12828-1**：v19 記憶體加太多，真機當機。v20 退回安全 v18 預算：堆積 176 MB／保留 32 MB、記憶體快取 24 MB、fetchers 24／每主機 6、JS 96 MB 封頂 128 MB。舊 v19 設定也會被夾回安全值，記憶體不要超過。
- 電腦版／手機版切換、本地時間同步保留；憑證、驗證碼、多語言、Bing、視窗、卡修復、無橫幅圈圈會動無 X 維持。
- 版本 **20.00**，首頁 v20。Title ID `VSRF00001` 覆蓋 v19 保留資料。
- 安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝。
- 限制：v20 尚未在真實 PSV 實測；全部網站不能保證，DRM 不播，Alpha，Google 登入未保證。

## 简体中文
- **崩溃修复 C2-12828-1**：v19 内存加太多，真机崩溃。v20 退回安全 v18 预算：堆 176 MB／保留 32 MB、内存缓存 24 MB、fetchers 24／每主机 6、JS 96 MB 封顶 128 MB。旧 v19 设置也会被夹回安全值，内存不要超过。
- 电脑版／手机版切换、本地时间同步保留；证书、验证码、多语言、Bing、窗口、卡修复维持。
- 版本 **20.00**，首页 v20。Title ID `VSRF00001` 覆盖 v19 保留数据。
- 安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装。
- 限制：v20 尚未在真实 PSV 实测；全部网站不能保证，DRM 不播，Alpha，Google 登录未保证。

## English
- **Crash fix C2-12828-1**: v19 raised memory budgets and crashed on device. v20 returns to safe v18 budgets: 176 MB heap / 32 MB reserve, 24 MB memory cache, 24 fetchers (6/host), JS 96 MB capped at 128 MB. Saved v19 settings are clamped back; memory must not exceed.
- Desktop/mobile switching and local time sync kept; certificates, captcha, multilingual UI, Bing, windows, lag fix unchanged.
- Version **20.00**, home v20. Title ID `VSRF00001`, installs over v19 keeping data.
- Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:, install.
- Limits: v20 not yet tested on a real PSV; not all websites guaranteed; DRM does not play; alpha; Google login not guaranteed.

Upstream VitaSurf/NetSurf, GPL-2.0: https://github.com/Breezyslasher/VitaSurf

---

# VitaSurf MuseMod v19 ❌ 會當機，不要裝 / 会崩溃，不要装 / Crashes, do not install

Asset: `VitaSurf-MuseMod-v19.vpk`
Size: 22030420 bytes (21.0 MiB)
SHA-256: cd211b2672866707bb98b9d4bd0a56e3daabb89ba431b5e112210e9726279f6e

## 繁體中文
- **電腦版／手機版切換**：主選單「網站版面：手機版／電腦版」與設定 > 頁面「電腦版／手機版」，四語、保存、切換重新載入目前頁面。預設手機版 PSV 身分（Google 登入照 PSV 修不變）；電腦版用桌面身分 `Mozilla/5.0 (X11; Linux x86_64) VitaSurf MuseMod`、Sec-CH-UA-Mobile ?0、1280 CSS 寬版面縮放符合螢幕，navigator 一致。
- **本地時間同步**：本地時間跟系統時區（Asia/Taipei UTC+8），JS Date／Intl 跟著（之前跟 UTC）。設定 > 網路與工具「本地時間同步」顯示本地時間、時區、和網路時間差秒數；差太多會警告，時鐘不準憑證會失效。程式不能直接改系統時鐘，校正去 PSV 設定 > 日期與時間 > 透過網際網路設定。
- **記憶體加一點、不要超過**：堆積保留 32→24 MB（堆積多約 8 MB，備用 176→192 MB）、記憶體快取 24→32 MB（圖片約 6→8 MB）、fetchers 24→32／每主機 6→8、JS 上限 96→112 MB 起（封頂 160 MB）。全部有硬上限，壓力時先回收，不超過 PSV 512 MB。載入要順。
- 版本 **19.00**，首頁 v19。憑證、驗證碼、多語言、Bing、視窗、卡修復、無橫幅圈圈會動無 X 維持。Title ID `VSRF00001` 覆蓋 v18 保留資料。
- 安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝。
- 限制：v19 尚未在真實 PSV 實測；全部網站不能保證，DRM 不播，Alpha，Google 登入未保證。

## 简体中文
- **电脑版／手机版切换**：主菜单「网站版面：手机版／电脑版」与设置 > 页面「电脑版／手机版」，四语、保存、切换重新载入当前页面。默认手机版 PSV 身份（Google 登录照 PSV 修不变）；电脑版用桌面身份、Sec-CH-UA-Mobile ?0、1280 CSS 宽版面缩放符合屏幕，navigator 一致。
- **本地时间同步**：本地时间跟系统时区（Asia/Taipei UTC+8），JS Date／Intl 跟着。设置 > 网络与工具「本地时间同步」显示本地时间、时区、和网络时间差秒数；差太多警告，时钟不准证书会失效。程序不能直接改系统时钟，校正去 PSV 设置 > 日期与时间 > 通过互联网设置。
- **内存加一点、不要超过**：堆保留 32→24 MB、内存缓存 24→32 MB、fetchers 24→32／每主机 6→8、JS 上限 96→112 MB 起（封顶 160 MB），全部硬上限，不超过 PSV 512 MB。
- 版本 **19.00**，首页 v19。证书、验证码、多语言、Bing、窗口、卡修复维持。Title ID `VSRF00001` 覆盖 v18 保留数据。
- 安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装。
- 限制：v19 尚未在真实 PSV 实测；全部网站不能保证，DRM 不播，Alpha，Google 登录未保证。

## English
- **Desktop / mobile site switching**: main menu "Site: Mobile/Desktop" and Settings > Pages, four languages, persisted, reloads the current page. Default mobile PSV identity (Google sign-in fix unchanged); desktop uses `Mozilla/5.0 (X11; Linux x86_64) VitaSurf MuseMod`, Sec-CH-UA-Mobile ?0, 1280 CSS layout fitted to screen, consistent navigator.
- **Local time sync**: local time follows the system zone (Asia/Taipei UTC+8); JS Date/Intl follow (previously UTC). Settings > Network and Tools show local time, zone, and offset vs network time; large offset warns (wrong clock breaks certificates). The app cannot set the system clock; correct it in PSV Settings > Date & Time > Set via Internet.
- **A little more memory, capped**: heap reserve 32→24 MB, memory cache 24→32 MB, fetchers 24→32 (8/host), JS limit from 96→112 MB capped at 160 MB. Hard caps throughout, within the PSV 512 MB.
- Version **19.00**, home v19. Certificates, captcha, multilingual UI, Bing, windows, lag fix unchanged. Title ID `VSRF00001`, installs over v18 keeping data.
- Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:, install.
- Limits: v19 not yet tested on a real PSV; not all websites guaranteed; DRM does not play; alpha; Google login not guaranteed.

Upstream VitaSurf/NetSurf, GPL-2.0: https://github.com/Breezyslasher/VitaSurf

---

# VitaSurf MuseMod v18

Asset: `VitaSurf-MuseMod-v18.vpk`
Size: 22031407 bytes (21.0 MiB)
SHA-256: d71a215e3a69f7f901ab61af59378f3815aba4e733395a1ef132f352af1e27c3

## 繁體中文
- **Google 登入照 PSV 身分修**：這不是 Firefox。瀏覽器身分預設 PSV 本身（VitaSurf MuseMod，PlayStation Vita UA），舊「要求手機網站」開關不再冒充 Chrome，升級後回到 PSV 身分；Chrome／Firefox Android 仍是設定裡的選項，不是解法。
- **登入腳本不被殺**：Google 登入頁（accounts.google.com）script 預算放寬到 60 秒，BotGuard／WebLite 檢查在慢 CPU 上能跑完，不再被 v15 的 8 秒上限中途停掉而被 Google 判不安全。證據：PSV UA 取得 WebLiteSignIn（約 945 KB），真機載入 97.8 秒。
- **憑證加入保留**：設定 > 網路「加入憑證」，CA 放 ux0:ca.pem 加入，重開後與內建 CA 一起信任；工具「憑證」看狀態與網站憑證。
- 版本顯示 **18.00**，首頁標記 v18。無橫幅、圈圈會動、無 X、驗證碼、多語言、Bing、視窗、卡修復維持。Title ID `VSRF00001`，覆蓋 v17 保留資料。
- 安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝。
- 限制：v18 尚未在真實 PSV 實測，Google 登入未保證（Google 可能仍依 JS/TLS 指紋拒絕；passkey 做不到）；全部網站不能保證，DRM 不播，Alpha。

## 简体中文
- **Google 登录照 PSV 身份修**：这不是 Firefox。浏览器身份默认 PSV 本身（VitaSurf MuseMod，PlayStation Vita UA），旧「要求手机网站」开关不再冒充 Chrome，升级后回到 PSV 身份；Chrome／Firefox Android 仍是设置里的选项，不是解法。
- **登录脚本不被杀**：Google 登录页（accounts.google.com）script 预算放宽到 60 秒，BotGuard／WebLite 检查在慢 CPU 上能跑完，不再被 v15 的 8 秒上限中途停掉而被 Google 判不安全。证据：PSV UA 取得 WebLiteSignIn（约 945 KB），真机载入 97.8 秒。
- **证书加入保留**：设置 > 网络「加入证书」，CA 放 ux0:ca.pem 加入，重开后与内置 CA 一起信任；工具「证书」看状态与网站证书。
- 版本显示 **18.00**，首页标记 v18。无横幅、圈圈会动、无 X、验证码、多语言、Bing、窗口、卡修复维持。Title ID `VSRF00001`，覆盖 v17 保留数据。
- 安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装。
- 限制：v18 尚未在真实 PSV 实测，Google 登录未保证（Google 可能仍依 JS/TLS 指纹拒绝；passkey 做不到）；全部网站不能保证，DRM 不播，Alpha。

## English
- **Google sign-in fixed for the PSV identity**: this is not Firefox. Browser identity defaults to the PSV itself (VitaSurf MuseMod, PlayStation Vita UA); the legacy "request mobile sites" switch no longer impersonates Chrome, so an upgraded install returns to the PSV identity. Chrome/Firefox Android remain Settings options, not the solution.
- **Sign-in scripts are not killed**: Google sign-in pages (accounts.google.com) get a 60s script budget so BotGuard/WebLite checks can finish on the slow CPU instead of being stopped by the v15 8s cap and judged insecure by Google. Evidence: PSV UA receives WebLiteSignIn (~945 KB); device load took 97.8s.
- **Certificates kept**: Settings > Network "Import certificate", CA at ux0:ca.pem, trusted with built-in CAs after restart; Tools "Certificate" shows status and site certificate.
- Version shows **18.00**, home pages marked v18. No banner, animated spinner, no X, captcha, multilingual UI, Bing, windows and lag fix unchanged. Title ID `VSRF00001`, installs over v17 keeping data.
- Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:, install.
- Limits: v18 not yet tested on a real PSV; Google login not guaranteed (Google may still refuse on JS/TLS fingerprint; passkeys are not possible). Not all websites guaranteed; DRM does not play; alpha.

Upstream VitaSurf/NetSurf, GPL-2.0: https://github.com/Breezyslasher/VitaSurf

---

# VitaSurf MuseMod v17

Asset: `VitaSurf-MuseMod-v17.vpk`
Size: 22031866 bytes (21.0 MiB)
SHA-256: 61ddb908785635b0687fd3033a0367b16ec5125a4e04c0db341dc5105040a6f6

## 繁體中文
- **Google 登入**：設定「瀏覽器身分」可切換 VitaSurf MuseMod／Chrome Android／Firefox Android，請求與 navigator.userAgent 一致、保存。實測證據：誠實身分 Google 給 WebLiteSignIn，Chrome/Firefox 給完整 GlifWebSignIn。登入先選 Firefox Android 再重新載入；Chrome 身分補 navigator.userAgentData。Google 仍可能因 JS/TLS 指紋拒絕，不保證登入成功。
- **憑證加入**：設定 > 網路「加入憑證」：CA 檔放 ux0:ca.pem（.crt/.der 可）按加入，驗證可解析後保存到 ux0:data/VitaSurf/custom-ca.pem，重開瀏覽器後與內建 CA 一起信任；「清除自訂憑證」移除。工具「憑證」顯示自訂 CA 狀態，點開記錄看網站憑證主體／發行者／有效期。
- 版本顯示 **17.00**，首頁標記 v17。無橫幅、圈圈會動、無 X、驗證碼、多語言、Bing、視窗、卡修復維持。Title ID `VSRF00001`，覆蓋 v16 保留資料。
- 安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝。
- 限制：v17 尚未在真實 PSV 實測，Google 登入未保證；全部網站不能保證，DRM 不播，Alpha。

## 简体中文
- **Google 登录**：设置「浏览器身份」可切换 VitaSurf MuseMod／Chrome Android／Firefox Android，请求与 navigator.userAgent 一致、保存。实测证据：诚实身份 Google 给 WebLiteSignIn，Chrome/Firefox 给完整 GlifWebSignIn。登录先选 Firefox Android 再重新加载；Chrome 身份补 navigator.userAgentData。Google 仍可能因 JS/TLS 指纹拒绝，不保证登录成功。
- **证书加入**：设置 > 网络「加入证书」：CA 文件放 ux0:ca.pem（.crt/.der 可）按加入，验证可解析后保存到 ux0:data/VitaSurf/custom-ca.pem，重开浏览器后与内置 CA 一起信任；「清除自定义证书」移除。工具「证书」显示自定义 CA 状态，点开日志看网站证书主体／发行者／有效期。
- 版本显示 **17.00**，首页标记 v17。无横幅、圈圈会动、无 X、验证码、多语言、Bing、窗口、卡修复维持。Title ID `VSRF00001`，覆盖 v16 保留数据。
- 安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装。
- 限制：v17 尚未在真实 PSV 实测，Google 登录未保证；全部网站不能保证，DRM 不播，Alpha。

## English
- **Google sign-in**: Settings "Browser identity" cycles VitaSurf MuseMod / Chrome Android / Firefox Android, applied to requests and navigator.userAgent together and persisted. Evidence: Google serves WebLiteSignIn to the honest identity and the full GlifWebSignIn flow to Chrome/Firefox. For sign-in choose Firefox Android, then reload; the Chrome identity now also provides navigator.userAgentData. Google may still refuse based on JS/TLS fingerprinting; login success is not guaranteed.
- **Certificates**: Settings > Network "Import certificate": put a CA file at ux0:ca.pem (.crt/.der also work), press to import; it is validated, saved to ux0:data/VitaSurf/custom-ca.pem, and trusted with the built-in CAs after restarting the browser. "Clear custom certificate" removes it. Tools "Certificate" shows custom CA status; tapping opens the log with the site certificate subject/issuer/validity.
- Version shows **17.00**, home pages marked v17. No banner, animated spinner, no X, captcha, multilingual UI, Bing, windows and lag fix unchanged. Title ID `VSRF00001`, installs over v16 keeping data.
- Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:, install.
- Limits: v17 not yet tested on a real PSV; Google login not guaranteed. Not all websites guaranteed; DRM does not play; alpha.

Upstream VitaSurf/NetSurf, GPL-2.0: https://github.com/Breezyslasher/VitaSurf

---

# VitaSurf MuseMod v16

Asset: `VitaSurf-MuseMod-v16.vpk`
Size: 22026450 bytes (21.0 MiB)
SHA-256: 6cc4f17ceb0df25018d14a73aa69bdfa935016e263b7469d09602884949fa10b

## 繁體中文
- **「載入中 ○ 停止腳本」橫幅不要**：忙碌橫幅整個拿掉，載入／script 時不再跳出。停止 script 仍可用 Circle／Start，script 時間上限維持，狀態列「載入中」多語言維持。
- **工具列圈圈會動**：載入時工具列右邊的圈圈保持轉動；主執行緒忙碌時由另一核心的執行緒在圈圈位置畫動畫，不再凍住。
- **X 不要**：工具列右邊 X 關閉按鈕拿掉，圈圈靠右、網址列補滿，結束在選單。舊設定存的版面也會強制更新，不會把 X 帶回來。
- 版本顯示 **16.00**，首頁標記 v16。驗證碼顯示與點擊位置、名稱、多語言、語言切換、Bing、視窗、卡修復、影片選單不閃爍維持。Title ID `VSRF00001`，覆蓋 v15 保留資料。
- 安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝。
- 限制：v16 尚未在真實 PSV 實測；全部網站不能保證，DRM 不播，Alpha。

## 简体中文
- **「载入中 ○ 停止脚本」横幅不要**：忙碌横幅整个拿掉，载入／script 时不再跳出。停止 script 仍可用 Circle／Start，script 时间上限维持，状态列「载入中」多语言维持。
- **工具列圈圈会动**：载入时工具列右边的圈圈保持转动；主线程忙碌时由另一核心的线程在圈圈位置画动画，不再冻住。
- **X 不要**：工具列右边 X 关闭按钮拿掉，圈圈靠右、网址列补满，结束在菜单。旧设置存的版面也会强制更新，不会把 X 带回来。
- 版本显示 **16.00**，首页标记 v16。验证码显示与点击位置、名称、多语言、语言切换、Bing、窗口、卡修复、影片菜单不闪烁维持。Title ID `VSRF00001`，覆盖 v15 保留数据。
- 安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装。
- 限制：v16 尚未在真实 PSV 实测；全部网站不能保证，DRM 不播，Alpha。

## English
- **No "Loading / stop script" banner**: the busy banner is removed entirely and no longer pops up during loading/script. Stopping a script still works with Circle/Start, the script time cap stays, and the multilingual "Loading" status bar stays.
- **Toolbar spinner keeps moving**: the circle at the right of the toolbar keeps spinning while loading; when the main thread is busy, a thread on another core animates it in place instead of freezing.
- **No X button**: the X close button at the right of the toolbar is removed; the spinner moves to the right end and the address bar fills the space. Quit is in the menu. A saved old layout is forced to update so X does not come back.
- Version shows **16.00**, home pages marked v16. Captcha display/tap position, name, multilingual UI, language switching, Bing, windows, lag fix, and no menu flicker during video unchanged. Title ID `VSRF00001`, installs over v15 keeping data.
- Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:, install.
- Limits: v16 not yet tested on a real PSV. Not all websites guaranteed; DRM does not play; alpha.

Upstream VitaSurf/NetSurf, GPL-2.0: https://github.com/Breezyslasher/VitaSurf

---

# VitaSurf MuseMod v15

Asset: `VitaSurf-MuseMod-v15.vpk`
Size: 22030738 bytes (21.0 MiB)
SHA-256: d873b6faa0f7118a2860bb86342dd81530c3ca45624f93ebd839108fe7cad459

## 繁體中文
- **多語言補完**：剩下的英文介面跟著所選語言（繁體中文／简体中文／English／日本語，切換立即生效）：Widevine 取得模組列、檔案選擇標題與位置、對話框（儲存密碼／忘記登入／複製／驗證未通過）、下載與儲存圖片狀態、工具記錄頁、視窗畫面訊息、輸入標題、Cloudflare 狀態、載入中狀態列（載入中／取得資料中／完成）與忙碌提示標籤。
- **卡修復（載入中其他要能動）**：之前單一 script 在 PSV 上無時間上限，能無限卡住其他操作。v15 一段 script 上限 8 秒，停過後降 4 秒、2 秒；忙碌時按 Start 也能停 script 開選單（Circle 原本就能停）。配合 v13 輸入優先切片與 v14 中文排版快取，捲動、選單、工具列、視窗、停止在載入切片之間保持回應。
- 版本顯示 **15.00**，首頁標記 v15。驗證碼顯示與點擊位置、名稱、語言切換、Bing、視窗、影片選單不閃爍維持。Title ID `VSRF00001`，覆蓋 v14 保留資料。
- 安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝。
- 限制：v15 尚未在真實 PSV 實測；單一大型 layout／script 在上限內仍可能短暫佔用主執行緒（PSV CPU 限制），超過 8 秒的 script 會被停、該頁功能可能不完整；全部網站不能保證，DRM 不播，Alpha。

## 简体中文
- **多语言补完**：剩下的英文界面跟着所选语言（繁體中文／简体中文／English／日本語，切换立即生效）：Widevine 取得模块列、文件选择标题与位置、对话框（保存密码／忘记登录／复制／验证未通过）、下载与保存图片状态、工具日志页、窗口画面信息、输入标题、Cloudflare 状态、载入中状态列（载入中／取得数据中／完成）与忙碌提示标签。
- **卡修复（载入中其他要能动）**：之前单一 script 在 PSV 上无时间上限，能无限卡住其他操作。v15 一段 script 上限 8 秒，停过后降 4 秒、2 秒；忙碌时按 Start 也能停 script 开菜单（Circle 原本就能停）。配合 v13 输入优先切片与 v14 中文排版缓存，滚动、菜单、工具列、窗口、停止在载入切片之间保持回应。
- 版本显示 **15.00**，首页标记 v15。验证码显示与点击位置、名称、语言切换、Bing、窗口、影片菜单不闪烁维持。Title ID `VSRF00001`，覆盖 v14 保留数据。
- 安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装。
- 限制：v15 尚未在真实 PSV 实测；单一大型 layout／script 在上限内仍可能短暂占用主线程（PSV CPU 限制），超过 8 秒的 script 会被停、该页功能可能不完整；全部网站不能保证，DRM 不播，Alpha。

## English
- **Multilingual completion**: remaining English UI now follows the selected language (Traditional Chinese / Simplified Chinese / English / Japanese, switching immediately): Widevine module row, file picker title and places, dialogs (save password / forget login / copy / check not passing), download and save-image status, Tools log page, windows screen messages, input titles, Cloudflare status, loading status bar (Loading / Fetching / Done) and the busy overlay label.
- **Lag fix (everything else keeps moving while loading)**: a single script previously had no time limit on the Vita and could freeze everything indefinitely. v15 caps one piece of script at 8 seconds, then 4, then 2 after stops; pressing Start while busy also stops the script and opens the menu (Circle already did). With v13 input-first slices and v14 CJK layout cache, scroll, menu, toolbar, windows and stop respond between load slices.
- Version shows **15.00**, home pages marked v15. Captcha display/tap position, name, language switching, Bing, windows, and no menu flicker during video unchanged. Title ID `VSRF00001`, installs over v14 keeping data.
- Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:, install.
- Limits: v15 not yet tested on a real PSV. A single large layout/script can still hold the main thread briefly within the cap (PSV CPU limit); scripts over 8 seconds are stopped and that page may be incomplete. Not all websites guaranteed; DRM does not play; alpha.

Upstream VitaSurf/NetSurf, GPL-2.0: https://github.com/Breezyslasher/VitaSurf

---

# VitaSurf MuseMod v14

Asset: `VitaSurf-MuseMod-v14.vpk`
Size: 22001966 bytes (21.0 MiB)
SHA-256: 7c1d5ee295ac5d207e67a8ea809bf5f1a23cb685fe432bd688ae37742813fb11

## 繁體中文
- **網頁載入中還有問題，再修**：真機 log 顯示卡住的是單一長工作，不是切片大小：第一次 layout 在字型引擎花 536ms（之後同頁 40ms）、每頁 prelude 約 288ms。原因是字型寬度快取只有 ASCII，中文字每次排版試行都重查 FreeType。v14 加非 ASCII（CJK）字寬／字形快取，同一字不再重查；prelude 每段之間先讓網路傳輸繼續；忙碌提示 150ms→80ms 更早出現、可取消。
- 版本顯示 **14.00**，首頁標記 v14。驗證碼顯示與點擊位置、名稱、語言切換、多語言、Bing、視窗、影片選單不閃爍維持。Title ID `VSRF00001`，覆蓋 v13 保留資料。
- 安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝。
- 限制：v14 尚未在真實 PSV 實測；單一大型 script／layout 仍可能短暫佔用主執行緒（PSV CPU 限制）；全部網站不能保證，DRM 不播，Alpha。

## 简体中文
- **网页载入中还有问题，再修**：真机 log 显示卡住的是单一长工作，不是切片大小：第一次 layout 在字型引擎花 536ms（之后同页 40ms）、每页 prelude 约 288ms。原因是字型宽度缓存只有 ASCII，中文字每次排版试行都重查 FreeType。v14 加非 ASCII（CJK）字宽／字形缓存，同一字不再重查；prelude 每段之间先让网络传输继续；忙碌提示 150ms→80ms 更早出现、可取消。
- 版本显示 **14.00**，首页标记 v14。验证码显示与点击位置、名称、语言切换、多语言、Bing、窗口、影片菜单不闪烁维持。Title ID `VSRF00001`，覆盖 v13 保留数据。
- 安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装。
- 限制：v14 尚未在真实 PSV 实测；单一大型 script／layout 仍可能短暂占用主线程（PSV CPU 限制）；全部网站不能保证，DRM 不播，Alpha。

## English
- **Loading still froze other things; fixed deeper**: the device log shows single long callbacks, not slice size: first layout spent 536 ms in the font engine (40 ms once warm), and the prelude runs about 288 ms per page. The font advance cache only held ASCII, so every CJK character re-queried FreeType on every trial line break. v14 adds a non-ASCII (CJK) advance/glyph cache, pumps network transfers between prelude parts, and shows the cancellable busy overlay sooner (150 ms to 80 ms).
- Version shows **14.00**, home pages marked v14. Captcha display/tap position, name, language switching, multilingual menus, Bing, windows, and no menu flicker during video unchanged. Title ID `VSRF00001`, installs over v13 keeping data.
- Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:, install.
- Limits: v14 not yet tested on a real PSV. A single large script/layout can still hold the main thread briefly (PSV CPU limit). Not all websites guaranteed; DRM does not play; alpha.

Upstream VitaSurf/NetSurf, GPL-2.0: https://github.com/Breezyslasher/VitaSurf

---

# VitaSurf MuseMod v13

Asset: `VitaSurf-MuseMod-v13.vpk`
Size: 22002090 bytes (21.0 MiB)
SHA-256: 7bff53710819d0d11285dc764911b4b53c0ccb004ab5ff64ab9eca4f15958bca

## 繁體中文
- **網頁載入中其他不要卡**：載入工作改短時間切片（scheduler 一輪 50ms→12ms），主迴圈先處理排隊的輸入（捲動、選單、停止、視窗）並重畫，再跑下一段載入；忙碌提示 400ms→150ms 更早出現、可取消。單一大型 layout／script 仍可能短暫佔用主執行緒（PSV CPU 限制），但切片之間其他操作保持回應。
- **播放影片時選單不閃爍**：選單／視窗開著時，影片執行緒不再搶著 present 畫面，選單由主執行緒畫一次保持穩定，工具列不閃。
- 版本顯示 **13.00**，首頁標記 v13。驗證碼顯示與點擊位置（v12）、名稱、語言切換、多語言、Bing、視窗維持。Title ID `VSRF00001`，覆蓋 v12 保留資料。
- 安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝。
- 限制：v13 尚未在真實 PSV 實測；全部網站不能保證，DRM 不播，Alpha。

## 简体中文
- **网页载入中其他不要卡**：载入工作改短时间切片（scheduler 一轮 50ms→12ms），主回圈先处理排队的输入（滚动、菜单、停止、窗口）并重画，再跑下一段载入；忙碌提示 400ms→150ms 更早出现、可取消。单一大型 layout／script 仍可能短暂占用主线程（PSV CPU 限制），但切片之间其他操作保持回应。
- **播放影片时菜单不闪烁**：菜单／窗口开着时，影片线程不再抢着 present 画面，菜单由主线程画一次保持稳定，工具列不闪。
- 版本显示 **13.00**，首页标记 v13。验证码显示与点击位置（v12）、名称、语言切换、多语言、Bing、窗口维持。Title ID `VSRF00001`，覆盖 v12 保留数据。
- 安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装。
- 限制：v13 尚未在真实 PSV 实测；全部网站不能保证，DRM 不播，Alpha。

## English
- **Stay responsive while a page loads**: load work now runs in short time slices (scheduler round 50ms to 12ms); the main loop handles queued input (scroll, menu, stop, windows) and redraws before the next load slice; the busy overlay appears sooner (400ms to 150ms) and can cancel. A single large layout/script can still hold the main thread briefly (PSV CPU limit), but other controls respond between slices.
- **No menu flicker during video playback**: while a menu/windows screen is open the video thread no longer presents frames over it; the menu is painted once by the main thread and stays steady, toolbar included.
- Version shows **13.00**, home pages marked v13. Captcha display/tap position (v12), name, language switching, multilingual menus, Bing, windows unchanged. Title ID `VSRF00001`, installs over v12 keeping data.
- Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:, install.
- Limits: v13 not yet tested on a real PSV. Not all websites guaranteed; DRM does not play; alpha.

Upstream VitaSurf/NetSurf, GPL-2.0: https://github.com/Breezyslasher/VitaSurf

---

# VitaSurf MuseMod v12

Asset: `VitaSurf-MuseMod-v12.vpk`
Size: 22001615 bytes (21.0 MiB)
SHA-256: 3dece6beaa5d988f33a30204a30748d495f657836dd304dbcab2979efb70157f

## 繁體中文
- **修驗證碼點擊位置**：驗證碼畫面正常（v4），但點方框／挑戰框的位置不對。原因是驗證框先藏在畫面外、再被移到畫面上顯示，瀏覽器記的位置還是藏起來的地方，點下去就偏掉。v12 在繪製和點擊前都把驗證框位置同步成畫面上實際的位置，點哪裡就到哪裡（100% 和手機版面縮放都一樣）。
- 版本顯示 **12.00**，首頁標記 v12。名稱 VitaSurf MuseMod、語言切換、選單多語言、Bing 搜尋、視窗獨立畫面與切換維持。Title ID `VSRF00001`，覆蓋 v11 保留資料。
- 安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝。
- 限制：v12 尚未在真實 PSV 實測，驗證能否完成不保證；全部網站不能保證，DRM 不播，Alpha。

## 简体中文
- **修验证码点击位置**：验证码画面正常（v4），但点方框／挑战框的位置不对。原因是验证框先藏在画面外、再被移到画面上显示，浏览器记的位置还是藏起来的地方，点下去就偏掉。v12 在绘制和点击前都把验证框位置同步成画面上实际的位置，点哪里就到哪里（100% 和手机版面缩放都一样）。
- 版本显示 **12.00**，首页标记 v12。名称 VitaSurf MuseMod、语言切换、菜单多语言、Bing 搜索、窗口独立画面与切换维持。Title ID `VSRF00001`，覆盖 v11 保留数据。
- 安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装。
- 限制：v12 尚未在真实 PSV 实测，验证能否完成不保证；全部网站不能保证，DRM 不播，Alpha。

## English
- **Fix captcha tap position**: the captcha displayed normally since v4, but taps on the checkbox/challenge landed at the wrong place. The challenge frame is laid out hidden off screen and then moved on screen by script; the browser kept the hidden place in its window while painting used the shown place, so taps were offset by the move. v12 syncs the frame's position to where it is painted, before painting and before a tap is passed in, at 100% and phone-layout scales alike.
- Version shows **12.00**, home pages marked v12. VitaSurf MuseMod name, language switching, multilingual menus, Bing search, separate windows screen and switching unchanged. Title ID `VSRF00001`, installs over v11 keeping data.
- Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:, install.
- Limits: v12 not yet tested on a real PSV; captcha completion not guaranteed. Not all websites guaranteed; DRM does not play; alpha.

Upstream VitaSurf/NetSurf, GPL-2.0: https://github.com/Breezyslasher/VitaSurf

---

# VitaSurf MuseMod v11

Asset: `VitaSurf-MuseMod-v11.vpk`
Size: 22002583 bytes (21.0 MiB)
SHA-256: 26892028cdff53382480859cee9fbb75d4e1c55e347833e84a85d1fc0b604589

## 繁體中文
- **版本號改好**：PSV 資訊的「版本」現在顯示 **11.00**（APP_VER 11.00），跟 v11 對應。之後照這個規則：v12 顯示 12.00、v13 顯示 13.00。
- 首頁標記更新為 v11。其他功能不變：視窗切換顯示修復（v10）、視窗獨立畫面、名稱 VitaSurf MuseMod、Google 驗證正常、語言切換、選單多語言、Bing 搜尋維持。Title ID `VSRF00001`，覆蓋 v10 保留資料。
- 安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝。
- 限制：v11 尚未在真實 PSV 實測；全部網站不能保證，DRM 不播，Alpha。

## 简体中文
- **版本号改好**：PSV 信息的「版本」现在显示 **11.00**（APP_VER 11.00），跟 v11 对应。之后照这个规则：v12 显示 12.00、v13 显示 13.00。
- 首页标记更新为 v11。其他功能不变：窗口切换显示修复（v10）、窗口独立画面、名称 VitaSurf MuseMod、Google 验证正常、语言切换、菜单多语言、Bing 搜索维持。Title ID `VSRF00001`，覆盖 v10 保留数据。
- 安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装。
- 限制：v11 尚未在真实 PSV 实测；全部网站不能保证，DRM 不播，Alpha。

## English
- **Version number fixed**: the PSV info screen now shows version **11.00** (APP_VER 11.00), matching v11. Future releases follow the same rule: v12 shows 12.00, v13 shows 13.00.
- Home pages marked v11. No other changes: v10 window-switch display fix, separate windows screen, VitaSurf MuseMod name, Google verification normal, language switching, multilingual menus and Bing search unchanged. Title ID `VSRF00001`, installs over v10 keeping data.
- Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:, install.
- Limits: v11 not yet tested on a real PSV. Not all websites guaranteed; DRM does not play; alpha.

Upstream VitaSurf/NetSurf, GPL-2.0: https://github.com/Breezyslasher/VitaSurf

---

# VitaSurf MuseMod v10

Asset: `VitaSurf-MuseMod-v10.vpk`
Size: 22002583 bytes (21.0 MiB)
SHA-256: c3639ba4063b18c1abbf849c9b50d5cb85a73cd0941ea6276edd73ec4bdfd6da

## 繁體中文
- **再修點視窗卡片畫面沒有切換**：真機 log 證明切換邏輯有成功（目前視窗與標題都有換，首頁與 Google 之間），是畫面沒有跟著換。v10 切換時把目標視窗拉到最上層（不被舊的全螢幕畫面蓋住）、把捲動畫面放回正確順序、取消舊頁的縮放快照，並強制整頁重畫。
- 目前視窗的卡片固定橘色標示，選取的卡片淡藍色，切換後標示會明顯移動；卡片顯示標題＋網址。
- 視窗獨立畫面（不跑到選單）、名稱 VitaSurf MuseMod、Google 驗證正常、語言切換、選單多語言、Bing 搜尋維持。Title ID `VSRF00001`，覆蓋 v9 保留資料。
- 安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝。
- 限制：v10 尚未在真實 PSV 實測；全部網站不能保證，DRM 不播，Alpha。

## 简体中文
- **再修点窗口卡片画面没有切换**：真机 log 证明切换逻辑有成功（当前窗口与标题都有换，首页与 Google 之间），是画面没有跟着换。v10 切换时把目标窗口拉到最上层（不被旧的全屏画面盖住）、把滚动画面放回正确顺序、取消旧页的缩放快照，并强制整页重画。
- 当前窗口的卡片固定橙色标示，选取的卡片淡蓝色，切换后标示会明显移动；卡片显示标题＋网址。
- 窗口独立画面（不跑到菜单）、名称 VitaSurf MuseMod、Google 验证正常、语言切换、菜单多语言、Bing 搜索维持。Title ID `VSRF00001`，覆盖 v9 保留数据。
- 安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装。
- 限制：v10 尚未在真实 PSV 实测；全部网站不能保证，DRM 不播，Alpha。

## English
- **Further fix for tapping a window card not switching the screen**: the device log proved the switch logic succeeded (current window and title changed, between the home page and Google) while the picture did not follow. v10 raises the target window above stale full-screen widgets, puts the scroll ring back in screen order, drops any pinch-zoom snapshot of the old page, and forces a full repaint.
- The current window's card is always orange and the selected card pale blue, so the marker visibly moves after a switch; cards show title + URL.
- Separate windows screen (not in the menu), VitaSurf MuseMod name, Google verification normal, language switching, multilingual menus and Bing search unchanged. Title ID `VSRF00001`, installs over v9 keeping data.
- Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:, install.
- Limits: v10 not yet tested on a real PSV. Not all websites guaranteed; DRM does not play; alpha.

Upstream VitaSurf/NetSurf, GPL-2.0: https://github.com/Breezyslasher/VitaSurf

---

# VitaSurf MuseMod v9

Asset: `VitaSurf-MuseMod-v9.vpk`
Size: 22001640 bytes (21.0 MiB)
SHA-256: 0038be925e15e4819db2fb7ad49cd18e0fcd362705c6b7b6bbc47ed80763aa63

## 繁體中文
- **修點視窗卡片畫面沒有切換**：v8 在真機點另一張卡片畫面還是舊視窗。v9 改切換順序（先把點的視窗帶到前面、再關視窗畫面、關後再帶一次），並在點按結束後與 250ms 後各再確認一次切換，避免同一個 tick 有東西把舊視窗拉回來；同時把輸入焦點與網址列換到點的視窗，整頁重畫。
- 診斷 log：點卡片、切換前後目前視窗、延遲確認都寫入 log（工具 > Log 可看 `windows: tap/activate/before-close/after-close/deferred/later` 與 `window front:`）。若 v9 還沒切換，請拍工具 > Log 畫面。
- 視窗獨立畫面（不跑到選單）、名稱 VitaSurf MuseMod、v4 Google 驗證正常、v5 語言切換、選單多語言、Bing 搜尋維持。Title ID `VSRF00001`，覆蓋 v8 保留資料。
- 安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝。
- 限制：v9 尚未在真實 PSV 實測；全部網站不能保證，DRM 不播，Alpha。

## 简体中文
- **修点窗口卡片画面没有切换**：v8 在真机点另一张卡片画面还是旧窗口。v9 改切换顺序（先把点的窗口带到前面、再关窗口画面、关后再带一次），并在点按结束后与 250ms 后各再确认一次切换，避免同一个 tick 有东西把旧窗口拉回来；同时把输入焦点与地址栏换到点的窗口，整页重画。
- 诊断 log：点卡片、切换前后当前窗口、延迟确认都写入 log（工具 > Log 可看 `windows: tap/activate/before-close/after-close/deferred/later` 与 `window front:`）。若 v9 还没切换，请拍工具 > Log 画面。
- 窗口独立画面（不跑到菜单）、名称 VitaSurf MuseMod、v4 Google 验证正常、v5 语言切换、菜单多语言、Bing 搜索维持。Title ID `VSRF00001`，覆盖 v8 保留数据。
- 安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装。
- 限制：v9 尚未在真实 PSV 实测；全部网站不能保证，DRM 不播，Alpha。

## English
- **Fix tapping a window card not switching the screen**: on hardware v8 still showed the old window after tapping another card. v9 fronts the tapped window before closing the windows screen, fronts it again after closing, and re-asserts the switch from the scheduler (immediately after the tap and again 250 ms later) so nothing in the same tick can put the old window back; input focus and the address bar move to the tapped window and the whole screen repaints.
- Diagnostic log: card taps, current window before/after, and the deferred re-asserts are logged (Tools > Log: `windows: tap/activate/before-close/after-close/deferred/later` and `window front:`). If v9 still does not switch, photograph Tools > Log.
- Separate windows screen (not in the menu), VitaSurf MuseMod name, v4 Google verification normal, v5 language switching, multilingual menus and Bing search unchanged. Title ID `VSRF00001`, installs over v8 keeping data.
- Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:, install.
- Limits: v9 not yet tested on a real PSV. Not all websites guaranteed; DRM does not play; alpha.

Upstream VitaSurf/NetSurf, GPL-2.0: https://github.com/Breezyslasher/VitaSurf

---

# VitaSurf MuseMod v8

Asset: `VitaSurf-MuseMod-v8.vpk`
Size: 22000279 bytes (21.0 MiB)
SHA-256: 9c859271f9610bc93bb3f52f831cb140557233fda080df2da3c63723f0a7f5c9

## 繁體中文
- **視窗分開，不跑到選單**：工具列視窗按鈕（和主選單「視窗」）直接開獨立的視窗畫面，不再進主選單的清單頁。
- 獨立畫面有自己的標題列「視窗（數量）」、視窗卡片（頁面標題＋網址，目前視窗標示「目前」）、點卡片切換；底部有新視窗、關閉這個、私人瀏覽、返回頁面。關閉直接回頁面，不回主選單。
- 點視窗卡片真的切換到那個視窗的頁面（內容、網址列、工具列一起換），目前標示跟著更新。
- 名稱 VitaSurf MuseMod、v4 Google 驗證正常、v5 語言切換、選單多語言、Bing 搜尋維持。Title ID `VSRF00001`，覆蓋 v7 保留資料。
- 安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝。
- 限制：v8 獨立視窗畫面尚未在真實 PSV 實測；全部網站不能保證，DRM 不播，Alpha。

## 简体中文
- **窗口分开，不跑到菜单**：工具栏窗口按钮（和主菜单「窗口」）直接开独立的窗口画面，不再进主菜单的列表页。
- 独立画面有自己的标题栏「窗口（数量）」、窗口卡片（页面标题＋网址，当前窗口标示「当前」）、点卡片切换；底部有新窗口、关闭这个、私人浏览、返回页面。关闭直接回页面，不回主菜单。
- 点窗口卡片真的切换到那个窗口的页面（内容、地址栏、工具栏一起换），当前标示跟着更新。
- 名称 VitaSurf MuseMod、v4 Google 验证正常、v5 语言切换、菜单多语言、Bing 搜索维持。Title ID `VSRF00001`，覆盖 v7 保留数据。
- 安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装。
- 限制：v8 独立窗口画面尚未在真实 PSV 实测；全部网站不能保证，DRM 不播，Alpha。

## English
- **Windows are separate, not in the menu**: the toolbar Windows button (and the main menu's Windows row) opens a standalone windows screen directly, no longer a list page inside the main menu.
- The standalone screen has its own "Windows (count)" title bar, window cards (page title + URL, current window marked "Current"), tap a card to switch; footer has New window, Close this one, Private, Back to page. Closing returns straight to the page, never the main menu.
- Tapping a window card actually switches to that window's page (content, address bar and toolbar), and the Current marker follows.
- VitaSurf MuseMod name, v4 Google verification normal, v5 language switching, multilingual menus and Bing search unchanged. Title ID `VSRF00001`, installs over v7 keeping data.
- Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:, install.
- Limits: v8 standalone windows screen not yet tested on a real PSV. Not all websites guaranteed; DRM does not play; alpha.

Upstream VitaSurf/NetSurf, GPL-2.0: https://github.com/Breezyslasher/VitaSurf

---

# VitaSurf MuseMod v7

Asset: `VitaSurf-MuseMod-v7.vpk`
Size: 21996562 bytes (21.0 MiB)
SHA-256: 95bee2c16d0be96687274dbdb7c71b5f30faed4b542fb885e669134d454c34cb

## 繁體中文
- 工具列第二個圖示改放**視窗**：原本的本機歷史樹狀圖示拿掉，換成視窗圖示，點下去開視窗清單（與主選單「視窗（1）」同一個畫面，可切換／開新視窗）。歷史紀錄還在 Start 主選單裡。
- 其他工具列按鈕不變：上一頁、下一頁、停止、重新整理、網址列。版面 `bwfsrutc`，觸控範圍與其他按鈕同寬。
- 名稱 VitaSurf MuseMod、v4 Google 驗證正常、v5 語言切換、選單多語言、Bing 搜尋維持。Title ID `VSRF00001`，覆蓋 v6 保留資料。
- 安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝。
- 限制：v7 視窗按鈕尚未在真實 PSV 實測；全部網站不能保證，DRM 不播，Alpha。

## 简体中文
- 工具栏第二个图标改放**窗口**：原来的本地历史树状图标拿掉，换成窗口图标，点下去开窗口列表（与主菜单「窗口（1）」同一个画面，可切换／开新窗口）。历史记录还在 Start 主菜单里。
- 其他工具栏按钮不变：上一页、下一页、停止、刷新、地址栏。版面 `bwfsrutc`，触控范围与其他按钮同宽。
- 名称 VitaSurf MuseMod、v4 Google 验证正常、v5 语言切换、菜单多语言、Bing 搜索维持。Title ID `VSRF00001`，覆盖 v6 保留数据。
- 安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装。
- 限制：v7 窗口按钮尚未在真实 PSV 实测；全部网站不能保证，DRM 不播，Alpha。

## English
- Toolbar second button is now **Windows**: the local-history tree icon is replaced by a windows icon; tapping it opens the windows list (same screen as main-menu "Windows (1)", switch/open new window). History remains in the Start main menu.
- Other toolbar buttons unchanged: back, forward, stop, reload, address bar. Layout `bwfsrutc`, same touch width as other buttons.
- VitaSurf MuseMod name, v4 Google verification normal, v5 language switching, multilingual menus and Bing search unchanged. Title ID `VSRF00001`, installs over v6 keeping data.
- Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:, install.
- Limits: v7 Windows button not yet tested on a real PSV. Not all websites guaranteed; DRM does not play; alpha.

Upstream VitaSurf/NetSurf, GPL-2.0: https://github.com/Breezyslasher/VitaSurf

---

# VitaSurf MuseMod v6

Asset: `VitaSurf-MuseMod-v6.vpk`
Size: 21997241 bytes (21.0 MiB)
SHA-256: 63d92a50fa329ae1d518c63860e6e6ade5f6e2cc4fe6854702a61a5ba637e0bf

## 繁體中文
- 名稱改成 **VitaSurf MuseMod**：開機畫面（pic0）、LiveArea 啟動圖、桌面名稱（param.sfo）、主選單標題、結束項目（繁／简／EN／日本語）、私人瀏覽與開始指南標題都顯示新名稱。
- Title ID `VSRF00001` 與資料目錄 `ux0:data/VitaSurf` 不變，覆蓋 v5 保留語言、書籤等資料。基於 VitaSurf / NetSurf 標示與 GPL-2.0 保留。
- v4 Google 驗證真機確認正常、v5 語言切換修復、選單多語言、Bing 搜尋維持。
- 安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝。
- 限制：v6 改名尚未在真實 PSV 實測；全部網站不能保證，DRM 不播，Alpha。

## 简体中文
- 名称改成 **VitaSurf MuseMod**：开机画面（pic0）、LiveArea 启动图、桌面名称（param.sfo）、主菜单标题、退出项目（繁／简／EN／日本語）、私人浏览与开始指南标题都显示新名称。
- Title ID `VSRF00001` 与数据目录 `ux0:data/VitaSurf` 不变，覆盖 v5 保留语言、书签等数据。基于 VitaSurf / NetSurf 标示与 GPL-2.0 保留。
- v4 Google 验证真机确认正常、v5 语言切换修复、菜单多语言、Bing 搜索维持。
- 安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装。
- 限制：v6 改名尚未在真实 PSV 实测；全部网站不能保证，DRM 不播，Alpha。

## English
- Renamed to **VitaSurf MuseMod** everywhere visible: splash screen (pic0), LiveArea startup image, bubble title (param.sfo), main menu header, Quit item in all four languages, private-browsing and start-guide headings.
- Title ID `VSRF00001` and data directory `ux0:data/VitaSurf` unchanged; installing over v5 keeps language, bookmarks and other data. Based-on VitaSurf / NetSurf credit and GPL-2.0 kept.
- v4 Google verification confirmed normal on device, v5 language-switch fix, multilingual menus and Bing search unchanged.
- Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:, install.
- Limits: v6 rename not yet tested on a real PSV. Not all websites guaranteed; DRM does not play; alpha.

Upstream VitaSurf/NetSurf, GPL-2.0: https://github.com/Breezyslasher/VitaSurf

---
# VitaSurf MuseMod v5

Asset: `VitaSurf-MuseMod-v5.vpk`
Size: 21986791 bytes (21.0 MiB)
SHA-256: b72d98d39fa1391aea1e7c14263f5e5cdcf305a43794137c0c04cb2bb196303c

## 繁體中文
- 修語言無法切換：切換時先開檔寫入清空了語言檔，再讀舊值永遠是預設繁體，+1 永遠存成简体中文，卡住切不回去。v5 先讀目前語言再寫入，點語言列或按確認鍵依序切換 繁體中文→简体中文→English→日本語，立即生效並保存，重開一樣。
- 設定說明文字留邊距換行，不再被右邊切掉。
- v4 已真機確認 Google 驗證正常；驗證修復、Bing 搜尋、選單多語言維持。
- 安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝，覆蓋 v4 保留資料。
- 限制：v5 語言切換尚未在真實 PSV 實測；全部網站不能保證，DRM 不播，Alpha。

## 简体中文
- 修语言无法切换：切换时先开档写入清空了语言档，再读旧值永远是默认繁体，+1 永远存成简体中文，卡住切不回去。v5 先读目前语言再写入，点语言列或按确认键依序切换 繁體中文→简体中文→English→日本語，立即生效并保存，重开一样。
- 设置说明文字留边距换行，不再被右边切掉。
- v4 已真机确认 Google 验证正常；验证修复、Bing 搜索、菜单多语言维持。
- 安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装，覆盖 v4 保留数据。
- 限制：v5 语言切换尚未在真实 PSV 实测；全部网站不能保证，DRM 不播，Alpha。

## English
- Fixes language switching stuck on Simplified Chinese: cycling opened the language file for writing (truncating it) before reading the current value, so it always read the Traditional Chinese default and always saved Simplified Chinese again. v5 reads first, then writes; tapping the language row or pressing confirm cycles Traditional Chinese → Simplified Chinese → English → Japanese, applies at once and persists across restarts.
- Settings description text wraps with a margin instead of running off the right edge.
- v4 Google verification was confirmed normal on a real PSV; captcha fix, Bing search and multilingual menus unchanged.
- Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:, install over v4 keeping data.
- Limits: v5 language switching not yet tested on a real PSV. Not all websites guaranteed; DRM does not play; alpha.

Upstream VitaSurf/NetSurf, GPL-2.0: https://github.com/Breezyslasher/VitaSurf

---
# VitaSurf MuseMod v4

Asset: `VitaSurf-MuseMod-v4.vpk`
Size: 21987079 bytes (21.0 MiB)
SHA-256: ca902be192ed9ed6e864f7a46bbcbc80922d419482deb59ca4626b35286b11b0

## 繁體中文
- v3 真機仍白，v4 再修：挑戰框在 absolute/fixed 容器裡，舊重繪矩形落在畫面外，內容沒重畫到顯示位置；改全視窗重繪，顯示時同步 iframe 尺寸。診斷在 Tools > Log（`ux0:data/VitaSurf/log.txt`）。
- 主選單／設定多語言（繁體預設）、Bing 搜尋維持。
- 安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝，覆蓋 v3 保留資料。
- 限制：v4 尚未在真實 PSV 實測 Google 驗證，能否完成要真機確認；全部網站不能保證，DRM 不播，Alpha。

## 简体中文
- v3 真机仍白，v4 再修：挑战框在 absolute/fixed 容器里，旧重绘矩形落在画面外，内容没重画到显示位置；改全视窗重绘，显示时同步 iframe 尺寸。诊断在 Tools > Log（`ux0:data/VitaSurf/log.txt`）。
- 主菜单／设置多语言（繁体默认）、Bing 搜索维持。
- 安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装，覆盖 v3 保留数据。
- 限制：v4 尚未在真实 PSV 实测 Google 验证，能否完成要真机确认；全部网站不能保证，DRM 不播，Alpha。

## English
- v3 was still white on a real PSV; v4 fixes again: the challenge frame sits in an absolute/fixed container and the old redraw rectangle landed off screen, so content was never repainted where it shows. Whole-window repaint for such iframes, iframe size synced to its box at paint. Diagnostics in Tools > Log (`ux0:data/VitaSurf/log.txt`).
- Multilingual menus/settings (Traditional Chinese default) and Bing search unchanged.
- Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:, install over v3 keeping data.
- Limits: v4 Google verification not yet tested on a real PSV; completion not guaranteed. Not all websites guaranteed; DRM does not play; alpha.

Upstream VitaSurf/NetSurf, GPL-2.0: https://github.com/Breezyslasher/VitaSurf

---
# VitaSurf MuseMod v3

Asset: `VitaSurf-MuseMod-v3.vpk`
Size: 21986577 bytes (21.0 MiB)
SHA-256: abb5d8d6197399254e7424937555b4a95c96028ea6ed752c15ccd5f446c72b0e

## 繁體中文
- 修 Google 驗證碼白畫面：隱藏 iframe 以前不載入，reCAPTCHA 挑戰框顯示時是空白白框；v3 讓它載入，顯示時有內容可點。
- 主選單／設定多語言（繁體預設）、Bing 搜尋維持 v2。
- 安裝：HENkaku/Ensō + VitaShell，開 Enable Unsafe Homebrew，.vpk 放 ux0: 安裝，覆蓋 v2 保留資料。
- 限制：v3 尚未在真實 PSV 實測 Google 驗證，能否完成要真機確認；全部網站不能保證，DRM 不播，Alpha。

## 简体中文
- 修 Google 验证码白画面：隐藏 iframe 以前不加载，reCAPTCHA 挑战框显示时是空白白框；v3 让它加载，显示时有内容可点。
- 主菜单／设置多语言（繁体默认）、Bing 搜索维持 v2。
- 安装：HENkaku/Ensō + VitaShell，开 Enable Unsafe Homebrew，.vpk 放 ux0: 安装，覆盖 v2 保留数据。
- 限制：v3 尚未在真实 PSV 实测 Google 验证，能否完成要真机确认；全部网站不能保证，DRM 不播，Alpha。

## English
- Fixes the Google captcha white screen: hidden iframes never loaded, so reCAPTCHA's challenge frame was a blank white box when shown; v3 loads it so it has tappable content.
- Multilingual menus/settings (Traditional Chinese default) and Bing search unchanged from v2.
- Install: HENkaku/Ensō + VitaShell, Enable Unsafe Homebrew, copy .vpk to ux0:, install over v2 keeping data.
- Limits: v3 Google verification not yet tested on a real PSV; completion not guaranteed. Not all websites guaranteed; DRM does not play; alpha.

Upstream VitaSurf/NetSurf, GPL-2.0: https://github.com/Breezyslasher/VitaSurf

---
# VitaSurf MuseMod v2

Repo: https://github.com/abcd60108/psv-modern-browser
Asset: `VitaSurf-MuseMod-v2.vpk`
Size: 21976901 bytes (21.0 MiB)
SHA-256: 0b4c1498813ef6c948e5c7a7801ed3c6ae161e23496ed051914664f61d545420

## 繁體中文

PSV 自製現代瀏覽器改版，可直接下載 `.vpk` 安裝。

### 這一版改了什麼
- 多語言首頁：繁體中文、简体中文、English、日本語，大按鈕切換
- 首頁快捷：Google 搜尋、YouTube、中文維基百科、網頁播放器測試影片
- 預設 Accept-Language 以繁體中文優先，其次简体中文、English、日本語
- 名稱改為 VitaSurf MuseMod；Title ID 維持 `VSRF00001`，覆蓋上游 VitaSurf 並保留 `ux0:data/VitaSurf` 資料
- 現代網頁：HTTP/HTTPS、JavaScript、WebAssembly、CSS、圖片、連結、表單
- 網頁播放器：MP4/MP3/AAC/WAV、WebM/Ogg（依上游支援）

### 下載與安裝
1. 在本頁下方 Assets 下載 `VitaSurf-MuseMod-v2.vpk`。
2. PSV 需要 HENkaku 或 Ensō，並安裝 VitaShell。
3. 在 HENkaku 設定打開 **Enable Unsafe Homebrew**。
4. 把 `.vpk` 複製到 `ux0:`，在 VitaShell 開啟並確認安裝。

### 限制與實測狀態
- 全部網頁盡量支援，不能保證全部網站；大網站可能慢、載不完或當機
- DRM 影片不播
- Alpha 版；已在本機編譯並檢查 `.vpk` 內容，尚未在真實 PSV 實測
- 首頁語言切換不會保存，開啟時預設繁體中文

### 上游與授權
基於 VitaSurf / NetSurf，GPL-2.0。上游：https://github.com/Breezyslasher/VitaSurf

## 简体中文

PSV 自制现代浏览器改版，可直接下载 `.vpk` 安装。

### 这一版改了什么
- 多语言首页：繁體中文、简体中文、English、日本語，大按钮切换
- 首页快捷：Google 搜索、YouTube、中文维基百科、网页播放器测试视频
- 默认 Accept-Language 以繁体中文优先，其次简体中文、English、日本語
- 名称改为 VitaSurf MuseMod；Title ID 保持 `VSRF00001`，覆盖上游 VitaSurf 并保留 `ux0:data/VitaSurf` 数据
- 现代网页：HTTP/HTTPS、JavaScript、WebAssembly、CSS、图片、链接、表单
- 网页播放器：MP4/MP3/AAC/WAV、WebM/Ogg（依上游支持）

### 下载与安装
1. 在本页下方 Assets 下载 `VitaSurf-MuseMod-v2.vpk`。
2. PSV 需要 HENkaku 或 Ensō，并安装 VitaShell。
3. 在 HENkaku 设置打开 **Enable Unsafe Homebrew**。
4. 把 `.vpk` 复制到 `ux0:`，在 VitaShell 打开并确认安装。

### 限制与实测状态
- 全部网页尽量支持，不能保证全部网站；大网站可能慢、载不完或死机
- DRM 视频不播
- Alpha 版；已在本机编译并检查 `.vpk` 内容，尚未在真实 PSV 实测
- 首页语言切换不会保存，打开时默认繁体中文

### 上游与授权
基于 VitaSurf / NetSurf，GPL-2.0。上游：https://github.com/Breezyslasher/VitaSurf

## English

A modified PS Vita homebrew modern web browser. Download the `.vpk` and install it directly.

### What changed in this build
- Multilingual start page: 繁體中文, 简体中文, English, 日本語 with large touch targets
- Start-page shortcuts: Google Search, YouTube, Wikipedia, and a web-player test video
- Default Accept-Language prefers Traditional Chinese, then Simplified Chinese, English, and Japanese
- Renamed to VitaSurf MuseMod; Title ID stays `VSRF00001`, replacing upstream VitaSurf while keeping `ux0:data/VitaSurf` data
- Modern web: HTTP/HTTPS, JavaScript, WebAssembly, CSS, images, links, forms
- Web media player: MP4/MP3/AAC/WAV and WebM/Ogg as supported upstream

### Download and install
1. Download `VitaSurf-MuseMod-v2.vpk` from Assets below.
2. Your Vita needs HENkaku or Ensō and VitaShell.
3. Turn on **Enable Unsafe Homebrew** in HENkaku Settings.
4. Copy the `.vpk` to `ux0:`, open it in VitaShell, and confirm installation.

### Limits and testing status
- As many websites as possible; not every site is guaranteed. Large sites may be slow, fail to finish, or crash
- DRM video does not play
- Alpha build; compiled and package-checked here, not yet tested on a real PSV
- Start-page language choice is not persisted; it opens in Traditional Chinese

### Upstream and licence
Based on VitaSurf / NetSurf, GPL-2.0. Upstream: https://github.com/Breezyslasher/VitaSurf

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
