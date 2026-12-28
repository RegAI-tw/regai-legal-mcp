# RegAI 法律 MCP

[English](README.md) · **繁體中文**

讓你的 AI 查台灣法規、法院裁判與專業法規：法條全文、條號查詢、裁判與函釋搜尋，唯讀。

RegAI 法律 MCP 是一個雲端託管的 [Model Context Protocol](https://modelcontextprotocol.io)（MCP）服務，讓 Claude、ChatGPT 等 AI 助理直接查詢台灣法規、法院裁判與專業法規：以概念或關鍵字搜尋法條、依條號取得條文（可附官方英譯）、檢視法規架構、搜尋最高法院等裁判與大法庭裁定、查詢憲法法庭判決與大法官釋字、列出含特定詞句的所有裁判，並可在 MCP Pro 搜尋金融法規、經濟法規與智慧財產（含函釋）。

- **服務位址：** `https://mcp.regai.tw/mcp`（Streamable HTTP）
- **網站與設定說明：** https://regai.tw/mcp
- **安全說明：** https://regai.tw/mcp/security
- **營運：** [RegAI.tw](https://regai.tw)

> 本儲存庫收錄公開文件、MCP 登錄資料（`server.json`）與範例。MCP 伺服器本身為
> 雲端服務，原始碼不在此公開。

## 提供的工具

| 工具 | 功能 |
|---|---|
| `search_law` | 以法律概念、關鍵字或條號搜尋法條 |
| `search_law_titles` | 把完整或部分法規名稱對應到正式名稱 |
| `get_article_by_number` | 依法規名稱與條號取得條文全文，同一法規一次最多 10 條（可選官方英譯） |
| `get_law_hierarchy` | 法規的章、節、條架構 |
| `get_law_details` | 整部法規全文（Markdown） |
| `search_decisions` | 以法律概念、事實或關鍵字搜尋裁判，依相關性排序 |
| `search_decisions_exact` | 列出含特定詞句的**所有**裁判，並提供確切筆數 |
| `get_decision_details` | 依裁判 id（`jid`）取得裁判全文 |
| `search_grand_chamber_decisions` | 搜尋統一法律見解的大法庭裁定 |
| `search_domain_corpus` | 搜尋專業法規：金融法規（金管會主管）、經濟法規（經濟部主管）、智慧財產（智慧局主管）、租稅法規（財政部主管）、勞動法規（勞動部主管）、央行法令（中央銀行主管）與公平交易（公平交易委員會主管）的法律、法規命令、函釋、司法判解等，每筆標示法規類別與適用狀態。**MCP Pro** |
| `get_domain_document` | 依 id 或發文字號取得一筆專業法規全文（可選主管機關英譯）。**MCP Pro** |

完整參數與範例：[docs/tools.md](docs/tools.md)（英文）。

所有工具皆為**唯讀**（標示 `readOnlyHint: true`），只查詢公開法律資料。查詢與法規名稱使用**繁體中文**；用英文提問時，AI 助理會自行轉換。

## 資料來源

- **法規：** 法務部「全國法規資料庫」，含各法規的生效狀態與尚未生效的修正。
- **法院裁判：** 司法院裁判書中的終審層級部分：最高法院、最高行政法院、憲法法庭、懲戒法院、智慧財產及商業法院，以及大法庭裁定。不含地方法院與高等法院裁判。
- **大法官解釋：** 司法院大法官會議解釋全部 813 號（釋字第1至813號；資料來源：[憲法法庭](https://cons.judicial.gov.tw/)），為終局、最高位階的憲法解釋，相當於現行憲法法庭裁判。裁判工具會與法院裁判一併回傳；以 `get_decision_details` 輸入 `jid` 或「釋字第812號」可讀全文。
- **金融法規（MCP Pro）：** 金融監督管理委員會主管法規查詢系統（law.fsc.gov.tw）公開資料：法律、法規命令、實質法規、行政規則、函釋與公告。每筆標示法規類別，以及最近更新時的適用狀態（已停止適用、部分停止適用、尚未生效，或將於某日停止適用或施行）。免費方案呼叫這兩個工具會收到升級說明，且不計入次數。
- **經濟法規（MCP Pro）：** 經濟部主管法規查詢系統（law.moea.gov.tw）、商工行政法規檢索系統依條文彙整的函釋與司法判解（gcis.nat.gov.tw/elaw），以及產業發展署的公告。已收錄於法規資料庫的法律與法規命令不另存一份，以「綜合法規」條文結果呈現。只搜尋經濟法規時，加上 `domain: ["economy"]`。
- **智慧財產（MCP Pro）：** 經濟部智慧財產局的著作權解釋令函（約七千則，政府資料開放平臺）、專利法令函釋與商標法令解釋（智慧局網站），以及營業秘密、積體電路電路布局、光碟等相關規定。智慧局未標示函釋是否停止適用，每則附有提醒：引用前請確認所涉條文的現行規定；作成於主要法律最近一次全文修正前者標示「舊法時期」。經濟法規收錄的智慧局規定以「經濟法規」標示。只搜尋智慧財產時，加上 `domain: ["ip"]`；以 `topic` 限定權利類別。
- **租稅法規（MCP Pro）：** 財政部各稅法令函釋檢索系統（ttc.mof.gov.tw）：所得稅、營業稅、遺產及贈與稅、土地稅、契稅、關稅等 18 個稅目最新一版法令彙編所收錄的釋示函令（約七千六百則），以及其後的內地稅新頒令釋；另收錄財政部主管法規共用系統（law-out.mof.gov.tw）中彙編未收的法規命令、行政規則與函釋（約一千九百則）。每則依所釋示的條文歸列，標示稅目與彙編版本；新版彙編不再援引的函釋標示「不再援引」，預設不列出。稅法本身以「綜合法規」條文結果呈現。只搜尋租稅法規時，加上 `domain: ["tax"]`；以 `topic` 加稅法名稱（例如 `所得稅法`）限定稅目。
- **勞動法規（MCP Pro）：** 勞動部勞動法令查詢系統（laws.mol.gov.tw）的行政規則（約九百七十則）、全國法規資料庫未收錄的實質法規命令，以及全部函釋、解釋令與公告（約七千四百則，含內政部主管時期），涵蓋工資工時、勞工保險、勞工退休金、外國人聘僱、職業安全衛生、勞資爭議、工會等；另收錄職業安全衛生署指引與勞動力發展署部分規定。每筆標示目、字號、相關法條與適用狀態，函釋另列引用該函釋的終審層級裁判（`get_decision_details` 也會列出裁判所引用的勞動部函釋）。勞動法律本身以「綜合法規」條文結果呈現。只搜尋勞動法規時，加上 `domain: ["labor"]`；以 `topic` 限定目（例如 `labor_standards`）。
- **央行法令（MCP Pro）：** 中央銀行法令規章查詢系統（www.law.cbc.gov.tw）中，全國法規資料庫未收錄的行政規則與實質法規命令（約九十則），以及民國六十八年以來的行政令函（約四百九十則），涵蓋外匯、不動產抵押貸款管制、存款準備金、重貼現率、支付清算、鈔券發行、國庫與公債。來源網站僅標示部分令函停止適用：未標示者會註明「來源網站未標示停止適用」，並列出相關規定其後的修正與同類文件最新一則。法律本身以「綜合法規」條文結果呈現。只搜尋央行法令時，加上 `domain: ["cbc"]`；以 `topic` 限定法規體系（例如 `forex`）。
- **公平交易（MCP Pro）：** 公平交易委員會主管法規查詢系統（law.ftc.gov.tw）與公平交易委員會網站的規定與解釋，約一百七十筆：處理原則、規範說明與指引、解釋令、行政解釋，以及與其他機關的協調結論，涵蓋事業結合、聯合行為、獨占、限制轉售價格、不實廣告、欺罔或顯失公平行為與多層次傳銷。民國一百零四年公平交易法修正前作成的解釋，會列出所引條文現在的條號；約四十五筆有英文版。另收錄民國八十一年起的個案行政決定（處分書、結合與聯合行為決定等）約五千八百筆，標示狀態並列出提及該決定的終審法院裁判；以 `record_type` 選擇 `rules` 規定或 `decisions` 行政決定。法律本身以「綜合法規」條文結果呈現。只搜尋公平交易時，加上 `domain: ["ftc"]`；以 `topic` 限定主題（例如 `merger`）。
- **憲法法庭判決：** 憲法法庭判決（憲判字；自 111 年起，僅判決，不含裁定；資料來源：[憲法法庭](https://cons.judicial.gov.tw/)），與大法官解釋同屬終局、最高位階的憲法見解；裁判工具會一併回傳，以 `get_decision_details` 輸入 `jid` 或「111年憲判字第8號」可讀全文。意見書與卷內文書僅提供連結，內文未擷取。

資料定期由官方來源更新。RegAI 與法務部、司法院、金融監督管理委員會、經濟部、經濟部智慧財產局、財政部無隸屬關係。查詢結果僅供研究參考，並非法律意見。

## 開始使用

**RegAI MCP 支援 OAuth**（OAuth 2.1，以 OAuth 2.0 為基礎的 MCP 授權標準），建議以 RegAI 帳號登入的方式連接，不需要 API 金鑰。

**在 Claude 中**：RegAI 法律 MCP 已在 Claude 的連接器目錄上架：開啟 [claude.ai/directory/regai](https://claude.ai/directory/regai)（或在「Customize」→「Connectors」中搜尋「RegAI」），按「Connect」並登入即可，不必貼上網址。

**在 ChatGPT 中**：[RegAI Legal (Taiwan)](https://chatgpt.com/plugins/plugin_asdk_app_6ac313132d7c8191b12c67fe863969a7?q=regai) 已在 ChatGPT 的外掛目錄上架：在 ChatGPT 開啟「Plugins」，搜尋「RegAI」，按「安裝」並以 RegAI 帳號（免費）登入即可，不必貼上網址。

**OAuth 登入連接（建議）**：在其他 AI 助理新增自訂連接器，只要貼上 `https://mcp.regai.tw/mcp`。AI 助理會開啟 RegAI 的登入頁（OAuth），以 RegAI 帳號登入（免費；Email 驗證碼、Google 或 LINE）並按「允許」即可。已確認支援：Claude（網頁版、桌面版、Claude Code）、ChatGPT、Goose。

Claude Code 只要一行指令（第一次使用時登入）：

```bash
claude mcp add --transport http regai https://mcp.regai.tw/mcp
```

**或使用 API 金鑰**（適用不支援登入的 App）：在[帳號頁](https://regai.tw/account)複製金鑰，二擇一：
- 標頭：`Authorization: Bearer 你的金鑰`
- 只能輸入網址的 App：`https://mcp.regai.tw/mcp?key=你的金鑰`

各 App 的設定步驟：[examples/clients.md](examples/clients.md) 與 https://regai.tw/mcp 。

設定好後直接提問，例如「民法第 184 條的內容是什麼？」。更多範例：[examples/prompts.md](examples/prompts.md)。

## 方案與用量

| | 免費 | MCP Pro |
|---|---|---|
| 每月呼叫次數 | 500 | 3,000 |
| 短時間上限 | 20 次，每小時回補 5 次 | 60 次，每分鐘回補 1 次 |
| 需要信用卡 | 否 | 是 |

連線與列出工具不計次；每次呼叫工具計 1 次。最新價格：https://regai.tw/pricing

## 安全與隱私

工具皆為唯讀，只查詢公開資料。登入連接依 MCP 授權規範（OAuth 2.1，強制 PKCE）實作：存取權杖有效 1 小時，更新權杖每次使用都會更換；可隨時在帳號頁的「已連接的應用程式」中斷連線。API 金鑰以雜湊值比對（並加密保存，方便你登入後再次查看），可隨時重新產生或停用。我們不記錄查詢內容，只保留無法還原成文字的
指紋以利除錯。詳見 [SECURITY.md](SECURITY.md) 與 https://regai.tw/mcp/security 。
隱私權聲明：https://regai.tw/privacy

## 客服

- 聯絡我們：https://regai.tw/contact · service@regai.tw
- 文件問題：請在本儲存庫開 issue。

## 授權

本儲存庫的文件與範例以 [CC BY 4.0](LICENSE) 授權。RegAI 服務依[RegAI 服務約定條款](https://regai.tw/terms)提供。

Claude 為 Anthropic 的商標，ChatGPT 為 OpenAI 的商標；其他產品名稱屬其各自所有人，僅用於說明相容性。
