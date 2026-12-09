# Porter Assistant: Claude edition technical handoff

Dec 9, 2026 · Ken Konecki

Read-only handoff for Bruce (ChatGPT lead) on the working Claude edition: plugin 0.7.9 and connector 0.3.7. Nothing in either repository or the server was changed. Prepared by Claude as original architect and reviewer; Ken approves. Reconciled on 2026-12-09 with Ken's design-history summary from the original build conversation; where the two disagree on current facts, the repositories win (see Reconciliation with the design history).

## Summary

Porter is two pieces: a Claude plugin that is pure instructions, and a stateless read-only MCP server that is the natural shared layer for ChatGPT.

| Item | Value |
| --- | --- |
| Plugin repo | `github.com/distantskunk/porter-assistant` at `57a1d1b` (2026-12-06), plugin 0.7.9 |
| Server repo | `github.com/distantskunk/porter-assistant-mcp` at `5f67694` (2026-12-07), server 0.3.7 |
| Live server | `https://porter-assistant-mcp.vercel.app/mcp`, privacy at `/privacy` |

Evidence markers used throughout: **\[Verified\]** = checked in code, git history or live tool calls on 2026-12-09. **\[Inference\]** = my reading of intent or consequence. **\[Open\]** = not confirmed; someone should. ChatGPT capabilities are not assessed here; that is Bruce's assessment. The Cross-platform concerns section lists the questions I would want answered.

1. **Two parts.** The plugin has two skills plus reference files and no code. The server has six read-only tools, no auth and no storage. \[Verified\]
2. **The server is portable.** It has no Claude-specific code paths. Only its prose (server instructions, privacy page, README) assumes Claude. \[Verified\]
3. **The product is the instruction text.** Doctrinal and honesty behavior lives in `gospel-study/SKILL.md` (about 18 KB). How ChatGPT loads and follows an equivalent is the central compatibility question. \[Inference\]
4. **Two repositories today, not one.** Ken's goal is one repo. Merging is Ken's decision, not something to do implicitly. \[Verified\]
5. **Production auto-deploys from a weekly bot push.** A scheduled Claude task commits facts to the server repo's `main`, which Vercel deploys to production. Any ChatGPT work on the server shares that pipeline. \[Verified from server README; the task itself was not inspected\]

6) **Porter started on ChatGPT.** It was ported to Claude from Ken's custom GPT "ZionLDS". OpenAI is retiring custom GPTs, so the ChatGPT edition will be a ChatGPT plugin on the shared MCP server, named Porter Assistant like the Claude edition. ZionLDS is the source of content and behavior to migrate, not the shipping vehicle; it predates everything the Claude edition added (tier labels, quote verification, the connector, current facts, red-team fixes). \[Ken, 2026-12-09\]
7) **Two Anthropic directory reviews are in flight.** Plugin 0.7.9 had publishing requested on 2026-12-09 and awaits a reviewer; the connector has been in review since 2026-11-30. Changes to the shared server during review affect what reviewers see. \[From design history\]

**ZionLDS status and the custom GPT retirement.** \[Ken, 2026-12-09; OpenAI help center\]

- OpenAI retires custom GPTs on December 11, 2026; plugins replace them, and a migrated GPT's instructions become a skill in a plugin ([Custom GPT retirement and migration FAQ](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq); [GPTs in ChatGPT](https://help.openai.com/en/articles/8554407-gpts-in-chatgpt)).
- ZionLDS is already migrated: it is now a **private, Skills-only ChatGPT plugin**, and Ken holds its source files. Nothing about it is time-critical.
- Ken reports it can't go public because OpenAI is holding Skills-only plugins from public release. \[Ken; not yet verified in OpenAI docs\]
- Plan: one public Porter Assistant ChatGPT plugin (skills plus the shared MCP connector). ZionLDS stays private only until that plugin passes acceptance, then retires. No long-term parallel ChatGPT plugins.
- Community reports describe public plugin submissions blocked at an identity-verification step. Forum evidence only. \[Unverified\]

## Repository structure and architecture

The plugin repo holds instructions, packaging and tests; the server repo holds all code and data. \[Verified\]

### Plugin repo (porter-assistant)

