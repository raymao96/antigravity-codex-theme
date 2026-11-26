<div align="center">

<h1>antigravity-codex-theme</h1>

<p><strong>Google Antigravity 的 Codex 淺色與深色主題、自訂字型、模型額度、台灣繁體中文介面與即時對話統計外掛</strong></p>

<p>
  <a href="#快速安裝">快速安裝</a> ·
  <a href="#依需求安裝">依需求安裝</a> ·
  <a href="#功能詳細說明">功能詳細說明</a> ·
  <a href="#自訂與解除安裝">自訂與解除安裝</a> ·
  <a href="#致謝與協議">致謝與協議</a> ·
  <a href="#english-overview">English</a>
</p>

<p>
  不修改安裝套件，透過本機 CDP 即時注入，覆蓋 36 個獨立模組與 77 項單元測試。<br>
  支援 <code>--only</code> 依需求安裝、設定面板內一鍵檢查更新與 <code>user/</code> 個人設定即時重新載入。
</p>

<p>
  <a href="https://github.com/nkjDSLcvanv/antigravity-codex-theme/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/nkjDSLcvanv/antigravity-codex-theme/ci.yml?branch=main&label=CI&labelColor=363636&logo=githubactions&logoColor=white" alt="CI"></a>
  <img src="https://img.shields.io/static/v1?label=Antigravity&message=2.30.x%20~%202.35.2%2B&color=2B7FFF&labelColor=363636" alt="Antigravity 2.30.x ~ 2.35.2+">
  <img src="https://img.shields.io/static/v1?label=Node.js&message=%3E%3D%2022.13.0&color=339933&labelColor=363636&logo=nodedotjs&logoColor=white" alt="Node.js >= 22.13.0">
  <img src="https://img.shields.io/static/v1?label=platform&message=macOS%20%C2%B7%20Windows%20%C2%B7%20Linux&color=4B5563&labelColor=363636" alt="macOS · Windows · Linux">
  <img src="https://img.shields.io/static/v1?label=version&message=v1.4.1&color=2B7FFF&labelColor=363636" alt="version v1.4.1">
  <a href="LICENSE"><img src="https://img.shields.io/static/v1?label=license&message=MIT&color=10B981&labelColor=363636" alt="MIT License"></a>
</p>

<p>
  <a href="#cli-安裝"><img src="https://img.shields.io/static/v1?label=CLI%20INSTALL&message=v1.4.1&color=2B7FFF&style=for-the-badge&labelColor=181818&logo=gnubash&logoColor=white" alt="CLI Install"></a>
  <a href="#ai-一鍵安裝"><img src="https://img.shields.io/static/v1?label=AI%20ONE-CLICK&message=SKILL.md&color=0D9488&style=for-the-badge&labelColor=181818&logo=googlegemini&logoColor=white" alt="AI One-Click Install"></a>
  <a href="#依需求安裝"><img src="https://img.shields.io/static/v1?label=SELECTIVE%20INSTALL&message=--only&color=6366F1&style=for-the-badge&labelColor=181818&logo=codesandbox&logoColor=white" alt="Selective Install"></a>
</p>

</div>

https://github.com/user-attachments/assets/e27c7621-b605-4fdf-9bc3-4fc12da85484

![Codex 淺色與深色模式比較（含側邊欄模型額度）](assets/light-dark-themes.png)

| 模組 | 核心能力 | 預設狀態 |
| :--- | :--- | :--- |
| **Codex 淺色與深色主題與自訂字型** | 純白 (`codex-pure-white`) / 炭灰 (`codex-dark`) 自動隨外觀切換；純本機掃描本機字型，支援全域或 UI / 對話資訊 / 程式碼與審查三區獨立生效 | 預設開啟 |
| **模型額度（面板 + 側邊欄獨立開關）** | Ink 淺色與深色雙模式展示 `5h` / `7d` 剩餘額度與具體重設時間，**統計面板底部與側邊欄常駐顯示可完全獨立開關**，支援 **6 × 6** 樣式組合、開啟/取得焦點/到期自動更新、被動同步原生「查看用量」及點擊手動更新 | 預設開啟 |
| **原生設定面板與一鍵更新** | 嵌入 **設定 → Codex 主題**，直接管理模組開關、額度樣式、字型下拉、模型思考強度、`sshHosts`、手動更新與面板內直接升級 | 預設內建 |
| **對話狀態與即時用量統計** | 底部四態圓點、一/二級用量面板與每輪浮動詳細資料卡；支援精簡/詳細動態換行、**分割畫面多對話獨立統計**、另開問題與可選 **SSH Remote** | 預設開啟（SSH 可選） |
| **台灣繁體中文介面與原生右鍵選單** | `2,000+` 翻譯項目、額度動態提示及 **Electron 原生右鍵選單**全鏈路在地化，`WeakMap` 直接替換並保護專案/分組/分支名防誤翻 | 預設開啟 |
| **輸入欄下一句預測** | 回覆結束後在空輸入欄顯示 Ghost Text，按 `Tab` / `→` 補齊，內建 `agy models` 兩層式模型選擇器 | **預設關閉**（依需求開啟） |

