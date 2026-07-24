# Critical Thinking Coach

一個以繁體中文進行的批判性思考訓練 Skill。它會根據使用者提供的文章，依序建立練習底本、進行互動式練習，並提供嚴格但具體的教練式批改。

## 功能特色

- 將英文或其他外文文章完整翻譯成繁體中文。
- 保留文章標題、章節、段落順序，並加入段落編號。
- 產出可下載的 Markdown 練習底本。
- 訓練辨識事實、背景、主張、理由、證據、例子與結論。
- 訓練找出因果、代表性、穩定性、可執行性等隱含假設。
- 從相反立場、適用範圍及不同職能視角提出批判性問題。
- 每輪固定 3 題，一次只顯示一題，完成三題後才統一批改。
- 平台支援合適表單時優先使用互動式作答；不支援時維持一般對話文字。
- 第三題後會檢查必填項目；若有缺漏，由使用者決定補完或直接批改。
- 六個較難下筆的項目會提供「想一想」與「可以這樣開頭」。
- 批改維持嚴格標準，但改用台灣常用語與容易閱讀的短句。
- 所有判斷都以使用者提供的文章為依據，不擅自補入外部事實。

## 適用平台

本 Skill 採用 [`SKILL.md`](critical-thinking-coach/SKILL.md) 與 `references/` 的 Agent Skills 結構。

