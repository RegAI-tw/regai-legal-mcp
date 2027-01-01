# Changelog

Changes to the RegAI Legal MCP service as seen by clients (tools, parameters,
auth, limits). Dates are when the change went live on `https://mcp.regai.tw/mcp`.

## 2027-01-01 — Consumer protection regulations (消保法規) and find_standard_contract

- New tool `find_standard_contract`, on every plan: for a kind of consumer transaction in everyday Chinese (`租房子`, `健身房`), which
  mandatory and prohibitory provisions (定型化契約應記載及不得記載事項, binding on the business) and which model contract (範本, for reference)
  exist, since when, the review period, the agency in charge and source links.
- New content in `search_domain_corpus` / `get_domain_document` (MCP Pro): 88 sets of those provisions and 96 model contracts with their
  full text by clause, about 300 rulings on the Consumer Protection Act and 7 administrative rules, from the Consumer Protection Committee
  (行政院消費者保護會).
- `domain` accepts `consumer`, and `topic` also takes its categories (`車輛房屋類`, `休閒旅遊類`, `金融保險類`, …).

## 2026-12-28 — Fair Trade Commission decisions (行政決定), MCP Pro

- New content in `search_domain_corpus` / `get_domain_document`: about 5,800 decisions of the Fair Trade Commission in individual
  cases since 1992, with their status (已撤銷, 部分撤銷) and the top-court rulings that name them.
- New optional `record_type` (`rules`, `decisions`). With `domain: ["ftc"]` and no value, both come back as separate lists.
- `get_decision_details` lists the Commission's decisions a ruling names.

## 2026-12-25 — Fair trade regulations (公平交易), MCP Pro

- New content in `search_domain_corpus` / `get_domain_document`: about 170 rules and interpretations of the Fair Trade
  Commission (公平交易委員會): disposal directions, guidelines, interpretive orders, administrative interpretations and
  agreements with other agencies. About 45 have an English version (`lang: "en"`).
- `domain` accepts `ftc`, and `topic` also takes a subject: `merger` 結合, `concerted_action` 聯合行為,
  `false_advertising` 不實廣告, `multilevel_marketing` 多層次傳銷, … (key or label).
- Interpretations that cite the Fair Trade Act's article numbers from before 2015 show today's numbers.
- `search_domain_corpus`: an article named in the query (「公司法第11條」) comes first, in every agency database.

## 2026-12-24 — Decisions of every court by case number

- `get_decision_details` also takes a court and case number (`臺灣臺北地方法院112年度訴字第123號`). Top-court decisions: every
  plan. District, high and other lower court decisions: MCP Pro; a refused call on the free plan is not counted.
- Newer decisions not yet in RegAI's copy are looked up live on the Judicial Yuan's website, so the tool is now marked
  `openWorldHint: true`. Lower court decisions are read by number only; the search tools still cover the top courts.
- New optional `part` for long lower court decisions.

## 2026-12-24 — Several articles in one call; official English of agency regulations

- `get_article_by_number` takes `article_numbers`: up to 10 articles of one law in one call, counted as one call. It
  names the articles it could not find and returns the others. `article_number` works as before; one of the two is needed.
- `get_domain_document` takes `lang: "en"` (MCP Pro): the agency's official English for about 980 records, with the date
  of the version it translates. The status always comes from the Chinese record. `search_domain_corpus` marks the
  records that have an English version; searching stays in Chinese.
- The server instructions name all six agency-regulation databases.

## 2026-12-23 — Complete lists of decisions

- `search_decisions_exact` takes `all` (boolean): up to 100 decisions in one call, as short rows without passages, for
  requests such as 「列出所有裁判」. Assistants used to stop after the first page of 20. If more than 100 match, the
  result says how many are left, and `page: 2` continues the list.

## 2026-12-20 — Central bank regulations (央行法令), MCP Pro

- New content in `search_domain_corpus` / `get_domain_document`: the Central Bank's (中央銀行) administrative rules and
  substantive regulations that the national laws database lacks (about 90) and about 490 circulars (行政令函) since 1967.
- `domain` accepts `cbc`, and `topic` also takes a 法規體系 (category): `forex` 外匯, `banking` 業務, `issuing` 發行,
  `treasury` 國庫, … (key or label).
