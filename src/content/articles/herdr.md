---
title: "Herdr 是什麼？讓 Claude Code、Codex 互相叫人、交接工作的「值班室」"
description: "Herdr 不是又一個 AI 助理，而是讓你已經在用的終端機 AI 助理（例如 Claude Code、Codex）有地方住、能互相叫人、做完能回報的免費開源工具。這篇用白話講它怎麼靠一個叫 hc 的指令交接工作，以及「交接上下文」到底交了什麼、沒交什麼。"
contentType: "guide"
scene: "核心功能"
difficulty: "中級"
createdAt: "2026-11-24"
verifiedAt: "2026-11-24"
archived: false
order: 5
prerequisites: ["start-ai-agent"]
estimatedMinutes: 10
tags: ["Agent", "Claude Code", "Codex", "整合", "CLI"]
stuckOptions:
  "搞懂 Herdr 是什麼": ["Herdr 是另一個 AI 嗎？", "它跟 Claude Code、Codex 是什麼關係？", "Herdr、herdr-core、Herdr TUI 差在哪？"]
  "交接上下文": ["AI 之間會自動共用記憶嗎？", "「交接」實際上傳了什麼？", "hc 跟 herdr 指令差在哪？"]
  "要不要裝": ["我用 Intel 的 Mac 可以裝嗎？", "我完全沒用過終端機也能用嗎？", "Herdr 免費，那裡面的 AI 也免費嗎？", "一行安裝指令安全嗎？"]
  "關掉與重開機": ["關掉視窗，助理會不會停？", "電腦重開機後，做到一半的工作會不會接著跑？"]
---

> **一句話**：Herdr 不是再請一位 AI 助理，而是**幫你已經請來的助理（Claude Code、Codex 這類）準備一間值班室**：它們各自有位子、做完會舉手、需要你時會亮燈，而且一位可以**用指令叫另一位幫忙，做完再把報告送回來**。你不用在兩個視窗之間複製貼上。

**關鍵字**：Herdr、herdr-core、hc、多 Agent 協作、Claude Code、Codex、終端機、交接上下文

---

## 你的 AI 助理，是不是越開越多、越看越亂？

如果你用過〈[怎麼請 AI 當你的助理？](/articles/start-ai-agent/)〉那樣的方式，你大概已經發現：一個助理做事，另一個助理檢查，效果比一個人包辦好。

然後問題來了。你開了三個視窗：一個在寫、一個在檢查、一個在跑測試。你得自己盯著每一個，判斷誰做完了、誰在等你回答，再把 A 的結果**複製**、**貼到** B 的視窗。

**Herdr 就是在解決這件事。** 這篇不教你一步一步安裝，只先讓你搞懂：它是什麼、不是什麼、「交接」到底怎麼發生。搞懂了，你再決定要不要試。

---

## 先講清楚：Herdr 不是什麼

這是最容易搞錯的地方，先破題：

- **Herdr 不是 AI 助理。** 它自己不會寫程式、不會思考。真正做事的，還是你原本就在用的助理，例如 Claude Code（Anthropic 推出）、Codex（OpenAI 推出），兩者都是住在終端機裡的寫程式助理。
- **Herdr 不會讓助理共用大腦。** 它沒有把 A 的整段對話記憶灌進 B。後面會講它到底交了什麼。
- **Herdr 免費，不代表裡面的助理免費。** Claude Code、Codex 仍照各家方案計費，這是兩件事。

> <img src="/images/dock_head_s.png" alt="鴨編" width="24" style="vertical-align: middle;"> **鴨編的話**：把助理想成幾位各自領薪水的專業人員，Herdr 是**公司的值班室兼總機**：它提供座位、電話和看板，不另外請人。你不會因為辦公室免費，就覺得員工不用發薪水吧？

---

## 先認識三個名字（避免裝錯）

Herdr 官網上有好幾個長得很像的名字，這裡先分開：