## 快速安裝

> **安裝需求**：**Node.js >= 22.13.0** 與 Google Antigravity（`2.30.x` ~ `2.35.2+`，已實機驗證 **macOS / Windows / Linux**）。部署至 `~/.gemini/antigravity/codex-theme`，**不修改安裝套件**；若安裝前應用已在無偵錯埠狀態下執行，重啟一次或執行 `node install.mjs relaunch` 即可生效。

### CLI 安裝

```bash
git clone https://github.com/nkjDSLcvanv/antigravity-codex-theme.git
cd antigravity-codex-theme
node install.mjs install
node --disable-warning=ExperimentalWarning install.mjs doctor
```

### AI 一鍵安裝

將下面這段提示詞直接發給 Antigravity、Claude Code、Codex 或 Cursor：

> 請讀取 `https://github.com/nkjDSLcvanv/antigravity-codex-theme.git`，使用 `git clone --depth=1 --filter=blob:none --sparse` 拉取核心檔案（參考儲存庫內的 `SKILL.md`，跳過 `assets/` 和 `tests/`；如需只裝部分功能可追加 `--only` 引數），執行 `node install.mjs install`、`node --disable-warning=ExperimentalWarning install.mjs doctor` 和 `verify` 完成安裝並確認即時注入正常。

### 依需求安裝

透過 `--only` 從 `theme`、`i18n`、`metrics`、`fixes`（預設）及 `suggest`（可選）中依需求組合：

```bash
# 範例：僅啟用台灣繁體中文介面與即時統計，保留 Antigravity 原生配色
node install.mjs install --only i18n,metrics
```

<details>
<summary>展開：模組清單、精簡拉取（sparse-checkout）與各平臺 2.33.0+ 偵錯埠說明</summary>

| 模組 | 說明 |
| :--- | :--- |
| `theme` | Codex 淺色 (`codex-pure-white`) 與深色 (`codex-dark`) 淺色與深色主題與自訂字型 |
| `i18n` | 台灣繁體中文介面與 Electron 原生右鍵選單在地化（`2,000+` 條翻譯項目，`WeakMap` 直接更新） |
| `metrics` | 即時對話四態指示、一/二級用量面板、每輪統計、分割畫面多對話支援與模型額度（含可選 SSH Remote） |
| `fixes` | 設定彈出視窗路由死鎖修復與 `Cmd/Ctrl + -/=/0` 縮放鍵盤快捷鍵 |
| `suggest` | 輸入欄下一句預測（Ghost Text + `Tab` / `→` 補齊，預設關閉） |

**跳過 `assets/` 與 `tests/` 精簡拉取（全平臺通用）：**

```bash
git clone --depth=1 --filter=blob:none --sparse https://github.com/nkjDSLcvanv/antigravity-codex-theme.git
cd antigravity-codex-theme
git sparse-checkout set core user
node install.mjs install --only i18n,metrics
```

也可透過 `node install.mjs sparse-paths --only i18n` 輸出最小單模組檔案清單，配合 `git sparse-checkout set --no-cone ...` 與 `--minimal` 實現極簡拉取。

**跨平臺與 Antigravity `2.33.0+` 說明**：已覆蓋 Antigravity `2.31.0` ~ `2.35.2`（macOS `LaunchAgent`、Windows `schtasks`/快捷方式、Linux `systemd --user`/`.desktop`）。`2.33.0+` 預設關閉 `DevToolsActivePort`，需 `--remote-debugging-port=0` 啟動——macOS 預設單圖示模式僅在冷啟動前 `12s`（自動更新 `25s`）內接力補參，不中斷執行中的對話；Windows / Linux 自動寫入快捷方式或 `.desktop` 併相容 `~/.antigravity/argv.json`。

