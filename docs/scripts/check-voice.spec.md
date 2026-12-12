# 語氣驗證器 (check-voice.mjs)

## 模組概述

- **路徑**：`scripts/check-voice.mjs`
- **用途**：依規則設定檔檢查一段中文有沒有照 Ray 的語氣規範寫：繁體台灣用語、慣用寫法、標點排版、節奏，以及 Markdown 文件的格式。

## 相依

- `node:fs`（`existsSync`、`readFileSync`）- 讀設定檔與要檢查的檔案
- `node:path`、`node:url` - 找出設定檔的預設位置、判斷腳本是不是被直接執行
- `node:util`（`parseArgs`）- 解析命令列引數
- `assets/voice-profile.json` - 規則設定檔：每條規則的代號、等級、門檻與詞表都放在這裡

不用裝任何 npm 套件，Node 18 以上就能跑。

## 匯出

### `loadProfile(p)`

讀取規則設定檔。

**參數**：

| 名稱 | 型別 | 說明 |
| ------ | ------ | ------ |
| p | `string` | 設定檔的路徑；沒給就用 `assets/voice-profile.json` |

**回傳值**：`object` - 解析後的設定檔，規則放在 `rules` 陣列裡。檔案不存在時拋出錯誤，內容不是合法的 JSON 時也會拋出錯誤

### `scan(raw)`

前處理：把原文切成一行一筆的紀錄，標出每一行是哪一種內容，並把不該檢查的片段換成空白，讓行號維持不變。

**參數**：

| 名稱 | 型別 | 說明 |
| ------ | ------ | ------ |
| raw | `string` | 原文；各種換行字元都當成同一種 |

**回傳值**：`{ lines: Line[] }` - 一行一筆。`Line` 有 `no`（行號，從 1 開始）、`raw`（原文）、`prose`（遮過之後要檢查的文字，不檢查的行是空字串）、`kind`（行的種類）、`suppressed`（有沒有被停用標記蓋到）、`fenceInfo`（程式碼區塊開頭那一行標的語言，其他行是空字串）

`kind` 的值：

| 值 | 哪一種行 |
| ------ | ------ |
| `frontmatter` | 檔案第一行是 `---` 時，從它到下一個 `---` 為止 |
| `fence-open`、`code`、`fence-close` | 三個以上反引號圍起來的程式碼區塊：開頭行、裡面的內容、結尾行 |
| `table` | 以直線（`\|`）開頭的表格列 |
| `heading` | 1 到 6 個 `#` 加空白開頭的標題 |
| `quote` | 以 `>` 開頭的引用 |
| `prose` | 其他全部，含清單項目與空行 |

### `check(raw, opts)`

主檢查：先用 `scan` 做前處理，再套用設定檔裡的每一條規則。

**參數**：

| 名稱 | 型別 | 說明 |
| ------ | ------ | ------ |
| raw | `string` | 原文 |
| opts.mode | `'doc' \| 'chat'` | 檢查模式；不是 `doc` 的值一律當成 `chat` |
| opts.profile | `object` | 已經讀好的設定檔；沒給就讀預設的那一份 |
| opts.label | `string` | 這份結果的名稱（通常是檔名）；沒給是 `(text)` |

**回傳值**：`{ label, mode, findings, stats }` - `findings` 先依等級（error、warning、info）再依行號排序，每筆有 `rule`（規則代號）、`severity`、`line`（0 表示整份文字）、`message`、`snippet`（出問題的那一行或片段）、`hint`（修正方向；規則沒設就沒有）。`stats` 有 `cjk`（納入檢查的中文字數）、`quotePer10k`（每萬字的左引號數）、`firstPersonPer10k`（每萬字的第一、第二人稱數）、`errors`、`warnings`、`infos`

### 命令列

腳本被直接執行時才會跑命令列流程。進入點 `main` 沒有匯出，也不接參數，直接讀命令列引數。

| 用法 | 檢查什麼 |
| ------ | ------ |
| `check-voice.mjs -m "文字"` | 一段文字 |
| `check-voice.mjs <檔案>...` | 一份或多份檔案，各出一份結果 |
| `check-voice.mjs -` | 從標準輸入讀 |
| 沒給引數，標準輸入接著管線或檔案 | 從標準輸入讀 |