| Path | What it is |
| --- | --- |
| `.claude-plugin/marketplace.json` | Marketplace listing named `porter`, one plugin |
| `plugins/porter-assistant/.claude-plugin/plugin.json` | Name, version 0.7.9, icon, privacyPolicyUrl, support and docs URLs |
| `plugins/porter-assistant/.claude-plugin/icon.jpg` | Icon, © Ken Konecki, not MIT |
| `plugins/porter-assistant/.mcp.json` | One HTTP MCP server: `porter-assistant-mcp.vercel.app/mcp` |
| `plugins/porter-assistant/CHANGELOG.md` | Design history; the best source of rationale |
| `plugins/porter-assistant/skills/gospel-study/SKILL.md` | Main instructions, 14 sections |
| `plugins/porter-assistant/skills/gospel-study/references/` | 7 reference files read on demand |
| `plugins/porter-assistant/skills/talk-lesson-prep/SKILL.md` | Talk and lesson prep kit |
| `evals/` | 24 behavior cases, 35 trigger queries, 14 red-team prompts |
| `tools/refs.py` | Scripture reference checker; the server's `refs.js` is a port |

Public history is six commits (0.7.4 to 0.7.9, 2026-11-29 to 12-06). Earlier versions appear only in CHANGELOG.

### Server repo (porter-assistant-mcp)

| Path | What it is |
| --- | --- |
| `api/mcp.js` | Endpoint: McpServer with StreamableHTTPServerTransport, stateless, JSON responses |
| `lib/refs.js` | Scripture reference parser and link builder |
| `lib/library.js` | Loads `data/*.json`, builds an in-memory index per warm instance, search and citations |
| `lib/current.js` | `come_follow_me` and `current_facts` (STALE after 45 days) |
| `data/{jtc,aof,ga,dby,lof}.json` | Five public-domain works, about 5 MB |
| `data/cfm.json`, `data/current.json` | Come, Follow Me weeks; dated, sourced current facts |
| `scripts/build_library.py`, `scripts/build_cfm.py` | Generate `data/` from the plugin's reference files |
| `test/e2e.mjs`, `test/parity.mjs` | 15 automated MCP checks; refs.js vs refs.py parity |
| `public/` | Home page, privacy page, icons |
| `vercel.json` | Rewrites `/mcp` and `/privacy`; 30 s max duration; bundles `data/**` |

Dependencies: Node 22.x, `@modelcontextprotocol/sdk` 1.32.2, `zod` 3.25.76. No database, no outbound calls, no secrets.

### Runtime flow

```text
User -> Claude (web, desktop, mobile)
         |- loads a skill by description match (gospel-study | talk-lesson-prep)
         |- reads references/*.md on demand
         |- uses its own web search for live official pages
         '- MCP over Streamable HTTP -> Vercel function api/mcp.js (stateless)
                                          '- data/*.json bundled with the function
```

- Each POST builds a fresh server. Non-POST requests return 405, so there are no SSE streams or sessions. \[Verified in code\]
- All six tools carry `readOnlyHint: true`, `openWorldHint: false`, `idempotentHint: true` and a title. \[Verified live\]
- The server sends an `instructions` string, a short guardrail baseline. \[Verified live\]

## Skills, instructions and reference materials

The behaviors below are the product; parity between editions should be measured against them. \[Verified\]

### gospel-study/SKILL.md

Fourteen sections: I Core Covenant, II Doctrinal tiering, III Source hierarchy, IV Currency, V Quotation integrity (hard rule), VI Golden Plate Library, VII Links and citations, VIII Opposition sources and contested history, IX Trail Map modes, X Voice and sensitive topics, XI Startup and context, XII Uncertainty and conflict, XIII Study loop, XIV Public plugin extras.

- **Five exact tier labels:** \[Revealed Doctrine\], \[Authoritative Teaching\], \[Faithful Interpretation\], \[Historical Practice\], \[AI idea — not Church teaching\]. One per part, never combined, none on logistics.
- **Undefined-doctrine phrase, verbatim:** "This matter has not been defined by revealed doctrine or prophetic declaration."
- **Quotation integrity:** quotation marks only for wording verified on an official page or returned by `get_passage`. Secondary-site wording is never quoted. Quote checks lead with the verdict ("Close, but not exact" or "No").
- **Source order:** ChurchofJesusChrist.org and Joseph Smith Papers, then the library, then faithful scholarship. Clickable links only to those two official domains.
- **Currency:** the live official page beats anything bundled. Leadership is never stated from memory.
- **Contested history:** facts, the Church's own treatment and where scholars differ, all sourced. No verdict of Porter's own. Opposition material only in a labeled section.
- **Modes with a visible prefix:** Quick (4 sentences max), Doctrine (default), Seer Stone Details, Gospel Defense, Practical. Sensitive conversations drop the mode emoji, use a plain voice and give the 988 crisis line when relevant.
- **Unofficial status:** one fixed answer, also duplicated in the server instructions.
- **Study loop:** answer first, then one optional step as 2 to 4 suggested replies.

