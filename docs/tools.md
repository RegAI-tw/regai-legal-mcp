# Tool reference

The RegAI Legal MCP exposes 12 tools (`search_domain_corpus` and `get_domain_document`, over 金融法規, 經濟法規, 智慧財產, 租稅法規, 勞動法規, 央行法令, 公平交易 and 消保法規, return results on MCP Pro). All are read-only and idempotent
(`readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`).
Text inputs (queries, law names, phrases) are **Traditional Chinese**.

Most assistants pick the right tool on their own; this page is for checking
what is possible and for writing better prompts.

- [Laws](#laws): `search_law`, `search_law_titles`, `get_article_by_number`,
  `get_law_hierarchy`, `get_law_details`
- [Court decisions](#court-decisions): `search_decisions`,
  `search_decisions_exact`, `get_decision_details`,
  `search_grand_chamber_decisions`
- [Financial regulations](#financial-regulations-金融法規), [economic regulations](#economic-regulations-經濟法規), [intellectual property](#intellectual-property-智慧財產), [tax regulations](#tax-regulations-租稅法規), [labor regulations](#labor-regulations-勞動法規), [central bank regulations](#central-bank-regulations-央行法令), [fair trade regulations](#fair-trade-regulations-公平交易) and [consumer protection regulations](#consumer-protection-regulations-消保法規):
  `search_domain_corpus`, `get_domain_document` (MCP Pro), `find_standard_contract` (every plan)

Case-type codes used by the decision tools: `C` 憲法 (constitutional),
`V` 民事 (civil), `M` 刑事 (criminal), `A` 行政 (administrative),
`P` 懲戒 (disciplinary).

---

## Laws

### `search_law`: Search Taiwan law articles

Search law articles by legal concept, keyword, or a specific article
reference. Hybrid (semantic + keyword) search over laws only, not court
decisions. Use it when you don't yet know which article applies. Returns
matching articles with law name, article number, relevance and text;
historical versions are marked.

When to use another tool instead:
- you already know the law and article number → `get_article_by_number`
- you only need a law's official name → `search_law_titles`
- court rulings → `search_decisions`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | Concept or keywords, e.g. `民法 侵權行為`, `勞動基準法 資遣費`; an article reference like `民法第184條` also works |
| `limit` | integer | no | Maximum results (default 5) |

Example: `{"query": "勞動基準法 資遣費", "limit": 5}`

### `search_law_titles`: Resolve a law name

Resolve a full or partial law name to the official name(s). Use it first when
unsure of the exact name before `get_article_by_number`,
`get_law_hierarchy` or `get_law_details`. To find articles by topic, use
`search_law` instead.

Returns a numbered list: an exact match first, then names starting with the
query, then other names containing it; at most 50, with the total when more
match.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | Full or partial law name, e.g. `個人資料`, `營業秘密` |

### `get_article_by_number`: Get law articles by number

The exact text of one article, or of up to 10 articles of the same law in one call
(counted as one call). Returns the current version and, for a pending amendment, its
historical counterpart too. Articles that cannot be found are named; the others are
returned.

Use it to get an article's exact text before citing it by number, including articles of
laws other than the one searched. An article
not found here should not be cited by number as if verified.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `law_name` | string | yes | Official law name, e.g. `民法`, `中華民國刑法`, `勞動基準法` |
| `article_number` | string | one of the two | One article, as in the law, without 條: `184`, `12-1`, `1211-1` |
| `article_numbers` | string[] | one of the two | Several articles of this law, at most 10: `["184", "185", "191-2"]` |
| `lang` | string | no | `en` for the official government English translation when one exists (about 21% of laws); omit or `zh-TW` for Chinese |

Examples: `{"law_name": "民法", "article_number": "184"}`,
`{"law_name": "民法", "article_numbers": ["184", "185", "191-2"]}`

### `get_law_hierarchy`: Get a law's outline

The chapter / section / article outline of one law, to orient in a large
statute before fetching articles.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `law_name` | string | yes | Official law name, e.g. `公司法` |

### `get_law_details`: Get a law's full text

The full text of an entire law (all articles, with chapter and section
headings) as Markdown. For one article prefer `get_article_by_number`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `law_name` | string | yes | Official law name, e.g. `公司法` |

---

## Court decisions

Coverage: an apex-tier subset of Judicial Yuan decisions (Supreme Court,
Supreme Administrative Court, Constitutional Court, Disciplinary Court,
Intellectual Property and Commercial Court, Grand Chamber rulings). District
and high courts are not included.

Also included: all 813 Council of Grand Justices Interpretations
(司法院大法官會議解釋, 釋字第1–813號) from the Constitutional Court (憲法法庭).
They are final, apex-level constitutional interpretations, equivalent in rank
to today's Constitutional Court judgments. `search_decisions` and
`search_decisions_exact` return them next to court decisions (shown as
釋字第N號; case type `C` includes them, `V`/`M`/`A`/`P` filters do not), and
`get_decision_details` reads one in full. Attached files (opinions, petitions)
are listed as links, not extracted. Cite as 釋字第N號; source: 憲法法庭.

The Constitutional Court's **judgments** (憲法法庭判決, 憲判字; from 2022, judgments
only, not rulings/裁定) are included the same way, with the same rank: shown as
憲法法庭111年憲判字第N號判決, returned by `search_decisions` and
`search_decisions_exact` (case type `C`), and read in full with `get_decision_details`
by jid (`JCCC,111,憲判,8,20220527`) or as `111年憲判字第8號` (holding, reasoning, the
participating justices, related laws). Opinions, the full text and the case files are
listed as links, not extracted. Source: 憲法法庭.

### `search_decisions`: Search Taiwan court decisions

Search decisions by legal concept, fact pattern or keyword; hybrid search,
reranked by relevance. Returns the most relevant decisions, not every match.
No decision (court ruling, 釋字 or 憲判字) is ever left out by its date: the
ranking is by relevance only, and `order: "newest"` lists the same relevant
decisions newest first.

When to use another tool instead:
- every decision containing a literal phrase, or an exact count →
  `search_decisions_exact`
- which interpretation prevails where panels diverged (大法庭,
  統一法律見解) → `search_grand_chamber_decisions`
- the text of statutes → `search_law`

A citation works as the query too, e.g. `最高法院 112年度台上字第1234號`:
the matching decision ranks first. The same number can exist in civil and
criminal matters, so check the court/case-type code, date and 案由.

Each result row shows the citation, decision date, 案由, relevance, section
and `jid`; read a result in full with `get_decision_details` (by its `jid`).

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | e.g. `車禍 過失責任`, `勞資 資遣費 認定` |
| `limit` | integer | no | Maximum results (default 15) |
| `case_types` | string[] | no | Any of `C`, `V`, `M`, `A`, `P`; omit for all. Set only when the user asks to limit the case type, not from words in the query |
| `sources` | string[] | no | Limit the kinds of decisions: `decisions` (court rulings), `judgments` (憲法法庭判決, 憲判字), `interpretations` (大法官解釋, 釋字) or `constitutional` (both); omit to search everything. Set only when the user asks to limit the source |
| `order` | string | no | `relevance` (default) or `newest`: the same relevant decisions, newest decision date first. Nothing is filtered by date. Use `newest` only when the user asks for the latest decisions or a chronological list |

Example: `{"query": "借名登記 返還請求", "case_types": ["V"]}`

### `search_decisions_exact`: List decisions containing exact phrases

Lists **every** decision whose text contains all the given literal phrases,
newest first, with the exact total on the first page. Matching is literal
(whitespace ignored), never by meaning: use `search_decisions` for concepts.
Each row gives the citation, date, 案由, match count, `jid` and the first
matching passage. There is no date filter: every matching decision can be
reached.

**Complete lists.** With `all: true`, one call returns up to 100 decisions as
short rows (citation, date, 案由, `jid`) without the passages. If more match, the
result says how many are left; `page: 2` with `all: true` gives rows 101–200.

**Very common phrases.** A phrase too common to count (e.g. 信賴保護原則,
不當得利) is still listed: newest first, batch by batch, with no exact total.
Each batch ends with a `cursor`; pass it back with the next `page` for the
following (older) batch.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `terms` | string[] | yes | Phrases that must **all** appear, 2–100 characters each, e.g. `["契約承擔"]` |
| `exclude` | string[] | no | Phrases that must **not** appear; `terms` + `exclude` ≤ 6 |
| `court` | string | no | One of `最高法院`, `最高行政法院`, `憲法法庭`, `懲戒法院`, `懲戒法院懲戒法庭`, `懲戒法院職務法庭`, `智慧財產及商業法院`, `大法庭` |
| `case_types` | string[] | no | Any of `C`, `V`, `M`, `A`, `P` |
| `page` | integer | no | 1-based page (default 1) |
| `page_size` | integer | no | Rows per page (default 20, max 50) |
| `all` | boolean | no | Complete list: up to 100 short rows per call; `page_size` is ignored |
| `cursor` | string | no | Only to continue a very common phrase's batch list: the `cursor` the previous batch gave |
| `sources` | string[] | no | Same values as in `search_decisions`; `constitutional` lists 憲判字 and 釋字 as one 憲法審查 block with its own exact total |

Example: `{"terms": ["借名登記"], "exclude": ["信託"], "court": "最高法院"}`

### `get_decision_details`: Get a court decision's full text

The full text of one decision, every fragment in order.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `jid` | string | yes | The decision id exactly as returned by the search tools, e.g. `TPSM,110,台上大,3997,20220428,2`, or a court and case number, e.g. `最高法院112年度台上字第1234號`. With MCP Pro also district, high and other lower court decisions, e.g. `臺灣臺北地方法院112年度訴字第123號`. A Council of Grand Justices Interpretation is read the same way, by its jid (`JCCC,110,釋,812,20211210`) or as `釋字第812號`; a Constitutional Court judgment by its jid (`JCCC,111,憲判,8,20220527`) or as `111年憲判字第8號` |
| `lang` | string | no | `en` returns the official English text of a 釋字 interpretation where one exists; ignored for other decisions |
| `part` | integer | no | Lower court decisions only: a long decision comes in parts; the reply says how many there are |

Lower court decisions are read by exact number only and are not searchable by topic. RegAI's own copy is checked first;
a newer decision is looked up live on the Judicial Yuan's website, within an hourly limit. Several decisions can share a
number: the tool then lists them, each with its `jid`. Later appeals are not shown.

A decision that cites Ministry of Labor rulings by their 字號 ends with 【本裁判引用之勞動部函釋】, listing them with the ids to pass to `get_domain_document` (MCP Pro for the text).

### `search_grand_chamber_decisions`: Search Grand Chamber rulings

Search Grand Chamber (大法庭) rulings: how the Supreme Court (civil and
criminal) and the Supreme Administrative Court resolve divergent legal
interpretations (統一法律見解) and set binding precedent on a point of law.
Covers the full thread for each question: the referral order, the Grand
Chamber's answer, and the final judgment applying it (about 225 decisions).

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | The legal question, e.g. `未遂犯與既遂犯的區分標準`, `借名登記契約的效力` |
| `limit` | integer | no | Maximum results (default 15) |
| `case_types` | string[] | no | Any of `V`, `M`, `A` |

---

## Financial regulations (金融法規)

The Financial Supervisory Commission's regulations (金融監督管理委員會 and its banking, securities
and futures, insurance and examination bureaus), from the commission's law database
(law.fsc.gov.tw): 法律 (statutes), 法規命令 (regulations), 實質法規 (substantive rules such as
the mandatory and prohibited terms of standard-form contracts), 行政規則 (administrative rules),
函釋 (rulings: the regulator's official interpretations) and 公告 (notices).

Every record carries its **category** (法規類別) - a ruling or administrative rule is the
regulator's interpretation, not statute text - and its **status** as of the last update:
已停止適用 (no longer in force), 部分停止適用 (partly repealed), 尚未生效 (not yet in force), or a
repeal or amendment that takes effect on a later date (e.g. 將自民國117年1月1日起停止適用).
Records no longer in force are left out unless `include_repealed`; a record named by its
字號 is always returned, with its status.

**MCP Pro / RegAI Pro.** On the Free plan both tools return an upgrade message instead of
results, and the call is not counted toward the monthly limit.

### `search_domain_corpus`: Search financial regulations

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | A question or keywords, e.g. `境外結構型商品可否以人民幣計價`; or a document number (字號) such as `金管銀法字第11101445721號令` |
| `law_class` | string[] | no | Only these categories: `statute`, `regulation`, `substantive_rule`, `admin_rule`, `interpretation` (函釋), `notice`, `judicial` (司法判解, 經濟法規), `other` |
| `unit` | string | no | Only one issuing unit: `銀行局`, `證券期貨局`, `保險局`, `檢查局` or `本會` |
| `include_repealed` | boolean | no | Include records no longer in force (default false) |
| `limit` | integer | no | Maximum records (default 10, max 20) |
| `domain` | string[] | no | Only these databases: `finance` (金融法規), `economy` (經濟法規), `ip` (智慧財產), `tax` (租稅法規), `labor` (勞動法規), `cbc` (央行法令), `ftc` (公平交易), `consumer` (消保法規); omit for all |
| `record_type` | string | no | 公平交易 only: `rules` or `decisions` (行政決定); omit for both, listed separately |
| `year_from` | integer | no | Earliest issue year (發布日期), inclusive: ROC year (`110`) or Gregorian (`2021`); values up to 200 are read as ROC. Set only when the user asks for a period |
| `year_to` | integer | no | Latest issue year, inclusive |
| `topic` | string[] | no | 智慧財產: these rights: `patent` 專利, `trademark` 商標, `copyright` 著作權, `trade_secret` 營業秘密, `ic_layout` 積體電路電路布局, `optical_disc` 光碟, `other` 其他. 租稅法規: these taxes by law name: `稅捐稽徵法`, `所得稅法`, `所得基本稅額條例`, `營業稅法`, `貨物稅條例`, `特種貨物及勞務稅條例`, `菸酒稅法`, `證券交易稅條例`, `期貨交易稅條例`, `遺產及贈與稅法`, `土地稅法`, `房屋稅條例`, `契稅條例`, `娛樂稅法`, `印花稅法`, `使用牌照稅法`, `關稅法`, `海關緝私條例`. 勞動法規: these 目 (categories): `organization` 組織, `labor_relations` 勞動關係, `labor_insurance` 勞動保險, `welfare_retirement` 勞動福祉退休, `labor_standards` 勞動條件及就業平等, `occupational_safety` 職業安全衛生, `labor_inspection` 勞動檢查, `vocational_training` 職業訓練, `employment_services` 就業服務, `other` 其他 (key or label). 央行法令: these 法規體系 (categories): `general_provisions` 總綱, `organization` 組織, `banking` 業務, `issuing` 發行, `forex` 外匯, `treasury` 國庫, `inspection` 檢查, `it` 資訊, `other` 其他 (key or label). 公平交易: these subjects: `monopoly` 獨占, `merger` 結合, `concerted_action` 聯合行為, `resale_price` 限制轉售價格, `restraint` 限制競爭, `false_advertising` 不實廣告, `deceptive_unfair` 欺罔或顯失公平, `multilevel_marketing` 多層次傳銷, `market_definition` 市場界定, `scope` 行為主體, `industry` 特定事業, `procedure` 程序, `coordination` 行政協調, `other` 其他 (key or label). 消保法規: these categories: `車輛房屋類`, `休閒旅遊類`, `運輸通信類`, `金融保險類`, `文教補習類`, `保育教養類`, `醫療保健類`, `殯葬禮儀類`, `電腦電器類`, `電視育樂類`, `禮券`, `其他`, `主管法規`. Omit for all |

Each result shows the title (with the article or point that matched), category, issuing unit,
字號, date, id (`fsc:GL004294`), status when not plainly in force, and the matching text.
Repeated copies of one title are listed once, under the newest; so are the yearly editions of
one rule (「一百十四年度執行業務者費用標準」, 「一百十三年度…」): the newest year, or the year the query
names (「109年度執行業務者費用標準」), with the other years listed by 年度 and id.

### `get_domain_document`: Get a financial-regulation record

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id_or_number` | string | yes | The id from `search_domain_corpus` (`fsc:GL004294` or `GL004294`) or a 字號; several records can share a 字號 (a 令 and its companion 函), and all are returned |
| `lang` | string | no | `en` for the agency's official English where one exists (about 980 records in all databases, none in 智慧財產; `search_domain_corpus` marks them); omit for Chinese |

With `lang: "en"`, the facts and the status always come from the Chinese record. The English takes the
place of the Chinese text when it translates the current version; an older translation comes together
with the Chinese text and a note. A translation known not to match the current text is not given, and a
record without one returns the Chinese, saying so. The English is the agency's translation, for
reference only.

Returns the record as Markdown: category, issuing unit, 字號, dates, status, content, 編註
(editor's notes), legislative history and attachment links. Source: 金融監督管理委員會主管法規查詢系統.

## Economic regulations (經濟法規)

The Ministry of Economic Affairs' regulations (經濟部 and its agencies: 商業發展署, 水利署, 標準檢驗局,
能源署, 產業發展署, 國際貿易署 and others), searched with the same two tools; pass
`domain: ["economy"]` to search them alone. Sources:

- 經濟部主管法規查詢系統 (law.moea.gov.tw): 法規命令, 實質法規, 行政規則, 函釋 and 公告.
- 商工行政法規檢索系統 (gcis.nat.gov.tw/elaw): the 函釋 and the court rulings (司法判解,
  `law_class: ["judicial"]`) filed under each article of 公司法, 商業登記法, 商業會計法 and related laws.
- 產業發展署 (www.ida.gov.tw): notices.

**Laws already in the laws database are not copied.** A statute or 法規命令 the MOEA administers
that is also in the laws database appears as an article hit marked **綜合法規**, ranked with the
rulings; read it with `get_article_by_number` or `get_law_details`.

**Precedents.** A ruling labelled 判例 (and every 大理院 entry) carries a note on 法院組織法第57條之1:
判例 with no full text on record have ceased to apply, and the others have the same effect as an
ordinary Supreme Court decision.

The `unit` filter takes the MOEA unit's full name, e.g. `經濟部水利署`. Ids look like
`moea:GL001967`, `gcis:cons:9980` (a ruling) and `gcis:case:26` (a court ruling). Same plans as
financial regulations: MCP Pro / RegAI Pro, an upgrade message on Free.

## Intellectual property (智慧財產)

The Taiwan Intellectual Property Office's (經濟部智慧財產局, TIPO) rulings and related rules, searched with the same
two tools; pass `domain: ["ip"]` to search them alone, and `topic` to narrow by right (e.g. `topic: ["copyright"]`).
Sources:

- 政府資料開放平臺 (data.gov.tw): the copyright interpretive letters (著作權解釋令函, about 7,000, from 1981 on;
  those numbered 內著字 date from when the Ministry of the Interior administered copyright) and the 專利師 letters.
- 經濟部智慧財產局 (www.tipo.gov.tw): patent rulings (專利法令函釋, with their date and the articles they concern),
  trademark rulings (商標法令解釋) and TIPO's own rules on trade secrets, integrated circuit layouts and optical discs.

Each hit is tagged with its right, e.g. 〔智慧財產・著作權・函釋（電子郵件）〕; rulings given as e-mail replies are labelled
電子郵件, and some trademark rulings are dated to the month only.

**No repeal marks upstream.** TIPO does not mark a ruling as no longer applying, so every ruling carries a reminder to
check the current text of the article it applies; one made before the last full revision of its statute (著作權法
2003-07-09, 專利法 2011-12-21, 商標法 2011-06-29) is also marked 舊法時期.

**References.** Statutes and regulations are not copied: they appear as article hits marked 綜合法規. TIPO rules that
經濟法規 holds (examination-guideline amendments, operating directions) appear tagged 經濟法規 and open as that record;
when both databases are searched, each is listed once. `get_domain_document` lists the court decisions a ruling cites,
with the `jid` to pass to `get_decision_details` when the decision is in the decisions database.

Ids look like `tipo:cr:電子郵件1150116` (copyright), `tipo:pt:983-23330` (patent) and `tipo:tm:574-66036`
(trademark). Same plans as financial regulations: MCP Pro / RegAI Pro, an upgrade message on Free.

## Tax regulations (租稅法規)

The Ministry of Finance's (財政部, MOF) tax rulings, searched with the same two tools; pass `domain: ["tax"]` to search
them alone, and `topic` to narrow by tax with its law name (e.g. `topic: ["土地稅法"]`). Source: 財政部各稅法令函釋檢索系統
(ttc.mof.gov.tw):

- the rulings (釋示函令) in the latest edition of each tax's compilation (法令彙編), for 18 taxes: 稅捐稽徵法, income tax,
  the income basic tax, business tax, commodity tax, specially selected goods and services tax, tobacco and alcohol tax,
  securities and futures transaction tax, estate and gift tax, land tax, house tax, deed tax, amusement tax, stamp tax,
  vehicle license tax, customs and anti-smuggling (about 7,600);
- the inland-tax rulings issued since (新頒令釋), until a later edition compiles them;
- from the MOF's regulations system (財政部主管法規共用系統, law-out.mof.gov.tw): the 法規命令, 行政規則 (要點, 原則,
  yearly standards such as 執行業務者費用標準) and rulings the compilations do not hold, about 1,900, with their
  amendment history (法規沿革) and attachments. Ids look like `lawout:GL011585`.

Each hit is tagged with its tax, e.g. 〔租稅法規・土地稅法・函釋（令）〕. `get_domain_document` lists the 稅目, the articles
the ruling is filed under in the compilation (法條), the edition it is compiled in (收錄) and, for a newly issued ruling,
its legal basis (法源). A ruling filed under several taxes is one record listing all of them.

**Document numbers.** A ruling can be looked up by its 字號 as written (`台財稅發第3507號`) or without 字
(`台財稅第32058號`).

**Status.** A ruling repealed by a later order, or listed as repealed (已廢止) in the MOF's regulations system, is marked
as such; one that a newer edition of the compilation no longer cites is marked 不再援引; a notice whose period
(「自…至…止」) has ended is marked 已停止適用. All are left out unless `include_repealed`.

**References.** Tax statutes and regulations are not copied: they appear as article hits marked 綜合法規, and law tools
(e.g. `get_article_by_number` on 契稅條例 第2條) end with 【相關專業法規】 naming the 〔租稅法規〕 rulings filed under that
article.

Ids look like `tax:G0340105:台財稅32058` (the tax's law code and the document number). Same plans as financial
regulations: MCP Pro / RegAI Pro, an upgrade message on Free.

## Labor regulations (勞動法規)

The Ministry of Labor's (勞動部, MOL) rules and rulings, searched with the same two tools; pass `domain: ["labor"]` to
search them alone, and `topic` to narrow by 目 (e.g. `topic: ["labor_standards"]`). Sources:

- the MOL's laws and regulations database (勞動法令查詢系統, laws.mol.gov.tw): its administrative rules (行政規則, about
  970), the substantive regulations and regulations the national laws database does not hold, and every ruling,
  interpretive order and notice (函釋・解釋令・公告, about 7,400) on the Labor Standards Act, labor insurance, labor
  pensions, employment services and foreign workers, occupational safety and health, labor disputes, unions and
  vocational training, including those of the former Council of Labor Affairs and the Ministry of the Interior;
- the Occupational Safety and Health Administration's guidelines (指引), labelled 指引 as at the source;
- Workforce Development Agency rules the laws database does not list.

Each hit is tagged with its 目, e.g. 〔勞動法規・勞動條件及就業平等・函釋（函）〕. A ruling takes the 目 of the articles it
relates to, so it can have several. `get_domain_document` lists the 目, the related articles the laws database links
to the ruling (相關法條), the editor's notes (編註) and the apex-tier court decisions that cite the ruling by its 字號
(引用本函釋之裁判), each with its `jid` for `get_decision_details`; `get_decision_details` in turn ends with the
Ministry of Labor rulings a decision cites.

**Status.** A ruling the MOL marks as repealed (廢) is marked 已廢止 or 已停止適用, with the repealing ruling when the
editor's notes name it; one that stops on a future date says so. A ruling only partly repealed is not marked: read
its 編註. Repealed records are left out unless `include_repealed`.

**References.** Labor statutes and regulations are not copied: they appear as article hits marked 綜合法規, and law tools
(e.g. `get_article_by_number` on 勞動基準法 第24條) end with 【相關專業法規】 naming the 〔勞動法規〕 rulings related to that
article. A Ministry of Finance ruling that 租稅法規 also holds is served from 租稅法規.

Ids look like `molint:20241231:勞職授1130207863` (a ruling: its date, 字 and number), `mol:FL015101` (a rule) and
`osha:212505` (a guideline). Same plans as financial regulations: MCP Pro / RegAI Pro, an upgrade message on Free.

---

## Central bank regulations (央行法令)

The Central Bank's (中央銀行) rules and circulars from its laws and regulations database (www.law.cbc.gov.tw), searched
with the same two tools; pass `domain: ["cbc"]` to search them alone, and `topic` to narrow by 法規體系 (e.g.
`topic: ["forex"]`). It holds the administrative rules (行政規則) and substantive regulations (實質法規命令) the national
laws database does not (about 90), and about 490 circulars (行政令函) since 1967, including the notices on the discount
rate and reserve ratios.

**Status.** Rules the source marks as repealed or no longer applicable are left out unless `include_repealed`. The
source marks only some circulars: the status of an unmarked one reads 「來源網站未標示停止適用」 (not marked by the source
as no longer applicable). A note (提醒) lists a later amendment or repeal of the rule a circular relates to, and the
newest document of the same kind, such as the latest discount rate notice.

**References.** Laws and regulations in the national laws database are not copied: they appear as article hits marked
綜合法規. Where the source lists only some articles of a law, only those articles are searched here. A rule issued with the
Financial Supervisory Commission that 金融法規 also holds is served from 金融法規.

Ids look like `cbc:LA03B026` (a rule) and `cbcso:10513` (a circular). Same plans as financial regulations: MCP Pro /
RegAI Pro, an upgrade message on Free.

---

## Fair trade regulations (公平交易)

About 170 rules and interpretations of the Fair Trade Commission (公平交易委員會), from its laws and regulations database
(law.ftc.gov.tw) and its website (www.ftc.gov.tw), searched with the same two tools; pass `domain: ["ftc"]` to search them
alone, and `topic` to narrow by subject (e.g. `topic: ["merger"]`). It holds the disposal directions (處理原則), policy
statements and guidelines, interpretive orders (解釋令), administrative interpretations (行政解釋) and the agreements with
other agencies on who handles what (行政協調).

**Decisions (行政決定).** Also about 5,800 of the Commission's decisions in individual cases since 1992: penalties, and decisions on
mergers and concerted action. With `domain: ["ftc"]` the rules come first and up to 5 decisions follow in their own list;
`record_type: "decisions"` (or `"rules"`) returns one kind only. Without `domain: ["ftc"]` only rules are searched, and a line says
that decisions exist. A decision can be found by its number (`公處字第102192號`). Each shows its status from the Commission's own notes
(已撤銷 revoked, 部分撤銷 partly revoked); no note does not mean it is final. The full record lists the top-court rulings that name
it, and `get_decision_details` lists the decisions a ruling names. Excerpts say which section they come from: 事實 (facts) reports the
parties' statements, not the Commission's findings.

**Article numbers.** The amendment of the Fair Trade Act published on 4 February 2015 renumbered many articles.
Interpretations made before it cite the old numbers; a note on the record gives today's numbers, from the Commission's own
comparison table.

**Status.** Repealed records are left out unless `include_repealed`. An administrative interpretation the source does not
mark reads 「來源網站未標示停止適用」 (not marked by the source as no longer applicable).

**English.** About 45 records have the Commission's English version (`lang: "en"` in `get_domain_document`).

**References.** The Fair Trade Act and the Commission's regulations are in the national laws database: they appear as article
hits marked 綜合法規.

Ids look like `ftc:GL000244`, decisions `ftcd:…`. Same plans as financial regulations: MCP Pro / RegAI Pro, an upgrade message on Free.

---

## Consumer protection regulations (消保法規)

The documents the Consumer Protection Committee (行政院消費者保護會) publishes: 88 sets of mandatory and prohibitory provisions for standard
contracts (定型化契約應記載及不得記載事項), 96 model contracts (定型化契約範本), about 300 rulings (函釋) on the Consumer Protection Act and 7
administrative rules. Source: the committee's pages on ey.gov.tw.

**Two effects.** The provisions bind the business (Consumer Protection Act, Article 17): a clause against them is void, and a required clause
left out still applies. A model contract is for reference only. A model older than the provisions' latest change is marked; the provisions prevail.

### `find_standard_contract`: Find standard contract rules and templates

| Parameter | Type | Required | Description |
|---|---|---|---|
| `transaction` | string | yes | The kind of transaction in everyday Chinese, e.g. `租房子`, `健身房`, `買預售屋` |

Every plan. Returns which documents exist, since when they apply, the review period (審閱期間), the agency in charge, ids and source links. When
nothing matches, it lists the names of all contract types, so the assistant can choose one and call again. No match means the register
has no such document, not that no rule exists.

Read the text with `get_domain_document` (the id as given), or search it by clause with `search_domain_corpus` and
`domain: ["consumer"]`: MCP Pro / RegAI Pro, an upgrade message on Free.

---

## Errors and limits

- A tool that finds nothing returns a short message saying so (in Chinese).
- Internal errors return a generic message; details are never exposed.
- Over-quota or rate-limited calls, and agency-regulation tools on the Free
  plan, return a tool result marked as an error (`isError: true`) that names
  the limit (on the Free plan, with an upgrade link), so your assistant can
  tell you. Plans: see the [README](../README.md#plans-and-limits).