- Codex App／ChatGPT 桌面版
- Claude 桌面版
- Codex CLI
- Codex IDE extension
- 其他支援 [Agent Skills 規格](https://agentskills.io/specification) 的 AI 工具

不同 AI 工具的安裝位置及啟用方式可能不同。Codex 使用者可依照下方步驟安裝；其他工具請以該工具的官方文件為準。

## 儲存庫結構

這個儲存庫分成「使用說明」和「實際 Skill」兩個部分。安裝時，請使用內層含有 `SKILL.md` 的 `critical-thinking-coach` 資料夾。

```text
critical-thinking-coach/
├── README.md
└── critical-thinking-coach/
    ├── SKILL.md
    └── references/
        ├── answer-items.md
        ├── classification.md
        ├── coaching-feedback.md
        ├── critical-questions.md
        ├── hidden-assumptions.md
        ├── interaction-flow.md
        └── timed-training.md
```

## 安裝方式

### 方法一：使用 Codex Skill Installer

1. 在這個 GitHub 頁面上方按下 **Code**。
2. 選擇 **HTTPS**，按下複製按鈕取得儲存庫網址。
3. 開啟 Codex，輸入以下內容，並在最後一行貼上剛才複製的網址：

```text
$skill-installer

請安裝這個 GitHub 儲存庫中 critical-thinking-coach/ 路徑的 Skill：
（在這裡貼上剛才複製的 GitHub 網址）
```

Codex 安裝後通常會自動偵測新的 Skill；若沒有出現，請重新啟動 Codex。

### 方法二：使用 Git 安裝

1. 在這個 GitHub 頁面上方按下 **Code**。
2. 選擇 **HTTPS**，複製儲存庫網址。
3. 開啟終端機，輸入 `git clone`，空一格後貼上剛才複製的網址，再按 Enter。
4. 下載完成後，開啟儲存庫，找到內含 `SKILL.md` 的 `critical-thinking-coach` 資料夾。
5. 將整個資料夾複製到個人 Skills 目錄：

   - macOS 或 Linux：`$HOME/.agents/skills/critical-thinking-coach`
   - Windows：`%USERPROFILE%\.agents\skills\critical-thinking-coach`

若目的地已有同名資料夾，請先備份，不要直接覆蓋。

### 方法三：下載 ZIP 後手動安裝

1. 在 GitHub 儲存庫頁面選擇 **Code → Download ZIP**。
2. 解壓縮下載的 ZIP。
3. 找到內含 `SKILL.md` 的 `critical-thinking-coach` 資料夾。
4. 將整個資料夾複製到個人 Skills 目錄：

   - macOS 或 Linux：`$HOME/.agents/skills/critical-thinking-coach`
   - Windows：`%USERPROFILE%\.agents\skills\critical-thinking-coach`

5. 若 Codex 尚未顯示這個 Skill，請重新啟動 Codex。

### 只在單一專案中使用

如果只希望 Skill 在某個專案內生效，可將 Skill 資料夾放在該專案的：

```text
.agents/skills/critical-thinking-coach/
```

其中必須直接包含 `SKILL.md`。

## 確認是否安裝成功

- Codex CLI 或 IDE：輸入 `/skills`，確認清單中出現 `critical-thinking-coach`。
- 也可在提示中輸入 `$critical-thinking-coach`，明確指定使用這個 Skill。
- Codex App／ChatGPT 桌面版：開啟側邊欄的 **Skills** 查看。

## 使用方式

請在同一則訊息中表達訓練需求並貼上文章。

最明確的觸發方式：

```text
我要練習批判性思考

原文：
（在這裡貼上文章）
```

也可以使用：

```text
幫我用這篇文章做批判思考訓練

內容：
（在這裡貼上文章）
```

只有文章、沒有提出訓練需求時，Skill 不會自動啟用。只有提出訓練需求、沒有附上文章時，教練會請你先提供文章。

## 操作流程

### 1. 建立練習底本

教練會先檢查文章、保留原始結構並加入段落編號。

- 外文文章：完整翻譯成繁體中文。
- 繁體中文文章：保留原文，不重新翻譯。
- 輸出檔名：`YYYY-MM-DD - 練習底本.md`。

完成後會先交付練習底本，不會立刻出題。

### 2. 選擇訓練模式

| 模式 | 內容 |
| --- | --- |
| A. 完整訓練 | 分類 → 隱含假設或前提 → 批判性提問 |
| B. 分類專項訓練 | 辨認內容在論述中的主要功能 |
| C. 隱含假設或前提專項訓練 | 找出論點依賴但未明說的條件 |
| D. 批判性提問專項訓練 | 提出能檢驗論點與揭露盲點的問題 |
| E. 30 分鐘限時訓練 | 聚焦文章核心論點並提供建議時間 |

### 3. 回答每輪題目

每輪固定 3 題，但一次只顯示一題。回答第 1 題後才會看到第 2 題，回答第 2 題後才會看到第 3 題；前兩題回答後不會先收到提示或批改。

若平台有能收集本題所有必填文字的選項或表單功能，教練會優先使用；若沒有，就直接在對話視窗顯示一般文字題目，不使用展開區塊或模擬下拉選單。

判斷依據、與上下文的關係、必要性、假設失效後的影響、提問的重要性及對結論的影響，會附上簡單小問句與開頭句型。這些內容只幫助下筆，不會暗示答案，也不是新的必填項目。

### 4. 接受教練式批改

收到第 3 題答案後，教練會先檢查三題的必填項目。若有缺漏，會說明第幾題缺少什麼，並讓使用者選擇：

1. 補完缺少的項目。
2. 依現有答案直接批改。

三題完整，或使用者選擇直接批改後，教練才會一次批改三題。選擇直接批改時，未回答的項目會標示為「未作答」，不會由教練自行補寫。

教練會用台灣常用語和短句，依照以下五段批改：

1. 這題的判斷。
2. 你做對的地方。
3. 還要補強的地方。
4. 可以怎麼修改。
5. 一種參考寫法。

合理但不同的答案不會因為和參考答案不同，就直接被判定為錯誤。

### 5. 決定是否繼續

每輪批改後都會停止，等待使用者決定是否進入下一輪，不會自動繼續。

## 適合使用的內容

- 中文或外文文章
- 商業與管理文章
- 新聞評論與專欄
- 產業分析
- 個案研究
- 研究摘要
- 具有主張、理由或結論的文字

## 使用限制

- 這不是一般閱讀測驗、單字測驗、文法教學或知識問答工具。
- 不會用摘要取代完整翻譯。
- 不會使用文章外的資訊判定回答是否正確。
- 若文章沒有足夠資訊，會直接說明無法確定。
- 若問題要求文章中沒有提供的資訊，會回答不知道，並說明文章未提供該資訊。
- 互動式選項或表單由平台能力決定，無法保證每次都會出現；無法使用時會自動改成一般對話文字。
- 其他 AI 工具即使支援 Agent Skills，也可能有不同的檔案位置、工具權限或輸出能力。

## 參考文件

- [Skill 主流程](critical-thinking-coach/SKILL.md)
- [作答項目說明](critical-thinking-coach/references/answer-items.md)
- [逐題互動與完整性檢查](critical-thinking-coach/references/interaction-flow.md)
- [分類練習規則](critical-thinking-coach/references/classification.md)
- [隱含假設練習規則](critical-thinking-coach/references/hidden-assumptions.md)
- [批判性提問規則](critical-thinking-coach/references/critical-questions.md)
- [教練式批改規則](critical-thinking-coach/references/coaching-feedback.md)
- [30 分鐘限時訓練規則](critical-thinking-coach/references/timed-training.md)

## 官方文件

- [OpenAI：Build skills](https://learn.chatgpt.com/docs/build-skills)
- [Anthropic：Visual and interactive content](https://support.claude.com/en/articles/13641943-visual-and-interactive-content)
- [Agent Skills 規格](https://agentskills.io/specification)
- [GitHub：About the repository README file](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)