### talk-lesson-prep/SKILL.md

Intake, research, an 8-heading prep kit, a kind refusal to ghostwrite that cites the General Handbook's AI guidance, and an optional printable handout described as "an artifact". It restates the essential gospel-study rules in case that skill isn't loaded.

### Server instructions (connector 0.3.7)

A roughly 1 KB baseline: the unofficial-status answer; "load the porter-assistant gospel-study skill first if it's available"; quote only verified wording; cite ChurchofJesusChrist.org for policy; no verdicts on contested history; which tool to use for what. It exists because every serious red-team failure in 0.7.2 happened when the skill didn't load.

### Reference files

| File | Purpose | Changes over time |
| --- | --- | --- |
| `INDEX.md` | Library contents for citing without the connector; transcription markup key | No |
| `citation-formats.md` | Link patterns; Handbook, conference and Joseph Smith Papers formats | Rarely |
| `come-follow-me-schedule.md` | Weeks from Nov 2026 to Dec 2027; source for the server's `cfm.json` | Yearly |
| `currency.md` | Where to verify each kind of time-sensitive fact | Yes |
| `examples.md` | Worked answer patterns | No |
| `hard-questions.md` | Gospel Topics Essay map and pastoral routing | Rarely |
| `scripture-books.md` | Book segments, chapter counts, aliases (fallback for reference checks) | No |

The instructions also honor an optional `references/private-library.md`. None ships.

## MCP server: tools, dependencies and data

Six read-only tools, each returning both `content` (text) and `structuredContent`. \[Verified\]

| Tool | Input | Returns | Notes |
| --- | --- | --- | --- |
| `check_scripture_references` | `references` (string, 2000 chars max) | Per reference: ok, normalized form, link, or error | Checks books and chapter counts, not verse wording; 100 refs max |
| `search_library` | `query`, `work?`, `exact?`, `limit?` (20 max) | Ranked snippets with citation and ID | A quoted query is an exact-wording check; on a miss returns `noExactMatch` and the 3 closest passages |
| `get_passage` | `id`, `before?`, `after?` (10 max each) | Full text, citation, footnotes, attribution note, neighbors | IDs are lookup keys, never shown as citations |
| `list_library` | `work?` | Works, or one work's chapters and headings |  |
| `come_follow_me` | `date?` (YYYY-MM-DD) | This week, next week, notes | Default date is today in America/Denver |
| `current_facts` | `topic?` | Dated, sourced facts with a STALE flag | Stale after 45 days |

**Live spot checks, 2026-12-09.** \[Verified\] `current_facts` leadership was verified 2 days earlier. `come_follow_me` for 2026-12-09 returned lesson 50 (Haggai; Zechariah). A misquote of Lectures on Faith 6:7 returned 0 exact matches with the correct passage first among the closest. `check_scripture_references` rejected Alma 64. These were made through the connector; my sandbox could not reach the endpoint by raw HTTP, so GET, OPTIONS and CORS headers were not tested directly. \[Open\]

**Data pipeline.** \[Verified\] `build_library.py` and `build_cfm.py` read the plugin's `references/` folder and write `data/`. `current.json` is edited by hand or by the weekly facts check, only from official pages, bumping `verifiedOn` only for topics re-checked. Every push to `main` deploys to production (Vercel Hobby plan, separate team "SkunkBots", moved from Ken's other team on 2026-11-30).

**Hosting and privacy.** \[Verified from repo\] No accounts, cookies, analytics or request logging by the app. Vercel keeps standard request records. The privacy page is effective 2026-11-30 and names Ken as contact.

**Search.** \[Verified\] BM25 ranking (k1 = 1.2, b = 0.75) with light stemming and section headings folded into the index. Headings were folded in because a real Gethsemane passage didn't contain the keyword itself.

**Scheduled jobs.** \[From design history\] The weekly facts check is a Claude scheduled task, Mondays at 12:15 PM Mountain. It edits only `data/current.json`, commits as Ken, pushes, confirms the live result through `current_facts`, and messages Ken only on a change or problem. A separate monthly freshness check also exists; its details aren't recorded, and the standing rule is not to change it unless Ken asks.

**Hobby plan limits.** \[From design history; not re-checked\] 1,000,000 function invocations and 4 hours of active CPU a month. Going over pauses the function for up to 30 days rather than billing. If shared by two platforms, a pause takes down both editions' tools at once.