- A circular the source does not mark as no longer applicable says so in its status, with a note on later changes.

## 2026-12-17 — Clearer limit messages

- When a call is refused because of the plan's call limit or monthly limit, the message states the limit, when the
  next call will be accepted, and that retrying sooner does not help, with a link to the plans page
  (https://regai.tw/pricing). The agency-regulation tools' message on the Free plan names the five databases they
  cover; statutes and court decisions remain available. Refused calls are not counted.
- On the Free plan, a result that leaves 3 or fewer calls available right now ends with a short note saying how many
  are left and when the next one is accepted.

## 2026-12-17 — Fetch an article before citing it

- `get_article_by_number` and the server instructions now say that article text comes from the tools, not from
  memory: an article cited by number whose text has not been returned in the conversation is fetched first (several
  in parallel), and one that cannot be found is not cited as if verified. Descriptions only; no parameter changes.

## 2026-12-10 — Labor regulations (勞動法規), MCP Pro

- New content in `search_domain_corpus` / `get_domain_document`: the Ministry of Labor's (勞動部) administrative rules,
  substantive regulations and every ruling, interpretive order and notice in its laws and regulations database
  (勞動法令查詢系統, laws.mol.gov.tw; about 7,400 rulings back to the Ministry of the Interior era), the Occupational
  Safety and Health Administration's guidelines (指引) and some Workforce Development Agency rules (about 8,500 records).
  Labor statutes appear as 綜合法規 article hits, and law tools note the related 勞動法規 rulings.
- `domain` accepts `labor`, and `topic` also takes a 目 (category): `labor_standards` 勞動條件及就業平等,
  `labor_insurance` 勞動保險, `employment_services` 就業服務, `occupational_safety` 職業安全衛生, … (key or label).
- `get_domain_document` lists a ruling's 目, its related articles (相關法條) and the apex-tier court decisions that cite
  it by 字號, with each `jid`; `get_decision_details` ends with the Ministry of Labor rulings a decision cites.
- Ids look like `molint:20241231:勞職授1130207863` (rulings) and `mol:FL015101` (rules). Same plans as before: results
  on MCP Pro and RegAI Pro, an upgrade message on Free.

## 2026-11-27 — Decision ordering and paging; 專業法規 year filter; MOF regulations in 租稅法規

- **Court decisions are never left out by date.** `search_decisions` ranks by relevance only and gains `order`
  (`relevance` default, `newest` = the same relevant decisions, newest first). `search_decisions_exact` no longer takes
  `year_from` / `year_to`; a phrase too common to count is now listed newest first, batch by batch, with a `cursor` to
  continue (it used to be refused as too broad).
- `search_domain_corpus` gains `year_from` / `year_to` on the issue date (ROC or Gregorian).
- `search_domain_corpus` lists the yearly editions of one rule once, under the newest year or the year the query names,
  with the other years listed by 年度.
- 租稅法規 adds about 1,900 MOF 法規命令, 行政規則 and rulings from 財政部主管法規共用系統 (law-out.mof.gov.tw) that the
  compilations do not hold (ids `lawout:…`), with 法規沿革 and attachments; that system's repeal status (已廢止) now also
  applies to compiled rulings.

## 2026-11-24 — Tax regulations (租稅法規), MCP Pro

- New content in `search_domain_corpus` / `get_domain_document`: the Ministry of Finance's tax rulings
  (財政部各稅法令函釋檢索系統): the rulings in the latest compilation (法令彙編) of 18 taxes, about 7,600,
  and the inland-tax rulings issued since (新頒令釋). Each is filed under the articles it interprets and
  lists its taxes and edition; rulings a newer edition no longer cites are marked 不再援引. Tax statutes
  appear as 綜合法規 article hits, and law tools note the related 租稅法規 rulings.
- `domain` accepts `tax`, and `topic` also takes a tax by its law name (`所得稅法`, `土地稅法`, …).
  Ids look like `tax:G0340105:台財稅32058`; a 字號 works with or without 字. Same plans as before:
  results on MCP Pro and RegAI Pro, an upgrade message on Free.

## 2026-11-23 — Refusals as tool results

- A call refused by a limit (the Free plan's rate limit, a monthly cap) or by plan (an agency-regulation
  tool on the Free plan) now returns a tool result marked `isError: true` with the same message, instead
  of a JSON-RPC error. Your assistant reads the message as before; clients no longer count the refusal
  as a failed request. Limits and messages are unchanged.

## 2026-11-23 — Intellectual property (智慧財產), MCP Pro

- New content in `search_domain_corpus` / `get_domain_document`: the Intellectual Property Office's
  copyright interpretive letters (著作權解釋令函, about 7,000), patent and trademark rulings, and its
  rules on trade secrets, integrated circuit layouts and optical discs. Statutes appear as 綜合法規
  article hits; TIPO rules held in 經濟法規 appear tagged 經濟法規. Every ruling carries a reminder
  to check the current article (TIPO marks no ruling as repealed), and older ones are marked 舊法時期.
- `domain` accepts `ip`, and `search_domain_corpus` gains an optional `topic` parameter (`patent`,
  `trademark`, `copyright`, `trade_secret`, `ic_layout`, `optical_disc`, `other`). Ids now include
  `tipo:cr:…`, `tipo:pt:…` and `tipo:tm:…`. `get_domain_document` lists the court decisions a ruling
  cites, with their `jid`. Same plans as before: results on MCP Pro and RegAI Pro, an upgrade
  message on Free.

## 2026-11-18 — No sessions on the endpoint

- `https://mcp.regai.tw/mcp` no longer keeps sessions, for any protocol version: `initialize`
  returns no `Mcp-Session-Id`, a session id sent by the client is ignored, and each request is
  served on its own. Before, clients on protocol versions older than 2026-07-28 got
  `404 Session not found` on their first call after a server restart and had to reconnect.
- `GET` and `DELETE` on the endpoint now answer `405 Method Not Allowed` (the server sends no
  server-initiated messages, so there is no stream to open or session to end). Tools,
  parameters, sign-in and limits are unchanged.

## 2026-11-16 — Economic regulations (經濟法規), MCP Pro

- New content in `search_domain_corpus` / `get_domain_document`: the Ministry of Economic Affairs'
  regulations (經濟部 and its agencies: 法規命令, 實質法規, 行政規則, 函釋, 公告) and the rulings and
  court rulings (司法判解) that the MOEA's GCIS system files under each article of 公司法,
  商業登記法 and related laws. Laws already in the laws database are not copied: they appear as
  article hits marked 綜合法規. Rulings labelled 判例 carry a note on 法院組織法第57條之1.
- `search_domain_corpus` gains an optional `domain` parameter (`finance`, `economy`; omit for
  both), and `law_class` accepts `judicial`. Ids now include `moea:…`, `gcis:cons:…` and
  `gcis:case:…`.
- Law tools: when a cited record is not a financial regulation, the note at the end reads
  【相關專業法規】 and labels each record with its database. Same plans as before: results on MCP Pro
  and RegAI Pro, an upgrade message on Free.

## 2026-11-06 — Financial regulations (金融法規), MCP Pro

- New content and two new tools: `search_domain_corpus` and `get_domain_document` search and
  read the Financial Supervisory Commission's regulations (法律, 法規命令, 實質法規, 行政規則,
  函釋, 公告), each labelled with its category and its status (no longer in force, partly
  repealed, not yet in force, or a change taking effect later). Results on MCP Pro and RegAI
  Pro; on the Free plan the tools return an upgrade message and the call is not counted.
  Existing tools are unchanged.