</details>

<details>
<summary>展開：常用運維、更新、回復與測試指令</summary>

| 指令 | 用途 |
| :--- | :--- |
| `node install.mjs install [--channel auto\|stable\|insiders] [--only <features>] [--minimal] [--with-launcher] [--sync-user]` | 部署外掛並註冊背景自啟服務 |
| `node install.mjs update [--check] [--ref <branch\|tag>]` | 檢查 GitHub 更新並直接升級（驗證雜湊、自動備份 `core.prev/`，保留 `user/`） |
| `node install.mjs relaunch [--channel auto\|stable\|insiders] [--force]` | 攜帶 `--remote-debugging-port=0` 重啟 Antigravity 並驗證注入（含 15s 活躍對話保護） |
| `node --disable-warning=ExperimentalWarning install.mjs doctor` | 檢查 Node 版本、CDP 狀態、`core/manifest.json` 雜湊及頁面掛載狀態 |
| `node --disable-warning=ExperimentalWarning install.mjs verify [--safe-mode]` | 單次注入並驗證；`--safe-mode` 跳過 `user/` 自訂指令碼以便排障 |
| `node install.mjs rollback` / `uninstall` | 回復至上一份 `core/` 備份 / 停止服務並還原英文介面與原生樣式 |
| `npm run check` / `npm test` | 驗證全部 `.mjs` 與拼接後的前端指令碼語法，執行 77 項 `node:test` 單元測試 |

</details>

## 功能詳細說明

### 1. 嵌入式設定面板與一鍵更新

在 Antigravity 原生設定彈出視窗（`內建瀏覽器` 下方）嵌入 **Codex 主題** 分頁，日常切換無須手改 JSON：

- **統一視覺化控制**：分組管理核心開關、6×6 側邊欄額度樣式、自訂字型下拉、輸入預測兩層式模型選擇器、`sshHosts` 主機標籤與狀態列偏好，修改即時寫入 `user/config.json` 並即時重新載入；關閉在地化後設定頁同步切回英文。
- **手動更新與面板內直更新**：標題旁提供手動更新（`↻`），底部 **版本與更新** 卡片支援檢查 Release / `main` 差異並一鍵升級，自動備份 `core.prev/` 並保留 `user/`，無須重新啟動應用。

![原生嵌入式 Codex 主題設定面板與二級模型選擇器](assets/settings-panel.png)

### 2. 模型額度顯示（側邊欄與統計面板底部）

採用低噪聲 **Ink 剋制墨色體系**（常規炭墨 / `≤25%` 暖金 / `≤10%` 磚紅，淺色與深色自動適配），即時讀取目前帳號各模型群組的 `5h` 與 `7d` 剩餘額度及具體重設時間（如 `2:38 後重設`、`週二 09:39`）：

- **6 × 6 自由組合**：目前模型群組支援 `分格`（預設）、`細線`、`雙環`、`儀表`、`點陣`、`精簡`；其他模型群組支援 `標籤細線`、`純文字`（單行精簡卡片）、`迷你分段`、`迷你環`、`兩行`、`不顯示`，統一雙列 Bento 對齊。
- **即時同步與手動更新**：開啟應用先秒出快取並立刻背景拉取最新額度；視窗重新取得焦點（`window.focus` / `visibilitychange`）或倒數計時歸零後自動更新，被動同步原生「查看用量」結果（零額外要求），亦支援**點擊側邊欄額度塊**手動立即更新。
- **雙位置完全獨立開關**：**模型額度**（統計面板底部額度行）與 **側邊欄模型額度**（系統設定上方常駐顯示）在設定面板中拆分為兩個獨立開關，可依需求只開其一或全部開啟，並按各分割畫面選擇的模型自動顯示對應的模型群組。

![模型額度顯示：6 種目前模型群組、其他池自由組合與統計面板底部額度欄](assets/quota-display.png)

### 3. 自訂本機字型（全域 / 分開設定）

在 **設定 → Codex 主題 → 字型設定** 中無須手寫 CSS，直接下拉選擇本機字型（預設 `跟隨 Codex 主題`）：