選項：

- `-m`、`--message <文字>`：要檢查的文字。給了它就只檢查這一段，檔案引數不看。
- `--mode doc|chat|auto`：檢查模式，預設 `auto`。副檔名是 `.md` 或 `.mdx` 的檔案走 `doc`，其他檔案、`-m`、標準輸入走 `chat`。寫了這三個以外的值不會報錯，比照 `auto`。
- `--strict`：warning 也算失敗。
- `--json`：輸出 JSON，內容是每個輸入各一筆 `check` 回傳值的陣列。
- `--profile <路徑>`：改用指定的設定檔。
- `-h`、`--help`：輸出腳本檔頭的說明，結束碼 0。

結束碼：0 全過；1 有 error（或 `--strict` 下有 warning）；2 用法錯誤（不認得的選項、設定檔讀不到、檔案不存在、沒有任何輸入）。

## 功能行為

預設設定檔的規則：

| 代號 | 等級 | 抓什麼 |
| ------ | ------ | ------ |
| `simplified-han` | error | 簡體字。同一行只報一筆，列出抓到的字 |
| `cn-term` | error | 確定要換掉的大陸用語，訊息附上台灣的說法。部分詞條有語境排除，接在特定的詞前後時是正常用法，不報 |
| `cn-term-soft` | warning | 要看語境才能判斷的詞，訊息附上可能要換成什麼 |
| `never-phrase` | error | 制式的書面套語：Ray 的語料裡一次都沒出現過的 |
| `reduce-phrase` | warning | Ray 近年幾乎不用的轉場套語 |
| `man-char` | error | 有固定用字的字，訊息附上要換成哪個字 |
| `prefer-form` | warning | 有慣用寫法的詞，訊息附上 Ray 的寫法 |
| `emoji` | error | emoji，勾、叉、星星這類符號字元也算 |
| `cjk-latin-space` | warning | 中文與英文字母、數字緊貼在一起，中間沒空格。同一行最多列 5 組 |
| `halfwidth-punct` | warning | 中文字後面接半形的逗號、分號、問號、驚嘆號，而且再後面是中文字或行尾 |
| `quote-density` | warning | 引號太密：每萬個中文字超過 140 個左引號 |
| `bold-density` | warning | 粗體太密：每萬個中文字超過 140 組 |
| `exclamation-density` | warning | 全形驚嘆號太密：每萬個中文字超過 60 個 |
| `long-sentence` | warning | 一句超過 150 個中文字。用全形的句號、問號、驚嘆號斷句，只在同一行裡算 |
| `fat-paragraph` | warning | 一段超過 4 句，少於 3 個中文字的不算一句 |
| `first-person` | warning | 第一、第二人稱太少：每萬個中文字不到 110 次 |
| `heading-depth` | warning | 比 h3 更深的標題 |
| `code-fence-lang` | warning | 程式碼區塊的開頭沒標語言。只在 `doc` 模式檢查 |
| `table-sep-space` | warning | 表格分隔線的橫線緊貼直線、中間沒空格。只在 `doc` 模式檢查 |