## 2026-10-21 (later) — `sources` and `lang` parameters published; tool descriptions mention 憲判字 and 釋字

- New optional parameters (they already worked; now they are in the tool schemas):
  `sources` on `search_decisions` and `search_decisions_exact` (`decisions`, `judgments`,
  `interpretations`, or `constitutional`; omit for everything), and `lang` on
  `get_decision_details` (`en` for the English text of a 釋字 interpretation). Existing
  calls are unchanged. Server instructions and the descriptions of `search_decisions`,
  `search_decisions_exact` and `get_decision_details` now say that Constitutional Court
  judgments (憲判字) and Interpretations (釋字) are covered and can be read by citation.

## 2026-10-21 — Listed in ChatGPT's plugin directory

- RegAI Legal (Taiwan) v1.0.0 was approved by OpenAI and published: in ChatGPT, search
  "RegAI" under Plugins, install, and sign in with your RegAI account (OAuth). Same
  server, tools and limits as before; nothing changed for existing connections.
- The server now reports a name (`regai-legal-mcp`), a title, a website and an icon
  (`https://mcp.regai.tw/icon.png`) in its MCP server info, so clients that show a
  server logo can draw one.

## 2026-10-11 — Constitutional Court judgments (憲判字) in the decision tools

- New content: the Constitutional Court's judgments (憲法法庭判決, 憲判字; from 2022,
  judgments only, not rulings/裁定) are searchable next to the Council of Grand
  Justices Interpretations. They are final, apex-level constitutional review, equal
  in rank to the interpretations. `search_decisions` returns them in ranked results
  for constitutional questions (shown as 憲法法庭111年憲判字第N號判決);
  `search_decisions_exact` lists them with the interpretations in one block, with one
  exact total; `get_decision_details` reads one in full by its jid
  (`JCCC,111,憲判,8,20220527`) or as `111年憲判字第8號` (case summary, holding,
  reasoning, the participating justices, related laws, links to the opinions, the full
  text and the case files — linked, not extracted).