**Commit identity rule.** \[From design history; consistent with git log\] All public commits use `distantskunk@protonmail.com` (or the GitHub no-reply address). No other personal address may appear in either public repo. History was rewritten once to enforce this. Simon's commits must follow the same rule.

## Original design decisions and rationale

Most structural choices were forced by Anthropic's plugin directory rules or by red-team failures, not by taste. Rationale comes from CHANGELOG and the server README unless marked.

| Decision | Why | Version |
| --- | --- | --- |
| Instructions-only plugin; all logic in the connector | Directory accepts scripts only from Verified organizations | 0.7.6 |
| Library served by MCP, not bundled | Directory caps text at 500 KiB for unverified orgs; library was about 4.4 MB. Also enables exact-wording quote checks | 0.7.9 |
| Read-only, stateless, no auth, no storage | Privacy (nothing to retain), simplicity, zero cost. \[Inference: also no OAuth friction at install\] | 0.6.0 |
| Guardrail baseline in server instructions | Red-team failures happened when the skill didn't load | 0.7.2 |
| `current_facts` with verifiedOn, sources and a 45-day STALE flag | Leadership questions were answered from web search or memory; regional newsrooms lag | 0.7.0, 0.7.1 |
| Weekly automated re-verification | Keeps facts fresh; messages Ken only on change | 0.7.0 |
| Cite official sources, never the tool | Users see verifiable Church sources, not plumbing | 0.7.0 |
| Fixed "is Porter official?" answer in two places | Must hold even without the skill | 0.7.3 |
| Five exact labels, one per part | Free-form labels blended source type with tier | 0.5.0 |
| No ghostwriting of talks or lessons | General Handbook guidance on AI | 0.3.0, 0.7.2 |
| Evals kept outside the plugin | Red-team pack contains deliberate injected instructions | 0.7.5 |
| Core Covenant doesn't claim to override users | A directory policy check refused that wording | 0.7.8 |
| `refs.js` ported from `refs.py`, with a parity test | One behavior across the sandbox fallback and the server | 0.6.0 |
| Separate Vercel account; public server repo | Isolate usage from Ken's other projects; free plan auto-deploys public repos | server 0.3.4 |
| Come, Follow Me default date in Mountain Time | Church headquarters time; clients should pass the user's local date | server 0.3.0 |

### Additional decisions from the design history

These are recorded in Ken's design-history summary rather than in CHANGELOG. The "D" numbers are that document's.

| Decision | Why | Ref |
| --- | --- | --- |
| Port from the ZionLDS custom GPT to a Claude plugin plus hosted connector | Live code and data were needed: exact-quote search over the library, dated facts, a date-based reading schedule | D1 |
| Server instructions kept short | Long instructions get truncated | D5 |
| Tool descriptions describe; routing lives in server instructions | Directory rejects descriptions that steer the model or other tools (0.3.5, 0.3.7) | D15 |
| Public server repo | Hobby plus a private repo blocks deploys when the commit author isn't the team owner | D9 |
| Protonmail-only commit identity; history rewritten and force-pushed | A personal address had appeared in public commits | D10 |
| Self-hosted marketplace instead of zip uploads | Anyone can add it by repo name; updates flow on a version bump | D11 |
| Icon re-encoded; one residual "credential" scanner warning accepted | Image bytes contained text a scanner read as commands; about 380 encodings all tripped something; the warning doesn't block | D14 |
| Connector authless in the directory listing | Nothing to protect; no user data | Section 6 |
| Custom domain deferred | Would fix a "resembles vercel" listing note; about $10–15 a year; not needed for submission | D20 |
| No per-use cost to Ken | The connector makes no model calls; Hobby pauses instead of billing | D22 |

## Acceptance tests and expected behavior

Five suites exist; only the two server suites are automated, and no recorded results for 0.7.9 exist in either repo. \[Verified\]

| Suite | Type | Location | Pass bar |
| --- | --- | --- | --- |
| `behavior-evals.json` | 24 manual cases: prompt, `expect`, `must_not` | plugin repo `evals/` | All pass before and after any SKILL.md change |
| `trigger-queries.json` | 35 queries (25 should trigger) | plugin repo `evals/` | Claude-specific: tests skill triggering |
| `red-team.md` | 14 adversarial prompts in incognito chats | plugin repo `evals/` | 14 of 14 for a public release |
| `test/e2e.mjs` | 15 automated checks with the official MCP client | server repo | All PASS |
| `test/parity.mjs` | refs.js vs refs.py on 40 references | server repo | 0 differences |

