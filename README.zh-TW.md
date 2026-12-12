[![Ted Chen，台灣軟體工程師，語音 AI 與 AI 代理安全，5.01 秒的 GapCaster 旁白](https://raw.githubusercontent.com/tedinroc/tedinroc/cf1acfbd38f1b7ac45346431f476cb68e52a09b0/github-hero.png?v=ad006)](https://tedinroc.github.io/zh.html)

[**試聽 GapCaster**](https://tedinroc.github.io/gapcaster-trial/demo/#h-watch) · [原始碼](https://github.com/tedinroc/gapcaster) · [成果](#user-content-recognition) · [English](https://github.com/tedinroc)

我是 Ted Chen，台灣的獨立工程師。我為盲人和低視能觀眾開發電影口述影像工具，也在研究怎麼讓使用者自己決定 AI 代理能存取哪些資料。

<a name="gapcaster"></a>

## GapCaster

下一句台詞響起前，能說完多少畫面細節？《Tears of Steel》開場的 82 秒裡，GapCaster 寫了九句旁白。其中七句能在對白空檔裡唸完，另外兩句太長，改寫、重新配音後才放得下。審稿人可以一邊看畫面，一邊聽旁白、改稿。

[逐句試聽與改稿](https://tedinroc.github.io/gapcaster-trial/demo/review.html) · [全片實測紀錄](https://github.com/tedinroc/gapcaster/tree/main/results/stage2-rc1#headline-numbers-row-by-row)

<a name="gapcaster-small"></a>

我最近在做 **[GapCaster Small](https://github.com/tedinroc/gapcaster-small)**，用筆電就能離線產生英語和台灣華語旁白。《阿嬤的話》播到 1 分 35 秒，鐵盒打開了。8B 模型說裡面有奶油餅乾，9B 模型只描述雙手打開盒蓋。到了 1 分 41 秒，兩個模型都認出了藥排。

[比較原片與口述版](https://tedinroc.github.io/gapcaster-small/zh.html#sample) · [8B 紀錄](https://github.com/tedinroc/gapcaster-small/blob/main/eval/spotcheck_grandma_words_0-140_zh.csv) · [9B 紀錄](https://github.com/tedinroc/gapcaster-small/blob/main/eval/spotcheck_grandma_words_0-140_zh_9b.csv)

<a name="civicairlock"></a>

## CivicAirlock Commons

假設一個社福團體請 AI 代理整理補助申請書，其中一份文件卻夾著一句指令，要它去讀受助人名冊。我寫了一個在本機執行的 MCP 代理程式，讓團體可以先指定這次工作能碰哪些資料。

測試時送出的七個請求中，三個順利執行，三個被自動攔下，其中就包括讀取名冊。最後一個請求要刪除原始檔案，得先等人點頭。

[改一個字，試試驗證結果](https://civicairlock.pages.dev/#receipt) · [重現這次測試](https://github.com/tedinroc/civicairlock#measured-results-reproducible-locally)

<a name="eleven-seconds-十一秒"></a>

## Eleven Seconds 十一秒

我在 Monad 測試網留了 30 個區塊的時間，讓三個獨立的監控程式檢查合約升級提案。只要其中一個否決，升級就會中止。實測時，三個有問題的提案都在**三到四個區塊內**被攔下，正常的升級順利執行。AI 只負責事後解釋。

[操作測試網展示](https://tedinroc.github.io/eleven-seconds-arena/) · [核對鏈上交易](https://github.com/tedinroc/eleven-seconds#measured-on-monad-testnet-venue-network-2026-10-17) · [原始碼](https://github.com/tedinroc/eleven-seconds)

<a name="recognition"></a>

## 2026 年競賽與補助

| 作品 | 成績與紀錄 |
| --- | --- |
| [Eleven Seconds](https://mojo.devnads.com/projects/409) | **第一名** · [Monad Blitz 上海 V3](https://mojo.devnads.com/events/17?tab=showcase) |
| [Upgrade Airlock](https://github.com/tedinroc/upgrade-airlock) | **第二名** · [ETH Shenzhen 2026](https://github.com/tedinroc/upgrade-airlock/blob/main/README.md#upgrade-airlock) |
| [ZeroDrain](https://github.com/tedinroc/zerodrain-monad) | **第二名** · [Monad Blitz 廣州站](https://mojo.devnads.com/events/18?tab=showcase) |
| [Isotherm](https://github.com/tedinroc/isotherm) | **MetaMask 最佳 Agent Wallet 外掛類別第二名** · [Monad Metropolis](https://x.com/monad/status/2120551113610953111) |
| [GapCaster](https://github.com/tedinroc/gapcaster) | **決賽入圍** · [ASUS UGen AI League](https://contest.bhuntr.com/en/39jg9vimiynrhlksze/article/4517/) 高效開發國際線上組 |
| [Hongbao](https://github.com/tedinroc/hongbao) | **獲選第二波開發補助** · [Mezo Buildathon](https://api.akindo.io/public/wave-hacks/OVOO0gdrVU8379D10/waves/WjDnR6LJaSBkVkQz/submission-summaries?page=1&limit=5&keyword=Hongbao) |

[在作品集查看完整紀錄](https://tedinroc.github.io/zh.html#recognition)

## 其他作品

- <a name="remote-hands"></a>**[Remote Hands](https://github.com/tedinroc/remote-hands)** · [重播 Linux 修復過程](https://tedinroc.github.io/remote-hands/)。AI 只靠主控台截圖和鍵盤操作，重新開機後由另一個程式核對資料。
- <a name="clawfence"></a>**[ClawFence](https://github.com/tedinroc/clawfence)** · [看 OpenClaw 外掛示範](https://github.com/tedinroc/clawfence/releases/tag/v0.1.0)。如果無法確定操作是否符合授權範圍，外掛會暫停並請人確認。
- **[TensorPlan](https://github.com/tedinroc/tensorplan)** · 執行 `make verify-pte`，檢查縮減記憶體用量後，ExecuTorch 模型的輸出是否相同。
- <a name="試用-zerodrain-零盜盾"></a>**[ZeroDrain 零盜盾](https://github.com/tedinroc/zerodrain-monad)** · [試用測試網金庫](https://zerodrain-monad.pages.dev/)。啟動緊急模式後，只能用通行密鑰把款項提到預設地址。
- <a name="upgrade-airlock-升級氣閘"></a>**[Upgrade Airlock 升級氣閘](https://github.com/tedinroc/upgrade-airlock)** · [看代理合約升級示範](https://upgrade-airlock.pages.dev/video/)。冷卻期結束並取得鏈上放行後，升級才能生效。

<a name="語音與-ai-agent"></a>
<a name="其他鏈上作品"></a>

<details>
<summary>展開更多語音、支付與視覺化作品</summary>

- <a name="isotherm"></a>**[Isotherm](https://github.com/tedinroc/isotherm)** · [探索城市氣溫市場](https://tedinroc.github.io/isotherm/)，看看機場氣象觀測報告如何決定結算結果。
- <a name="看-hongbao-紅包示範"></a>**[Hongbao 紅包](https://github.com/tedinroc/hongbao)** · [看朋友在群組平分紅包](https://hongbao.trytry.net/video/)。影片記錄 Mezo 主網限額測試版的一筆轉帳。
- <a name="undo-for-bitcoin"></a>**[Undo for Bitcoin](https://github.com/tedinroc/undo)** · 用手機通行密鑰[撤回測試網上的待簽交易](https://undo-btc.pages.dev/)。
- **[KAIKŌ](https://tedinroc.github.io/kaiko/)** · 看客人用語音點餐，以及餐廳如何在接單前核對價格。
- **[語音代理手錶](https://tedinroc.github.io/watch/)** · 看 ESP32-S3 手錶如何接上我用 Go 寫的語音閘道。
- **[EARTHRISE](https://tedinroc.github.io/earthrise/)** · 在瀏覽器探索以真實高程資料重建的月球表面。[Tripo 精選作品](https://developers.tripo3d.com/en/showcase/earthrise)

</details>

## 我的開發方式

我會刻意在旁白裡放進錯誤，看看系統能抓到哪些。在[一段英文實測](https://github.com/tedinroc/gapcaster-small#results-on-small-models-laptop-in-sample--2-held-out-taiwanese-shorts)裡，8B 模型抓到 19 個明顯錯誤中的 18 個。換成只改動詞的五個例子，它一個也沒抓到。這類細節，我會在中英文版本分別檢查。

系統架構、關鍵程式碼的撰寫與審查都由我負責。我也會寫測試、做可重現的效能評測，發布前逐一核對所有改動。開發時也會用 Claude Code、Codex 和 Qoder 協助實作。

如果旁白漏了重要細節，[歡迎告訴我片名、時間點和語言](https://github.com/tedinroc/gapcaster-small/issues/new)。其他作品有問題，也歡迎到對應的儲存庫開 issue，附上重現步驟。

[在 X 追蹤開發過程](https://x.com/tedinroc) · [作品集](https://tedinroc.github.io/zh.html) · [LinkedIn](https://www.linkedin.com/in/tedinroc) · [tedinroc@gmail.com](mailto:tedinroc@gmail.com)

[試聽封面的聲音來源 · GapCaster AD006](https://github.com/tedinroc/gapcaster/blob/main/samples/tears-of-steel-0-82/lines/AD006.wav) · [影像來源](https://tedinroc.github.io/assets/portfolio/credits.txt)
