[![Ted Chen，台灣的獨立工程師，開發語音 AI 與鏈上安全工具。封面是 GapCaster 一段 4.07 秒旁白的頻譜圖。](https://raw.githubusercontent.com/tedinroc/tedinroc/0c492d85512375c87c0320a5323c6a775fb05982/github-hero.png)](https://tedinroc.github.io/zh.html)

[體驗 Eleven Seconds](https://tedinroc.github.io/eleven-seconds-arena/) · [試聽 GapCaster](https://tedinroc.github.io/gapcaster/zh.html#sample) · [2026 年成果](#user-content-recognition) · [English](README.md)

我是 Ted，在台灣獨立開發。我做能在筆電上執行的語音工具，也設計讓人有時間攔下異常交易的鏈上系統。下面兩個作品都能直接體驗。

<a name="eleven-seconds-十一秒"></a>

## Eleven Seconds 十一秒 · 攔下一次合約升級

在 Monad 測試網送出升級提案後，三個各自持有金鑰的監控程式會在 30 個區塊內檢查提案。只要其中一個發現提案違反安全規則，就能在鏈上否決這次升級。[操作測試網展示](https://tedinroc.github.io/eleven-seconds-arena/) · [原始碼](https://github.com/tedinroc/eleven-seconds) · [參賽作品頁](https://mojo.devnads.com/projects/409)

<a name="gapcaster"></a>

## GapCaster · 聽見電影對白之間的畫面

打開《Tears of Steel》的同一段場景，比較原片與加入口述影像的版本。GapCaster 在筆電上離線產生旁白，逐句量測長度。有一段對白空檔只有 2.75 秒，它將原本 2.78 秒的旁白調到 2.64 秒，審閱者也能逐句對照影片依據。[比較兩個版本](https://tedinroc.github.io/gapcaster/zh.html#sample) · [播放口述影像片段](https://github.com/tedinroc/gapcaster/blob/main/samples/tears-of-steel-0-140/clip_with_ad.mp4) · [原始碼與計時資料](https://github.com/tedinroc/gapcaster)

<a name="recognition"></a>

## 2026 年競賽與補助

| 作品 | 成績與紀錄 |
| --- | --- |
| Eleven Seconds | [Monad Blitz 上海 V3 第一名](https://mojo.devnads.com/events/17?tab=showcase) |
| Upgrade Airlock | [ETH Shenzhen 2026 第二名](https://github.com/tedinroc/upgrade-airlock#readme) |
| ZeroDrain | [Monad Blitz 廣州站第二名](https://mojo.devnads.com/events/18?tab=showcase) |
| Isotherm | [Monad Metropolis 的 MetaMask 最佳 Agent Wallet 外掛類別第二名](https://x.com/monad/status/2120551113610953111) · [得獎紀錄](https://github.com/tedinroc/isotherm/blob/main/docs/awards/metropolis-metamask-bounty.png) |
| GapCaster | [ASUS UGen AI League 2026 高效開發國際線上組決賽入圍](https://contest.bhuntr.com/en/39jg9vimiynrhlksze/article/4517/) |
| Hongbao | [獲選 Mezo Buildathon 第二波開發補助](https://api.akindo.io/public/wave-hacks/OVOO0gdrVU8379D10/waves/WjDnR6LJaSBkVkQz/submission-summaries?page=1&limit=5&keyword=Hongbao) · [參賽作品頁](https://app.akindo.io/communities/NmgM6k04KCdvpAZ8N/products/Pv1eeQQOVTgXBxv4) |

[在作品集查看完整紀錄](https://tedinroc.github.io/zh.html#recognition)

## 近期作品

- <a name="civicairlock"></a>**CivicAirlock Commons**。零相依本地 MCP `stdio` 意圖防火牆代理，提供中英雙語 WCAG 2.2 AA 人工否決介面與可離線驗證的 SHA-256 稽核收據（36/36 紅隊場景全數通過，規則判定中位數延遲 <0.3 ms）。[線上驗證頁](https://civicairlock.pages.dev/) · [原始碼](https://github.com/tedinroc/civicairlock)
- <a name="clawfence"></a>**ClawFence**。面向 OpenClaw 的工具呼叫意圖防火牆外掛，依任務範圍即時裁決工具呼叫，遇模糊操作則送交單鍵仲裁器並寫入雜湊鏈稽核日誌。[發布版與示範](https://github.com/tedinroc/clawfence/releases/tag/v0.1.0) · [原始碼](https://github.com/tedinroc/clawfence)
- <a name="gapcaster-small"></a>**GapCaster Small**。GapCaster 的持續開發版本，以 ≤10B 開源模型（`Qwen3.5-9B`、`Qwen3-VL-8B` 與 `Qwen3-TTS-1.7B`）離線產生台灣華語與英語口述影像，內建本地 Web 審稿工作台。[專案頁](https://tedinroc.github.io/gapcaster-small/) · [盲人／低視能試聽計畫](https://ad-listen.pages.dev/) · [原始碼](https://github.com/tedinroc/gapcaster-small)
- <a name="試用-zerodrain-零盜盾"></a>**ZeroDrain 零盜盾**。試著更改提款地址，看金庫如何拒絕這筆交易。斷路器啟動後，只有事先登記的通行密鑰能授權提款，款項也只能匯往預設的復原地址。[操作測試網展示](https://zerodrain-monad.pages.dev/) · [原始碼](https://github.com/tedinroc/zerodrain-monad)
- <a name="看-hongbao-紅包示範"></a>**Hongbao 紅包**。朋友點開群組連結就能平分 MUSD 紅包。兩分鐘的影片記錄一筆真實的 Mezo 主網轉帳，領紅包的人也會拿到支付手續費用的 BTC。目前主網測試版設有額度上限。[看兩分鐘影片](https://hongbao.trytry.net/video/) · [原始碼](https://github.com/tedinroc/hongbao)

<a name="語音與-ai-agent"></a>
<a name="其他鏈上作品"></a>

## 更多作品

- <a name="remote-hands"></a>**Remote Hands** 讓 AI 根據主控台截圖及按鍵輸入，修復 Linux 測試伺服器。另一個程式會重新開機、測試 SSH 連線並檢查資料完整性。[重播修復過程](https://tedinroc.github.io/remote-hands/) · [原始碼](https://github.com/tedinroc/remote-hands)
- <a name="isotherm"></a>**Isotherm** 用機場氣象觀測報告結算城市氣溫市場，也提供 MetaMask Agent Wallet 外掛，讓 AI agent 讀取訂單簿及下單。[探索市場](https://tedinroc.github.io/isotherm/) · [原始碼](https://github.com/tedinroc/isotherm)
- <a name="upgrade-airlock-升級氣閘"></a>**Upgrade Airlock 升級氣閘** 要求代理合約先經過冷卻期並取得鏈上放行，才能升級。[觀看展示](https://upgrade-airlock.pages.dev/video/) · [原始碼](https://github.com/tedinroc/upgrade-airlock)
- <a name="undo-for-bitcoin"></a>**Undo for Bitcoin** 讓使用者在公開等待期內，用手機通行密鑰撤回一筆尚待簽署的比特幣支出。[操作測試網展示](https://undo-btc.pages.dev/) · [原始碼](https://github.com/tedinroc/undo)
- **KAIKŌ** 讓客人用語音點餐，伺服器會在接單前核對價格。[看完整點餐錄影](https://tedinroc.github.io/kaiko/)
- **語音 agent 手錶** 把 ESP32-S3 手錶接上我用 Go 寫的語音閘道。[看手錶原型](https://tedinroc.github.io/watch/)
- **EARTHRISE** 用真實高程資料在瀏覽器中重建月球表面。[探索月面](https://tedinroc.github.io/earthrise/) · [Tripo 精選作品頁](https://developers.tripo3d.com/en/showcase/earthrise)

## 我的開發方式

我負責系統架構設計、核心邏輯審查、確定性測試與故障注入驗證，並在部署前逐一檢視每個變更。我會在開發流程中搭配 AI coding agents（Claude Code、Codex、Qoder）加速實作，也因此特別重視可重現的基準測試、對抗式程式碼審查，以及定位大模型在程式碼與中英文輸出中的細微失敗模式。如果遇到展示無法運作，歡迎到對應的儲存庫開 issue，附上重現步驟。

[作品集](https://tedinroc.github.io/zh.html) · [LinkedIn](https://www.linkedin.com/in/tedinroc) · [X](https://x.com/tedinroc) · [tedinroc@gmail.com](mailto:tedinroc@gmail.com)

[封面頻譜取自 GapCaster 的 AD006 旁白](https://github.com/tedinroc/gapcaster/blob/main/samples/tears-of-steel-0-140/lines/AD006.wav) · [作品集影像來源](https://tedinroc.github.io/assets/portfolio/credits.txt)