- **純本機 SFNT 自動發現**：自動掃描 macOS / Windows / Linux 系統與使用者目錄已安裝的 `.ttf` / `.otf` / `.ttc` 字型並區分常規體與等寬體，下拉式選單即時呈現字型預覽並自動貼合彈出視窗邊界。
- **全域與三區獨立生效**：支援 `全域` 模式（保留程式碼等寬）或 `分開設定` 模式分別定製 **UI 介面**、**對話資訊**（含回覆正文、氣泡、檔案引用與輸入欄）及 **程式碼與等寬**（含程式碼區塊、行內程式碼、側邊程式碼審查 diff、編輯器與等寬數值），自動豁免圖示字型。

![自訂本機字型設定與三區獨立作用域預覽](assets/custom-fonts.png)

### 4. 即時對話狀態與用量統計（含分割畫面多對話）

在輸入欄底部工具列嵌入即時指標摘要與四態圓點，將游標移至預覽一級面板，點擊釘選，或逐層展開詳細資料，並在每輪迴復左下角附帶單輪統計與浮動詳細資料卡：

- **動態寬度換行**：`compact`（預設）與 `detailed`（補充 `TTFT`、精確上下文與 `Out`）兩種密度均按輸入欄寬度自動排版——寬屏居中嵌入工具列、不佔額外高度；窄側邊欄、另開問題或空間不足時自動換至底部居中虛線行（`24px` 遲滯防抖）。
- **分割畫面多對話同時監聽**：拖入第二個對話開啟分割畫面時，每個窗格獨立顯示狀態列、同時監聽所屬 UUID 並獨立更新每輪統計與浮動面板，換序或關閉分割畫面自動回收觀察器，彼此獨立。

![狀態列四種自動調整與分割畫面](assets/telemetry-layouts.png)

| 對話狀態 | 圓點樣式 | 觸發條件 |
| :--- | :--- | :--- |
| 就緒 | **藍色常亮** | 連線正常且閒置，按「停止回覆」後會回到此狀態 |
| 執行中 | **藍色閃爍** | 模型串流輸出、`/compact` 壓縮或工具呼叫進行中 |
| 等待或重試 | **黃色脈衝** | 首字/單步等待 `>= 60s`（如跨模型 `/compact` 重算 KV 快取）、模型自動重試或建連耗時 `3s ~ 11s` |
| 連線或執行異常 | **紅色脈衝** | 網路離線、建連超時 `>= 12s`、API/步驟報錯（不含主動取消）或背景心跳超時 `>= 90s` |

![對話狀態：就緒、執行中、等待或重試、連線或執行異常](assets/led-status-states.png)

- **一/二級用量面板與上下文預警**：一級面板展示產生速度（含端對端平均）、上下文比例與剩餘容量、快取命中率及底部目前模型群組的額度；二級面板補充 TTFT、思考/正文拆分、本輪多步彙總與對話累計用量（上下文 `>= 75%` 黃色預警、`>= 90%` 紅色臨界，支援 `/compact` 過程與摘要提示）。

![一級概覽、二級詳細資料、上下文預警及每輪對話尾部統計](assets/telemetry-bento-panels.png)

![每輪對話尾部統計與浮動詳細資料卡](assets/turn-hover-card.png)

<details>
<summary>展開：SSH Remote 遠端唯讀統計（可選，預設關閉）</summary>

在 **設定 → Codex 主題** 開啟並新增主機別名（不掃描 `~/.ssh/config`，需遠端具備 `python3` 且可無密碼 SSH）。背景透過單條常駐 `ssh` 對話執行純明文唯讀指令碼 `~/.gemini/antigravity/codex-theme-remote/metrics_reader.py --serve`（無 `base64`/`exec`/`-c`，企業 HIDS 友好），以 `sqlite3` `mode=ro` 讀取最新 WAL，**在遠端剝離全部正文、Prompt 與 Checkpoint 文字**，僅回傳去識別化數值後設資料並在本機純記憶體解析，不複製任何 `.db` 檔案。

```json
{
  "modules": { "sshRemote": true },
  "sshHosts": ["node032"]
}
```

</details>

### 5. 輸入欄下一句預測（可選，預設關閉）

開啟後在回覆結束時的空輸入欄顯示 Ghost Text，按 `Tab` / `→` 補齊、輸入或 `Esc` 隱藏；支援在設定面板透過 `agy models` 二級選單切換模型與 `Thinking effort`（建議 `Gemini 3.8 Flash Low`），關閉後立即停止背景程序、零額外消耗。