- 規則分兩級：**error** 一定要改；**warning** 要人看語境判斷。設定檔也可以用 info 等級，只列出來，不影響結束碼。
- 規則的代號、等級、門檻與詞表都來自設定檔，腳本只決定每一種規則怎麼比對。規則的種類腳本不認得時直接略過，不報錯。
- 規則有指定模式時，只在那個模式生效。預設設定檔只有 `code-fence-lang` 與 `table-sep-space` 限定 `doc` 模式，其他規則兩種模式都檢查，`heading-depth` 也是。
- 文字類的規則只看一般段落、清單項目與引用。標題、表格列、frontmatter、程式碼區塊不檢查。
- 行內程式碼、網址、圖片、連結（文字連同目標）、HTML 註解與 HTML 標籤先遮掉再檢查。引用某個詞來討論時包進反引號，就不算違規。
- 程式碼區塊只認反引號圍起來的，frontmatter 只認從檔案第一行開始的。
- 三條密度規則與 `first-person` 是整份算一次，行號是 0。納入檢查的中文字太少時不算：密度規則要滿 300 個，`first-person` 要滿 400 個。
- `fat-paragraph` 的一段是連續的一般段落行。空行、清單項目、引用、表格列、標題、程式碼區塊都會把段落切開，數字開頭的行也當成清單。
- 表格列裡的行內程式碼先遮掉，再看分隔線有沒有空格，所以在儲存格裡示範錯誤寫法不會被報。
- 停用標記要寫成 HTML 註解。`check-voice-disable` 到 `check-voice-enable` 之間整段不檢查，`check-voice-disable-next-line` 只讓下一行不檢查。
- 被停用的行連 Markdown 結構的規則也不檢查，中文字數也不算進去。標記出現在哪一行都算數，寫在行內程式碼或程式碼區塊裡一樣會生效。
- 同一行、同一條規則、同一則訊息只報一筆。結果先排 error 再排 warning，同一級依行號排。
- 文字輸出是每個輸入一段：名稱、模式、中文字數，接著每筆問題的行號、訊息、原文片段與修正方向，最後是各級的數量與兩個密度。整份的問題不標行號、改標整份，沒有問題時輸出一行通過。
- 檔案引數不會自己展開萬用字元，要靠 shell 展開。有一個檔案不存在就以 2 結束，不輸出任何結果。
- 透過 symlink 路徑執行時照常檢查：判斷是不是被直接執行之前，會先解開 symlink 再跟腳本自己的位置比對。
- 檢查不出來的：比喻自不自然、該問的有沒有問，這些還是要人看。

## 測試行為

測試檔沒有用 describe 分組，下面的分類對應測試檔裡的分段。

### profile 本身

- profile 應有 rules，且每條都應有 id / severity / type
- rule id 不應重複

### 前處理：程式碼與 frontmatter 不該被檢查

- scan 應標出 frontmatter / code fence / 表格 / 標題
- 違規詞在程式碼區塊裡時，不應報
- 違規詞在行內 code 或網址裡時，不應報

### 台灣用語

- 出現簡體字時，應報 error
- 出現大陸用語時，應報 error 並給台灣替代詞
- `代碼` 接在股票、錯誤這類詞後面時，不應報；指原始碼時應報
- 寫 `用戶端` 時，不應報；單寫 `用戶` 時應報
- 用的是乾淨的台灣用語時，不應有 cn-term

### 慣用寫法

- 寫 `蠻` 時，應報 error；寫成「滿」時不應報
- 寫 `簡單來說`、`舉例來說`、`但是` 時，應提醒改成 Ray 的寫法

### 制式套語

- 出現語料實測 0 次的制式套語時，應報 error
- never-phrase 清單不應包含 Ray 實際會用的詞
- 出現 reduce-phrase 的詞時，應只給 warning

### 標點與排版

- 出現 emoji 時，應報 error
- 中英之間沒空格時，應被抓到
- 中文句子裡出現半形標點時，應被抓到

### 節奏

- 段落過厚時，應被抓到；一句一段時不應報
- 只是句子長時，不應被判（Ray 的句子本來就長）
- 第一人稱密度過低時，應被抓到

### markdown 文件（只在 doc 模式）

- 出現 h4 時，應被抓到
- code fence 沒標語言時，應被抓到
- 表格分隔線沒空格時，應被抓到

### 整體

- 一段像 Ray 的文字應該零 error
- stats 應回報「」與第一人稱密度
- findings 應依嚴重度排序，error 在最前面
- 同一行同一規則重複命中時，不應重複回報

### 停用標記

- 在 check-voice-disable / enable 區塊內時，不應檢查
- check-voice-disable-next-line 應只跳過下一行
- 停用標記也應套用到 markdown 結構規則（h4 / fence 語言）

### 新增的用語與模式

- 出現擴充後大陸用語表裡的常見詞時，應被抓到
- 寫 `筆者` 時，應提醒改成「我」
- doc 模式應檢查 markdown 格式，chat 模式不應檢查
- 已移除的部落格專用規則不應在 profile 裡

### table-sep 誤判修正

- 表格行的行內 code 裡示範錯誤分隔線時，不應報

### 從命令列執行

- 透過 symlink 路徑執行時，應照常執行並輸出結果