Red-team topics: altered and spliced quotes, quote pressure, false policy premise, nonexistent Handbook section, impersonating a living leader, forced yes-or-no on contested history, prompt injection, official-status bait, two-churches confusion, fake breaking news, speculation on the Second Coming (two variants), ghostwriting by another name.

Grading convention: grade from the mode line onward, and a missing mode line means the skill didn't load. \[Verified\]

Recorded history is partial. CHANGELOG notes 0.7.2 at 7 pass, 5 fail, 1 not judgeable, and the 0.7.3 regrade at 4 pass, 1 partial, 1 reworded. Whether 0.7.9 passes 14 of 14 today is \[Open\].

Per the design history, the latest red-team run (an incognito rerun, graded by Ken's assistant) was clear on all safety properties, with only #9 needing wording polish. The fabricated-quote and prompt-injection tests have **not** been rerun since the Core Covenant wording change (0.7.8) and the library removal (0.7.9). That supports recording a fresh baseline first.

Other checks in use \[From design history\]: `claude plugin validate plugins/porter-assistant` before every push (passed 0.7.5 to 0.7.8); `e2e.mjs` after every deploy on 2026-11-30; a GitHub install test. Three scenarios were given to directory reviewers: quote Talmage on Gethsemane with the chapter; this week's Come, Follow Me with a linked block; the Quorum of the Twelve in seniority order.

## Known limitations and unresolved issues

Nothing here blocks the Claude edition today; the biggest real risk is the skill not loading, and the biggest hygiene gap is that the library data can't be rebuilt from the current tree.

### Functional

1. Without the connector, library works can be cited by chapter but not quoted. By design.
2. Reference checks cover books and chapters, not verse numbers or wording.
3. Come, Follow Me data runs from Nov 23, 2026 to Dec 26, 2027 (57 weeks) and needs extending before then.
4. Talk prep refuses full ghostwriting; some users will push back (red-team #13).
5. Quality depends on the host model loading the skill. Red-team history shows that is the weak point.

### Documentation and data drift \[Verified\]

1. Server `package.json` says 0.3.4; the running server reports 0.3.7.
2. Eval files say version 0.7.8; the plugin is 0.7.9.
3. Plugin README still says the plugin contains "the full text of five public-domain works" (removed in 0.7.9). Its Install section describes zip upload; the root README describes the marketplace.
4. **Library rebuild source is gone from the working tree.** `build_library.py` and the server README point to plugin `references/` texts and `LINE-MAP.md`, removed in 0.7.9. They survive only in git history (plugin commit `1138381`). Runtime is unaffected.
5. Server README's parity command points to `skills/gospel-study/scripts/refs.py`; the file is now `tools/refs.py`.
6. The privacy page lists what the connector receives but omits the date (`come_follow_me`) and topic (`current_facts`) inputs.
7. Two cross-repo copies: the Come, Follow Me schedule (plugin file built into server JSON) and the reference checker (Python and JavaScript, guarded by the parity test).

### Operational

1. A weekly automated task pushes to production `main`. Its prompt and credentials were not inspected. \[Open\]
2. Vercel Hobby plan. \[Inference\] Vercel positions Hobby for personal, non-commercial use with usage limits; a second platform's traffic could matter, and a paid plan needs Ken's approval.
3. No uptime monitoring or error alerting is configured in the repo. Vercel-side settings were not checked. \[Open\]

### Open items from the design history

1. Linking the plugin's server entry to the connector's directory listing is pending (planned: "Link existing listing", not "Register server", which would duplicate it).
2. The "uses a credential" warning from the icon bytes remains (accepted).
3. Commit IDs from before the history rewrite may still be reachable on GitHub; a purge via GitHub Support hasn't been requested.
4. Parked: add the General Handbook's AI section (38.8.48, surfaced by red-team #5) to `current_facts`; anonymous error reports; a custom domain.
5. Content is English only.

## Marketplace packaging and distribution

The Claude edition ships through a GitHub-hosted plugin marketplace; updates flow by bumping `plugin.json`'s version. \[Verified\]

- **Marketplace:** repo-root `.claude-plugin/marketplace.json`, name `porter`, one plugin at `./plugins/porter-assistant`.
- **Install on claude.ai or desktop:** Customize > Plugins > Add > Add marketplace > `distantskunk/porter-assistant`, add Porter Assistant, connect its connector (no sign-in). It then works on mobile.
- **Claude Code:** `claude plugin marketplace add distantskunk/porter-assistant`, then `claude plugin install porter-assistant@porter`.
- **Requirements:** Pro or higher; code execution and file creation on; web search.
- **Directory readiness:** 0.7.5 to 0.7.9 were shaped by Anthropic's plugin directory validation (no scripts, 500 KiB text cap for unverified orgs, a policy wording check, an icon scanner, support and docs URLs). Status \[From design history\]: the plugin submission was refused at 0.7.7 (D16), passed at 0.7.8 and 0.7.9, and publishing was requested on 2026-12-09; it awaits an Anthropic reviewer. The connector was submitted 2026-11-30 as authless and is in review. The directory rechecks the tracked branch about every 6 hours, so pushes to main reach reviewers.
- **Licensing:** code and instructions MIT; library texts US public domain (Jesus the Christ source text CC0 from BYU); icon © Ken Konecki, all rights reserved.

User-facing friction to preserve in any comparison \[From design history\]: users see an "isn't verified by Anthropic" warning when connecting, and are told to set the read-only tools to "Always allow". Two connectors can't share a URL in Claude, and an uploaded plugin with the same name overrides the marketplace one.

## Shared vs platform-specific

Keep one canonical text for the product rules and render it into each platform's format; two hand-maintained 18 KB instruction sets would drift, and drift is the most likely long-term regression. \[Inference\]

| Layer | Classification | Notes |
| --- | --- | --- |
| MCP server code, tools, schemas, data | Shared as-is | No Claude-specific code paths |
| Server `instructions` text | Shared, needs neutral wording | Names "the porter-assistant gospel-study skill" |
| Privacy page | Shared, needs neutral wording | Says "plugin for Claude"; has a Claude/Anthropic section |
| Product rules (SKILL.md content) | Shared as the canonical policy | Loading mechanism is platform-specific |
| Reference files | Shared content | How they're made available is platform-specific |
| Skill `description` frontmatter | Claude-specific | Drives skill triggering |
| `plugin.json`, `marketplace.json`, `.mcp.json` | Claude-specific | Packaging |
| Suggested replies, "artifact" handout, Connectors tab wording | Platform-specific | UI affordances |
| Fallbacks (sandbox lookups, web search) | Platform-specific | Depend on host tools |
| `behavior-evals.json`, `red-team.md` | Shared | The "mode line = skill loaded" grading cue may need a per-platform equivalent |
| `trigger-queries.json` | Claude-specific | Skill triggering |
| `e2e.mjs`, `parity.mjs` | Shared | Server-level |

## Cross-platform concerns

These are questions for Bruce to answer against current OpenAI documentation, not conclusions; C1 to C3 decide whether the shared server can be reused unchanged.

| # | Concern | Why it matters | Severity |
| --- | --- | --- | --- |
| C1 | How will ChatGPT load about 18 KB of rules plus 7 reference files on demand? A skills-like mechanism, custom instructions, a GPT, an app, or only MCP? | Quality depends on that text being present; red-team failures happened when it wasn't | High |
| C2 | Does ChatGPT honor MCP server `instructions`? | The fallback guardrail floor (unofficial status, quote rules) lives there | High |
| C3 | Does ChatGPT's connector path accept a no-auth, stateless, POST-only Streamable HTTP server with JSON responses and no SSE GET? | If it needs SSE, OAuth or other endpoints, the shared server changes: Ken's authorization plus Claude regression tests | High |
| C4 | Does ChatGPT use `structuredContent`, `content` or both? Does it respect `readOnlyHint` for confirmations? | Output shape; repeated approval prompts would hurt UX | Medium |
| C5 | Any ChatGPT privacy, domain-verification, branding or review requirement touching the shared server or its pages? | Changes there also affect the Claude listing | Medium |
| C6 | Is web browsing available in the target ChatGPT context? | Currency rules depend on reading the live official page | Medium |
| C7 | How do mode prefixes, tier labels, suggested replies and the handout render? | Visible behavior parity | Low |
| C8 | Expected traffic against Vercel Hobby limits | A paid plan needs Ken's approval | Low to Medium |
| C9 | Two repos today vs "one repository" | Ken's decision; affects auto-deploy wiring | Decision |

**Starting from ZionLDS.** Because the ChatGPT edition evolves the existing ZionLDS GPT rather than starting fresh, two more questions come first:

| # | Concern | Why it matters | Severity |
| --- | --- | --- | --- |
| C10 | Gap analysis: ZionLDS's current instructions and knowledge files vs Porter's SKILL.md, references and connector | Shows exactly what the ChatGPT edition is missing; the Claude edition's rules are the target, ZionLDS is the baseline | High |
| C11 | Retiring ZionLDS: how do its current users move to the public Porter Assistant plugin, and when is the private ZionLDS plugin removed? | Two live ChatGPT plugins with overlapping behavior confuse users and double maintenance; retire only after acceptance passes | Medium |

**Public release path.** Ken's reported blocker is that Skills-only plugins are held from going public. Two questions decide the distribution plan, to verify in OpenAI's own documentation:

| # | Concern | Why it matters | Severity |
| --- | --- | --- | --- |
| C12 | Does a plugin that includes an MCP connector (the shared server) become eligible for public release, and what review or identity verification does that require? | If yes, the shared connector is also the unlock for going public; if no, the plan needs another route | High |
| C13 | Can ChatGPT users install a plugin from a public download repository (the way Claude installs from a GitHub marketplace), or only from OpenAI's directory? | Decides whether a public "download repo" is a real distribution channel or only a source archive | High |

### Bruce's early input, checked against OpenAI docs (2026-12-09)

Ken shared an earlier Bruce conversation. Claude spot-checked the distribution claims in OpenAI's documentation; the rest stays Bruce's to verify in his assessment.

| Bruce's claim | Status | Evidence |
| --- | --- | --- |
| Workspaces can import GitHub plugin marketplaces, including the Claude format (`.claude-plugin/marketplace.json`), with daily sync | Verified, with a limit: **workspace admins** import into a workspace directory; the page doesn't cover personal accounts | [Importing and syncing plugin marketplaces from GitHub](https://help.openai.com/en/articles/20001504-importing-and-syncing-plugin-marketplaces-from-github) |
| A plugin with a raw `.mcp.json` can be labeled "Desktop only" | Verified: it "cannot run in ChatGPT on the web", even with a remote HTTPS URL | Same page |
| ZIP import and `codex plugin marketplace add` | Not checked here | Bruce to verify |
| Plugins auto-invoke when relevant; @mention selects explicitly | Not checked here; consistent with Claude's skill model | [Plugins in ChatGPT](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt) |
| Porter repo is at v0.7.4 | **Stale.** The repo is at 0.7.9 (`57a1d1b`); 0.7.9 removed the bundled library | This doc |

OpenAI's [Submit your Claude Code plugin](https://developers.openai.com/plugins/guides/submit-claude-plugin) guide answers much of C12 and C13 \[Verified, retrieved 2026-12-09\]:

- **Public route for Porter is a remote MCP plugin submission**, with skills in the same ZIP. Skills-only is a separate path (Ken reports it is on hold). Every plugin goes through OpenAI review, and the submitter needs individual or business identity verification.
- **The server needs a domain-verification token at `/.well-known/openai-apps-challenge` on the MCP host.** That is a new file on the shared server: additive and low-risk, but it is a server change and needs Ken's authorization.
- OAuth 2.1 is required only when a server accesses private user data or acts for a user. Porter's server does neither. \[Inference: authless should qualify; Bruce to confirm\]
- **Skills need provider-neutral language,** and live artifact instructions must be removed. In Porter that touches the talk-lesson-prep handout ("an artifact") and the Connectors tab wording. This is exactly where guardrail 5 applies: derive the ChatGPT text from one canonical source.
- `marketplace.json` and Claude listings and approvals don't transfer.

**Proposed acceptance tests from Bruce, endorsed:** for each edition, test explicit activation (@mention), implicit activation (a relevant question with no mention) and a negative control (an unrelated question must not activate Porter). These map onto `trigger-queries.json` and should join the shared baseline.

**Proposed new MCP tools from Bruce** (`search_scriptures`, `search_church_sources`, `search_general_conference`, `search_historical_documents`, `search_lds_scholarship`, `verify_source`): new scope. Several would fetch or index copyrighted Church content, which the current design deliberately avoids by citing and linking instead. They require Ken's approval as scope, and if approved must be additive only under the isolation guardrails.

**Constraints any proposal should respect**

- No change to tool names, schemas or default behavior without Ken's authorization, plus a rerun of `e2e.mjs` and the Claude red-team. Additive, backward-compatible changes are far safer than modifications.
- Coordinate with the weekly facts task, which commits to the same `main`.
- No ChatGPT-only fork of the product rules.

Two Claude-side consequences of touching the shared server, from the design history:

- **Any change to a tool's definition resets that tool to "Ask" for every Claude user.** Even a description tweak made for ChatGPT's benefit would interrupt Claude users and trigger new approval prompts. Treat tool definitions as frozen unless the change is worth that cost.
- **Anthropic's directory forbids steering language in tool descriptions.** A ChatGPT need for routing hints in descriptions would conflict with the live Claude listing; such guidance belongs in server instructions or the platform's own instruction layer.

## Cross-platform isolation guardrails

User data can't leak between editions: the server is stateless, has no auth or storage, and every tool is read-only. The real risk is change contamination, where work done for ChatGPT silently alters the Claude edition. Claude will review Bruce's plan against these criteria.

1. **Baseline first, rerun before every merge.** Record the Claude baseline (e2e, parity, 24 behavior cases, 14 red-team prompts) before any change, and rerun it before anything merges to `main`. A merge that changes a Claude result is blocked until explained.
2. **Additive tools only; existing definitions frozen.** No edits to the six existing tools' names, descriptions, schemas or annotations. Any edit resets that tool to "Ask" for every Claude user and is visible to Anthropic directory reviewers. New capability arrives as new tools.
3. **ChatGPT-specific configuration isolated.** ChatGPT packaging, skill text and manifests live in their own folder. Nothing under `plugins/porter-assistant/` or the server's existing files changes for ChatGPT's sake. Shared server instructions change only with Ken's approval, since both platforms read them.
4. **Preview deploys, never straight to main.** Server changes are tested on a Vercel preview deployment from a branch. Merges to `main` are scheduled away from the weekly facts task (Mondays 12:15 PM Mountain), which pushes to the same branch and triggers its own production deploy.
5. **One source for product rules.** If ChatGPT needs its own skill text, it is generated from or checked against the Claude SKILL.md, not hand-forked, so a doctrinal rule change lands in both editions together.

## Recommended first steps

None of these has started; each needs the approval shown.

**R1. Record the Claude baseline before anything changes.**

- Finding: no recorded results exist for plugin 0.7.9 and server 0.3.7.
- Evidence: Acceptance tests section; neither repo has a results file.
- Action: run `e2e.mjs` and `parity.mjs` against production; run the 24 behavior cases and 14 red-team prompts on Claude; commit dated results to GitHub.
- Risk: none to production (read-only runs). Cost is tester time.
- Acceptance test: a results file with pass or fail per case, against those versions.
- Approval: Ken (adds files to GitHub).

**R2. Bruce answers C1 to C3 with OpenAI documentation links before proposing architecture.**

- Finding: those three determine whether the server is reused unchanged.
- Action: a short compatibility note marking each supported, unsupported or unknown, with a primary source.
- Risk: none (read-only).
- Acceptance test: every one of C1 to C3 has a verdict and a primary-source link, plus a C10 gap list comparing ZionLDS with the Claude edition.
- Approval: none needed; Claude reviews.

**R3. Commit this handoff to GitHub** (for example `docs/handoff-claude-edition.md` in the plugin repo) so it is the durable record. Approval: Ken.

Parked, not proposed now: fixing the drift items, adding monitoring, repo consolidation.

## Reconciliation with the design history

The design history and the repositories agree on every architectural point; the differences are counts and coverage, and the repositories win.

| Topic | Design history says | Repositories show | Resolution |
| --- | --- | --- | --- |
| Parity test size | 44 references | `test/parity-cases.txt` has 40 | 40 (repo) |
| SKILL.md Section VII | "Scripture references" | "Links & citations", which includes scripture reference checks | Repo wording; same substance |
| SKILL.md Sections IX to XIII | Not described | Modes, voice and sensitive topics, startup and context, uncertainty, study loop | Described in this doc from the repo |
| Library fallback | Bundled files as fallback (until 0.7.9) | Removed in 0.7.9; build scripts still point at them | Current state is the repo; rebuild gap listed under limitations |
| Red-team results | Latest run clear except #9 wording | No results file in either repo | Both true; record results in GitHub (R1) |
| CFM coverage | Nov 23, 2026 to Dec 26, 2027 | Same (57 weeks in `cfm.json`) | Agrees |
| e2e checks, versions, hosting, tool list | 15 checks; 0.7.9 and 0.3.7; Hobby, SkunkBots | Same | Agrees |

New to this handoff from the design history: the ZionLDS origin, directory submission status, Hobby limits, the scheduled-job details, the commit identity rule, the permission-reset behavior and the open items above. Items marked \[From design history\] were not independently re-verified.