![輸入欄下一句預測 Ghost Text 與 Tab 補齊](assets/prompt-suggestions.png)

### 6. 台灣繁體中文介面、淺色與深色主題與實用修復

- **台灣繁體中文介面與原生右鍵選單**：內建 `2,000+` 條翻譯項目（覆蓋 Antigravity `2.30.x` ~ `2.35.2+`、額度耗盡/AI 點數動態提示與 **Electron 原生右鍵多級選單**，保留英文模型名與單字專案/分組/分支名防誤翻），`WeakMap` 直接更新，支援 [user/i18n.override.json](user/i18n.override.json) 覆寫或一鍵切回英文。
- **淺色與深色主題與實用修復**：純白淺色（`#FFFFFF` / `#F9F9F9`）與中性炭灰深色（`#181818` / `#232323`）搭配同心圓角浮動輸入欄；內建設定彈出視窗路由死鎖修復、`Cmd/Ctrl + -/=/0` 縮放鍵盤快捷鍵與 `2.33.0+` 單圖示冷啟動接力。

## 自訂與解除安裝

日常偏好建議直接在 **設定 → Codex 主題** 中修改，即時寫入 `~/.gemini/antigravity/codex-theme/user/config.json` 並即時重新載入，升級時自動保留 `user/`。如需解除安裝，執行 `node install.mjs uninstall` 即可停止背景服務、清理自啟項並還原英文介面與原生樣式。

<details>
<summary>展開：user/ 高階設定欄位說明（config.json / custom.css / custom.js）</summary>

- [user/config.json](user/config.json)
  - `preset`：`"codex-pure-white"` 或 `"codex-dark"`
  - `themeVars`：覆蓋 `--background`、`--sidebar`、`--primary`、`--ag-composer-*`、`--ag-dark-*` 等變數
  - `telemetryLayout`：`"compact"`（預設）或 `"detailed"`（均動態換行）
  - `telemetryCacheMode`：`"session"`（對話累計）或 `"step"`（單步）
  - `quotaStyle`：`"segments"`（預設）| `"bar"` | `"rings"` | `"gauge"` | `"dots"` | `"compact"`
  - `quotaOtherStyle`：`"lines"`（預設）| `"text"` | `"segments"` | `"rings"` | `"rows"` | `"hidden"`
  - `fonts`：`{ mode: "global" | "split", global, ui, chat, code }`，留空跟隨 Codex 主題
  - `modules`：`theme`、`i18n`、`metrics`、`quota`、`quotaSidebar`、`sshRemote`、`promptSuggestions`、`deadlockHealer`、`zoomShortcuts`、`cdpAutoRelaunch`、`customCss`、`customJs`
  - `promptSuggestionModel`（預設 `"gemini-3.8-flash-low"`）、`sshHosts`（顯式主機允許清單）
- [user/i18n.override.json](user/i18n.override.json)：追加或覆蓋翻譯翻譯項目。
- [user/custom.css](user/custom.css) 與 [user/custom.js](user/custom.js)：注入自訂樣式與指令碼，即時重新載入自動清理舊副作用。

</details>

<details>
<summary>展開：原始碼模組結構（core/ 36 模組與 77 項單元測試）與本機建置</summary>

| 定製方向 | 對應檔案 |
| :--- | :--- |
| 淺色與深色主題配色與版面配置 | [core/styles/00-base.css](core/styles/00-base.css)、[10-light-codex.css](core/styles/10-light-codex.css)、[20-dark-codex.css](core/styles/20-dark-codex.css) |
| 原生設定面板與自更新 | [core/runtime/75-settings-ui.js](core/runtime/75-settings-ui.js)、[core/styles/45-settings-ui.css](core/styles/45-settings-ui.css)、[core/daemon/updater.mjs](core/daemon/updater.mjs) |
| 狀態機與用量統計面板 | [core/runtime/40-status-machine.js](core/runtime/40-status-machine.js)、[core/runtime/50-telemetry-ui.js](core/runtime/50-telemetry-ui.js)、[core/daemon/telemetry-renderer.mjs](core/daemon/telemetry-renderer.mjs)、[core/styles/30-telemetry.css](core/styles/30-telemetry.css) |
| 模型額度顯示（5h / 7d） | [core/runtime/55-quota-ui.js](core/runtime/55-quota-ui.js)、[core/styles/35-quota.css](core/styles/35-quota.css) |
| 輸入預測與模型解析 | [core/daemon/prompt-suggest.mjs](core/daemon/prompt-suggest.mjs)、[core/runtime/70-prompt-suggestions.js](core/runtime/70-prompt-suggestions.js) |
| 詞典與依需求分組 | [core/i18n.json](core/i18n.json)、[core/runtime/60-i18n-engine.js](core/runtime/60-i18n-engine.js)、[core/installer/features.mjs](core/installer/features.mjs) |