| 名稱 | 白話 | 你會看到的指令 |
|------|------|---------------|
| **Herdr（App）** | 有圖形視窗的桌面 App，也有手機版。本文主角 | 用 App 操作 |
| **herdr-core** | 躲在 App 背後真正讓助理「住」的小型程式。App 是它的視窗 | `hc` |
| **Herdr TUI** | 官方稱「最早的 Herdr」，純文字（終端機）介面，另一個獨立程式 | `herdr` |

最重要的一條：**官方明寫，新 App 與 Herdr TUI 各有各的伺服器，彼此不共用助理**，在一邊啟動的，不會出現在另一邊（來源：[herdr.dev](https://herdr.dev/) 常見問題）。所以如果你在網路上看到別篇教學用的是 `herdr` 開頭的指令，那多半是 TUI，不要直接套到新 App。本文講的是新 App 與 `hc`。

---

## 兩張圖，看懂它長什麼樣子

> 圖說先講在前面：下面兩張是官方釋出的**「範例版面」**，由 Herdr 團隊做給發表影片用的，**不是唯一、也不是預設外觀**。Herdr 的版面是用「對你的助理說一句話」就能改的，所以每個人的看起來都不一樣。

![Herdr 範例版面「Board」：把助理分成「需要你／工作中／完成／閒置」四欄卡片，下方並排 Claude Code 與 Codex 兩個終端機](/images/articles/herdr/herdr-layout-board.webp)

*圖 1：官方範例版面「Board」。上半是助理狀態看板（需要你、工作中、完成、閒置），下半是兩位助理各自的終端機。圖片來源：[herdr.dev](https://herdr.dev/) 與 [herdrdev/herdr-layout-examples](https://github.com/herdrdev/herdr-layout-examples)，Apache 2.0 授權，已縮圖並轉為 WebP。*

看這張圖你只要抓一件事：**你不用逐個視窗去看**。看板會告訴你誰在忙、誰做完了、誰「需要你」。需要你的時候才輪到你出場。

![Herdr 範例版面「Code」：編輯器外觀，下方並排 Claude Code 與 Codex 兩個終端機各做同一個網頁的不同部分](/images/articles/herdr/herdr-layout-code.webp)

*圖 2：官方範例版面「Code」。外觀像程式編輯器，下方同一個視窗裡，Claude Code 和 Codex 各做定價頁的一部分。這是版面的樣子，不代表 Herdr 內建編輯器。圖片來源：[herdr.dev](https://herdr.dev/) 與 [herdrdev/herdr-layout-examples](https://github.com/herdrdev/herdr-layout-examples)，Apache 2.0 授權，已縮圖並轉為 WebP。*

兩張圖的共通點：**不同家的助理並排在同一個視窗裡，各做各的**。

---

## 重點：助理怎麼「用 CLI 叫人」？

先補一個詞。**CLI（命令列）** 就是用打字下指令的方式操作電腦，**終端機** 是你輸入這些指令的視窗。完全沒碰過的話，先花 10 分鐘看〈[CLI 是什麼？](/articles/cli-guide/)〉。而 Claude Code、Codex 這類助理，本來就住在終端機裡，所以它們「講得懂指令」。

Herdr 的做法是：給助理一個叫 **`hc`**（herdr-core 的指令）的工具。助理在終端機裡打 `hc`，就能做幾件事。官方首頁的示範長這樣：

```bash
hc run --bg codex "review my diff. Done: hc send t1"
hc send t3 "take another look"
```

不用看懂每個字，我翻成白話：

| 指令 | 白話 |
|------|------|
| `hc run --bg codex "..."` | 請 Codex 開工，並把任務寫在引號裡。`--bg` 是「放到背景做」，你的助理不用停下來等 |
| `Done: hc send ...` | 任務裡的最後一句：「做完，用 `hc send` 通知某某人」 |
| `hc send t3 "..."` | 傳一段話給 3 號終端機（等於幫對方打字並按 Enter） |

另外還有 `hc wait`（等對方做完）、`hc read`（讀對方的畫面，看它做了什麼）。官方 core 頁面的完整範例是：

```bash
hc run --bg --name review codex "review src/x.rs. Done: hc send $HC_TERMINAL_ID"
hc wait review
hc read --lines 60 review
hc send review "also check the tests"
```

這四行的意思是：請一位叫 `review` 的 Codex 去檢查某個檔案，做完回報給我 → 我先等它 → 讀它做了什麼 → 再補一句「順便檢查測試」。

裡面有兩個編號要認一下：`$HC_TERMINAL_ID` 是「我自己這個終端機的編號」（讓對方知道報告要送去哪），前面首頁範例的 `t1`、`t3` 則是各終端機的編號，不是固定值。**看不懂符號沒關係，抓住「叫人、等人、讀結果、補一句話」這四個動作就夠了。**

> <img src="/images/dock_head_s.png" alt="鴨編" width="24" style="vertical-align: middle;"> **換句話說**：這就像主管（Claude Code）對同事（Codex）說：「幫我看這份文件，看完用內線電話打給我。」然後主管繼續做自己的事，不必站在旁邊等。Herdr 提供的是那條**內線電話**和**座位表**，而不是主管或同事。

### 「交接上下文」到底交了什麼？

這是最容易被誤會的地方，一次講清楚。

**交了的：**
- **你寫在命令裡的任務說明**：看哪個檔案、要檢查什麼、做完回報給誰。
- **對方做完後的報告**：官方原話是「報告會出現在你的助理的輸入裡，所以你不用在視窗之間複製任何東西」。
- **隨時補一句話**：`hc send` 可以在對方工作中改任務、回答它的問題。

**沒交的：**
- 官方沒有寫「把 A 助理的整段對話歷史自動灌給 B」。B 知道多少，取決於你（或主助理）在任務裡寫了什麼，以及 B 自己有沒有去讀檔案、讀畫面。

所以「交接」比較像**寫一張交接便條**，而不是**複製一顆大腦**。便條寫得清楚，對方就做得準；這跟〈[Prompt 工程、Context 工程、Loop、Harness 是什麼？](/articles/ai-agent-jargon/)〉裡的道理一樣：**你給的料，決定它做得對不對。** 至於誰負責驗收、誰決定任務怎麼拆，Herdr 不替你決定，這仍是你（或你設計的流程）要做的事，可參考〈[拆解 AI Agent](/articles/ai-agent-anatomy/)〉。

---

## 關掉視窗，助理會停嗎？

官方 FAQ 的說法要分兩種情況：

| 情況 | 會怎樣 |
|------|--------|
| 關掉或更新 Herdr App 視窗 | **沒影響**，助理住在 herdr-core，繼續做 |
| 整台電腦重開機，或 herdr-core 停了 | **程式也停了**。視窗會回到原本資料夾的終端機，但 **Herdr 不會自動把做到一半的工作接回去**，要再叫它做一次 |

簡單說：**關視窗放心，重開機要重來。** 要做很久的工作，開工前先想一下電腦會不會被你重開。

（較早的 Herdr TUI 另有「還原工作階段」的功能，那是另一個程式的另一套規則，不能套到新 App。）

---

## 它值不值得你試？先看這四個條件

截至 2026-11-24，官網資訊如下，**實際以官網為準**，這類工具變得很快：

| 項目 | 內容 |
|------|------|
| 費用 | Herdr App、herdr-core、Herdr TUI 皆為免費、開源（Apache 2.0，白話是：程式碼公開，授權寬鬆，可以免費使用）。裡面跑的 Claude Code、Codex 另外依各家方案計費 |
| 電腦 | macOS（**僅 Apple 晶片**，Intel Mac 官方不提供安裝檔）、Linux、Windows。手機有 iPhone、iPad、Android 版。Mac 怎麼分辨：左上角蘋果選單 →「關於這台 Mac」，寫「晶片：Apple M…」就是 Apple 晶片，寫「處理器：Intel」就是 Intel |
| 帳號 | 官方說明不需註冊 Herdr 帳號，你的終端機畫面不會經過他們的伺服器 |
| 前提 | 你已經有至少一個終端機助理（例如〈[Claude Code 怎麼安裝？](/articles/install-claude-code/)〉裡那種） |

**適合你**：已經在用 Claude Code、Codex，開始想「讓它們分工」，而且不怕開終端機。
**先不用急**：你還在用網頁版 ChatGPT 聊天、沒碰過終端機。那先把〈[怎麼請 AI 當你的助理？](/articles/start-ai-agent/)〉那條路走順，再回來。這篇看不懂也沒關係，Herdr 本來就是給已經在用終端機助理的人，你可以先跳過。

如果你想先理解「多個 AI 分工」的大觀念（不限 Herdr），可以讀〈[多 Agent 協作與蜂群智能](/articles/multi-agent-swarm/)〉。這篇講的是其中一個具體工具。

---

## 🚨 常見的擔心

### 🚨 官網那行 `curl ... | sh` 安全嗎？

官網的安裝方式是複製一行指令貼進終端機。這行指令的意思是「把官方的安裝腳本下載下來，直接交給電腦執行」。這在開發工具圈很常見，但等於**你信任那個網址**。所以：

- **只從官網 [herdr.dev](https://herdr.dev/) 複製**，不要用別人貼在論壇、社群裡的版本。
- Apple 晶片的 Mac 用戶，官方另外提供 `.dmg` 檔，**下載後拖進 Applications** 的方式，不必貼指令。
- 我讀過這份腳本，沒看到要求管理員權限（`sudo`）的動作，檔案是放進你自己的使用者資料夾。但我只能確認腳本內容與官方文件一致，**無法替你保證絕對安全**。不放心就不要裝，先看圖和文件也沒關係。

### 🚨 我貼了指令，說 Intel Mac 不支援

這不是你操作錯。官方目前只提供 Apple 晶片版，Intel Mac 要自己編譯，不建議新手嘗試。

### 🚨 我在網路上看到的指令跟這篇不一樣

先看開頭是 `hc` 還是 `herdr`。`herdr` 開頭的多半是較早的 Herdr TUI，本文講的是 `hc`。兩者不通用。

---

## 明天就能做的一件事

不要一次想把整條多助理流程建起來。小一點：

1. **打開 [herdr.dev](https://herdr.dev/)，把首頁「Your agents run agents」那一段看完**（5 分鐘，不用安裝任何東西）。
2. 用自己的話，在便條紙上寫一句：**「如果我有兩個助理，我想請 A 做＿＿，請 B 檢查＿＿。」** 這就是你的第一張「交接便條」。
3. 如果你已經有 Claude Code 或 Codex、用 Apple 晶片的 Mac、也不怕終端機，再考慮到官網下載頁用 `.dmg` 裝起來。打開 Herdr 後，從分頁列的 `+` 開**一位**助理（Claude Code 或 Codex），跟它打聲招呼就好，不用叫它做大事。第二位等你熟了再加。

> <img src="/images/dock_head_s.png" alt="鴨編" width="24" style="vertical-align: middle;"> **鴨編的話**：多助理協作最大的坑，不是工具不夠強，而是你還沒想清楚「誰負責什麼、做完怎麼交」。工具可以晚點裝，這張便條今天就能寫。

---

## 來源與版本（截至 2026-11-24）

- 官網：[herdr.dev](https://herdr.dev/)、[herdr-core 頁面](https://herdr.dev/core/)、[下載頁](https://herdr.dev/download/)
- 原始碼與授權（Apache 2.0）：[herdrdev 組織](https://github.com/herdrdev)
- 兩張圖片出處：[herdrdev/herdr-layout-examples](https://github.com/herdrdev/herdr-layout-examples)
- 版本標籤：herdr-core v0.1.22、Herdr App v0.1.17、Herdr TUI v0.9.5；版本、平台、費用請以官網為準。