- Case type `C` (憲法) includes them; `V`/`M`/`A`/`P` filters do not.
- No tool, parameter or schema changes.

## 2026-10-11 — Council of Grand Justices Interpretations (釋字) in the decision tools

- New content: all 813 Council of Grand Justices Interpretations (釋字第1–813號,
  from the Constitutional Court) are searchable alongside court decisions.
  `search_decisions` returns them in ranked results for constitutional questions;
  `search_decisions_exact` lists them in its own block with its own exact total;
  `get_decision_details` reads one in full by its jid or as `釋字第812號`
  (holding, reasoning, inline opinions, justices, related laws, links to
  attached files).
- Case type `C` (憲法) includes them; `V`/`M`/`A`/`P` filters do not.
- No tool, parameter or schema changes.

## 2026-10-05 — decision results show the jid; look up by citation

- `search_decisions` and `search_grand_chamber_decisions`: every result row
  now shows the decision date, 案由 and `jid`, so `get_decision_details` can
  be called directly (one case number can hold several documents, told apart
  by date).
- `search_decisions`: a citation such as `最高法院 112年度台上字第1234號`
  works as the query; the description now says so.
- `get_decision_details`: accepts a `jid` from any of the three search tools.

## 2026-10-05 — clearer law-search descriptions

- `search_law`: the description now says when to use it, and when to use
  `get_article_by_number`, `search_law_titles` or `search_decisions` instead,
  and what each result contains.
- `search_law_titles`: the description now says how matches are ordered
  (exact, then starts-with, then contains) and that at most 50 are listed,
  with the total when more match.
- No parameter or behaviour changes.

## 2026-10-04 — clearer tool descriptions

- `search_decisions`: the description now says when to use it and when to use
  `search_decisions_exact`, `search_grand_chamber_decisions` or `search_law`
  instead; the `case_types` hint no longer refers to internal source code.
- `search_law_titles`: the description referred to a non-existent
  `export_law` tool; it now names `get_law_details`.
- No parameter or behaviour changes.

## 2026-10-04 — sign in with OAuth

- Clients can now connect by signing in with a RegAI account (OAuth 2.1 per
  the MCP authorization spec: Protected Resource Metadata, PKCE, Client ID
  Metadata Documents and dynamic client registration). No API key needed.
  Tested with Claude (web, Desktop, Claude Code), ChatGPT and Goose.
- API keys keep working unchanged (`Authorization: Bearer` header or `?key=`).
- `server.json` 1.1.0: the API-key header is now optional.

## 2026-10-03 — documentation repository

- Public documentation, `server.json` and examples published.

## 2026-10-01

- New tool `search_decisions_exact`: list every decision containing literal
  phrase(s), with the exact total; optional court, case-type, decision-year
  and NOT-phrase filters.

## 2026-09-29

- All tools annotated read-only (`readOnlyHint: true`,
  `destructiveHint: false`) with human-readable titles.

## 2026-09-11

- New tool `search_grand_chamber_decisions` (大法庭 rulings).