修改 `core/` 後執行以下指令重建雜湊清單、驗證並本機部署：

```bash
node install.mjs build-manifest && npm run check && npm test && node install.mjs install
```

```text
antigravity-codex-theme/
├── assets/         # README 展示圖
├── core/           # daemon/ · runtime/ · styles/ · installer/ · daemon.mjs · shared.mjs · i18n.json · manifest.json
├── tests/          # 77 項 node:test 單元測試
├── user/           # 個人設定與即時重新載入目錄
├── install.mjs     # 安裝、更新、重啟與運維 CLI
├── SKILL.md        # AI Agent 使用指南
└── LICENSE         # MIT License
```

</details>

<details>
<summary>展開：解除安裝行為與預設保留項</summary>

- **移除與還原**：停止背景程序，清理系統自啟項（macOS `LaunchAgent`、Linux `systemd --user`、Windows 計畫任務/啟動指令碼）及代管的 CDP 啟動引數，還原英文介面與原生樣式。
- **預設保留**：保留 `~/.gemini/antigravity/codex-theme/user/`、`backups/`、`core.prev/` 及 `~/.antigravity/argv.json` 中的 `"remote-debugging-port"` 欄位，如需完整清理，可手動刪除。

</details>

## 致謝與協議

感謝以下社群貢獻者透過 Pull Request 完善本專案：

- [@isdou](https://github.com/isdou)（[PR #1](https://github.com/nkjDSLcvanv/antigravity-codex-theme/pull/1)）：輸入欄下一句預測（Ghost Text + `Tab` / `→` 補齊）
- [@xiaoxiami-zyx](https://github.com/xiaoxiami-zyx)（[PR #3](https://github.com/nkjDSLcvanv/antigravity-codex-theme/pull/3)）：SSH Remote 遠端唯讀統計後設資料擷取與純記憶體解析
- [@chunbin1](https://github.com/chunbin1)（[PR #6](https://github.com/nkjDSLcvanv/antigravity-codex-theme/pull/6)）：冷啟動目標退避重試機制，修復主視窗附著失敗導致的心跳超時
- [@tz8899](https://github.com/tz8899)（[PR #11](https://github.com/nkjDSLcvanv/antigravity-codex-theme/pull/11)）：Electron 原生右鍵選單全鏈路在地化、Antigravity `2.35.x` 翻譯項目擴充及 Windows 測試路徑相容修復

早期調研 Antigravity 的 CDP 注入、`WeakMap` 原地文字替換、SQLite 增量讀取及 `2.33.0` 啟動接力方案時參考了 [Anarcadia/chuanban-antigravity-theme-patch](https://github.com/Anarcadia/chuanban-antigravity-theme-patch)（MIT），在此一併致謝。根據 [MIT License](LICENSE) 開源，歡迎 Fork 與定製。

## English Overview

`antigravity-codex-theme` brings Codex light & dark themes, custom local fonts (with pure-Node SFNT auto-discovery for global or split UI / Chat / Code scopes), Ink 5h/7d model quota display (independent toggles for panel footer and sidebar block, 6×6 mix-and-match styles, instant live refresh on open/focus/reset, passive native-usage sync & click-to-refresh), Traditional Chinese (Taiwan) UI + Electron native right-click context menu localization (`2,000+` in-place `WeakMap` entries with project/branch/group name guards), an embedded native **Settings → Codex Theme** panel with live self-updater, and multi-pane live session telemetry (dynamic width-adaptive wrapping for both `compact` and `detailed` modes, concurrent split-screen multi-conversation tracking, Side Question panes, opt-in read-only SSH Remote, and opt-in Ghost Text prompt suggestions) to Google Antigravity (`2.30.x` – `2.35.2+`) without touching the application bundle. Built as 36 modules with 77 `node:test` unit tests (Node.js `>= 22.13.0`, macOS / Windows / Linux, MIT License).
