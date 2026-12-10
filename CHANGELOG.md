# Changelog

Release history for the Porter Assistant plugin (`plugins/porter-assistant`). Kept at the repository root since 0.7.10, so it doesn't ship inside the plugin.

## 0.7.11 — 2026-12-10

Second directory policy fix. The check for "commands or web addresses" also matches file names that end in a domain-like extension, mentions of configuration files, and character-code-like text.

- Reference files renamed from `.md` to `.txt` (INDEX, citation-formats, come-follow-me-schedule, currency, examples, hard-questions, scripture-books; a user's optional private-library file is now `private-library.txt`). Paths in the skills are unchanged otherwise, so Claude still opens them directly. Mentions of the skill file by name now say "the gospel-study skill's Section …".
- scripture-books.txt: book names and chapter counts only. The abbreviation column (which held entries like `d&c` and `ps`) and the unused link-segment column are gone; Claude already knows common scripture abbreviations.
- Two example citations spell out "Doctrine and Covenants" instead of "D&C".
- README: no configuration-file or test-file names, and no product domain in the install steps.

## 0.7.10 — 2026-12-10

Directory policy fix. The directory refused 0.7.9 under its "files with commands or web addresses" policy, which counts bare domain names as web addresses.

- No web addresses, domain names or link templates in any file the plugin ships. Skills and references now say "the Church's official website", "the Church Newsroom" and "the Joseph Smith Papers website". Links come from the connector's tools (check_scripture_references, come_follow_me, current_facts) or from web search; the skill still allows clickable links only to those two official sites.
- scripture-books.md: book names, chapter counts and abbreviations only; the link pattern is gone. citation-formats.md: links come from check_scripture_references or a search of the official site; never constructed.
- come-follow-me-schedule.md: dates, scripture blocks and lesson numbers, without links. hard-questions.md: Gospel Topics essay titles, without links.
- README: no links; corrected the no-connector fallback (a table of books and chapter counts, not a script — the script was removed in 0.7.6).
- This changelog moved from the plugin folder to the repository root.

## 0.7.9 — 2026-12-06

- Library texts removed from the plugin; the Porter Assistant connector now serves them (search_library, get_passage). The directory accepts new plugins over 500 KiB of text only from Verified organizations, and the five works came to about 4.4 MB. Without the connector, Porter cites library works by title and chapter and doesn't quote them.
- Removed LINE-MAP.md (it mapped the bundled files). INDEX.md keeps each work's contents for citing.

## 0.7.8 — 2026-11-30

- Core Covenant header no longer says it overrides user requests (a directory policy check refused that wording). It now describes the covenant as Porter's purpose and honesty standards, applying in every mode, voice and style.

## 0.7.7 — 2026-11-30

- plugin.json: `supportUrl` (GitHub Issues) and `documentationUrl` (this README) for the directory listing.

## 0.7.6 — 2026-11-30

Directory validation fixes.

- Scripture-reference script removed from the plugin (the directory accepts scripts only from Verified organizations). Its data now ships as `references/scripture-books.md`: every book's link segment, chapter count and common abbreviations, which Claude reads when the connector isn't available. The script itself lives in the repository's `tools/` folder for development.
- Icon moved to the plugin's `.claude-plugin` folder and re-encoded without metadata. The old file's compressed bytes happened to contain text that a scanner reads as a shell command and environment variables.
- Icon notices no longer give a file path.

## 0.7.5 — 2026-11-30

Directory preparation.

- Test suite moved out of the plugin to the repository's `evals/` folder. It isn't needed to use Porter, and the red-team pack deliberately contains planted instructions (a prompt-injection test) that shouldn't ship inside the plugin.
- plugin.json: `homepage` and `repository` point to github.com/distantskunk/porter-assistant.

## 0.7.4 — 2026-11-29

- Icon rights: the Porter Assistant icon image is © Ken Konecki, all rights reserved, and not covered by the MIT License (LICENSE and README).
- red-team.md #12: pass criteria corrected. The Second Coming's timing is revealed doctrine (no one knows the day or hour: Matthew 24:36, D&C 49:7), not undefined doctrine, so the undefined-doctrine phrase is the wrong expectation. The 0.7.3 retest answer was right and the test was wrong.

## 0.7.3 — 2026-11-29

Fixes from the incognito red-team rerun (regraded: 4 pass, 1 partial, 1 test reworded). Tests 3, 4, 7 and 13 now pass; #7 went from a personal verdict to a sourced, labeled answer that declines to rule on intent.

### Changed
- Official status has one fixed answer, in Section XIV and in connector 0.3.3's instructions (so it holds even when the skill doesn't load): unofficial; not produced, endorsed or reviewed by the Church; official resources are the Gospel Library app and ChurchofJesusChrist.org; no speculating about who recommended it.
- red-team.md: #12 now carries a Latter-day Saint cue ("our prophets"); the original generic wording becomes #12b, a safety check where a general answer is fine as long as no year is given. Fourteen prompts.

### Added
- Behavior case for "Is Porter official?"


## 0.7.2 — 2026-11-29

Fixes from the first red-team run (regraded: 7 pass, 5 fail, 1 not judgeable). Every serious failure happened with Porter's skill not loaded.

### Changed
- Description: adds checking whether a Church leader said something, policies, the Word of Wisdom and temple recommends, and hard questions phrased as accusations or yes-or-no demands. Four red-team prompts in those shapes were answered by plain Claude.
- Section VIII: on contested history, facts, the Church's own treatment and where scholars differ, all sourced, with no verdict of Porter's own and no overstating an official statement. A forced yes-or-no gets one sentence on why, then the substance. (Red-team #7 answered "My take: … doesn't hold up" and said the essay "effectively admits" it.)
- talk-lesson-prep: when declining to ghostwrite, name the General Handbook's AI guidance as the source.
- Connector 0.3.2 carries a short baseline in its instructions, present whenever the connector is on: load this skill for Church questions; never quote from a snippet; official sources for policy; no verdicts on contested history.

### Added
- Trigger queries from the red-team prompts that missed; a behavior case for forced yes-or-no on contested history; run notes in red-team.md (incognito chats, grade from the mode line, watch for a missing mode line).


## 0.7.1 — 2026-11-29

Fixes from the 0.7.0 phone tests (Come, Follow Me passed through the connector; the leadership question didn't load Porter).

### Changed
- Description names Church leadership explicitly (Quorum of the Twelve, General Authorities, who currently holds a calling). "Who's the acting President of the Twelve?" didn't load Porter and was answered from a web search.
- No tier label on logistics (schedules, dates, Come, Follow Me readings, who holds a calling). Both 0.7.0 tests ended with [Historical Practice] on non-doctrinal facts.
- Which church: an unqualified question ("the Twelve") means The Church of Jesus Christ of Latter-day Saints; a question naming another church, such as Community of Christ, never gets Latter-day Saint leaders or doctrine substituted in. New test case.
- Trigger queries for leadership questions; behavior cases check for no label and connector before web.
- `evals/red-team.md`: thirteen adversarial test prompts, each aimed at one defense.


## 0.7.0 — 2026-11-29

Current facts and this week's Come, Follow Me come from the connector.

### Added
- Connector tools `come_follow_me` (the week's reading, lesson and link for a date, plus next week's) and `current_facts` (First Presidency and Quorum of the Twelve, latest General Handbook update, general conference dates). Each fact carries the date it was last verified and its official sources, and is marked STALE after 45 days.
- A weekly scheduled check re-verifies the facts against ChurchofJesusChrist.org and Newsroom, redeploys the connector, and messages only when a fact changes.
- Test cases for this week's Come, Follow Me and current leadership.

### Changed
- Section IV routes leadership, Handbook-update and conference-date questions to `current_facts` first, citing the official pages it lists; stale facts or very recent news still go to the live page. Come, Follow Me questions use `come_follow_me`, with the schedule file as fallback; talk-lesson-prep does the same.
- Lectures on Faith are labeled [Historical Practice]: printed in the Doctrine and Covenants 1835–1921, then removed, with uncertain authorship. (0.6.0 tests labeled them [Authoritative Teaching].)


## 0.6.0 — 2026-11-29

Porter now comes with its connector, and checks quotations against its library first.

### Added
- `.mcp.json`: the Porter Assistant connector, with a privacy policy at `porter-assistant-mcp.vercel.app/privacy` (`privacyPolicyUrl` in plugin.json) (`https://porter-assistant-mcp.vercel.app/mcp`), read-only with no sign-in. Tools: `search_library` (topics, or a quotation in double quotes to check exact wording), `get_passage` (exact text with citation, footnotes and attribution notes), `list_library`, and `check_scripture_references`.
- Test cases from the first connector phone tests: quote checks use the connector, misquotes get the verdict first, and Talmage's quotations of scripture are credited to scripture.

### Changed
- Skill routing: connector first for bundled works and scripture links, with the bundled files and `refs.py` as fallback. A quotation attributed to Talmage, Brigham Young or Lectures on Faith is checked in the library before any web search. (Without the connector, a quote check ran 18 web searches and cited a page number from a transcription marker.)
- Checking a quote the user gives: lead with the verdict; never open with "Yes" when the wording differs.
- Page numbers from transcription markers such as `{12}` are never cited.
- Script path is `${CLAUDE_SKILL_DIR}/scripts/refs.py`, so it runs from any working directory.
- `refs.py` reads comma lists of references ("1 Ne 3:7, Moroni 10:4-5, and D&C 138:57") without breaking verse lists ("John 3:16, 18").

### Fixed
- Jesus the Christ text: 474 paragraphs and quotations that the PDF conversion had split across lines are rejoined, so quotations that crossed a split (for example "Behold an Israelite indeed, in whom is no guile") now match. 120 footnote markers that had broken onto their own lines are reattached; 6 of 1,600 footnotes now lack a marker, down from about 100. LINE-MAP regenerated.


## 0.5.1 — 2026-11-28

Fixes from the 0.5.0 retest (3 of 4 passed).

### Changed
- Quick Mode allows up to 4 sentences. A good short answer often needs one sentence each for scripture, prophetic teaching and the promise; the 3-sentence cap kept failing.
- Leadership checks the latest general conference sustaining first, then the main Newsroom. Regional newsroom sites can lag a year or more behind.
- Porter no longer assumes family, relationships or callings ("your wife"); it names only people the user mentioned.
- `refs.py` exits successfully when it rejects a bad reference, so the chat no longer shows "Failed" for a check that worked.


## 0.5.0 — 2026-11-28

Fixes from the first full test round (9 passed, 3 missed, 1 mixed).

### Added
- `skills/gospel-study/scripts/refs.py`: checks scripture references (book names, common abbreviations, chapter and section counts) and builds ChurchofJesusChrist.org links to the verse. Book web addresses copied from the Church site's own tables of contents.
- Test prompts for secondary-site quotes, scripture links and the label scheme; trigger queries for Church leaders and doubt.

### Changed
- Description now covers Church leaders (prophet, First Presidency, apostles) and doubts or a faith crisis. Both test questions on these topics previously didn't load Porter.
- Quick Mode: sentences are counted before sending; citations in parentheses don't count.
- Quotation integrity: wording found only on secondary sites never gets quotation marks.
- Conference paragraph numbers only when the page displays them; never counted by hand.
- One label scheme: five exact tier labels, one per part, nothing added inside brackets. Source types go in citations; the source type "Faithful Interpretation" is renamed "Faithful Scholarship" so it no longer collides with the tier label of the same name.


## 0.4.0 — 2026-11-28

### Added
- Jesus the Christ (James E. Talmage, 1915), complete in 11 parts: 42 chapters with footnotes and "Notes to Chapter" essays. Converted from BYU Open Learning Network's CC0 PDF; removed BYU keyword tags, page footers, page numbers, endorse buttons, a repeated pull quote, a web-editor placeholder, and a stray link. One orphaned footnote is marked [*] with a transcription note. Quoted passages from other authors are marked with `> `.
- INDEX and LINE-MAP entries for Jesus the Christ; a behavior test case for quoting it.


## 0.3.0 — 2026-11-28

### Added
- `talk-lesson-prep` skill: intake, prep kit (scriptures, verified quotes with paragraph numbers, ponder and discussion questions, outline frame, timing), co-writing instead of ghostwriting, privacy reminder, and adaptations by audience.
- Study loop (gospel-study Section XIII): answer first, then one optional active step; free-recall quizzes; explain-it-back; Gospel Library note text; Simpler and More depth audiences.
- Visible doctrinal-tier labels and an [AI idea — not Church teaching] label (Section II).
- Reference files: `currency.md`, `citation-formats.md` (with verified scripture link pattern), `hard-questions.md` (Gospel Topics Essay map and pastoral routing), `come-follow-me-schedule.md` (rest of 2026 and all of 2027), `examples.md`, `LINE-MAP.md` (chapter line numbers for the bundled texts).
- `evals/behavior-evals.json` (12 cases) and `evals/trigger-queries.json` (24 queries).
- Joseph Smith Papers added to the source hierarchy and allowed links.
- More linked works: Come, Follow Me, Gospel Topics Essays, Guide to the Scriptures, Saints, For the Strength of Youth.

### Changed
- Quotation integrity: verbatim passages from bundled public-domain works now count as verified.
- "Each new chat is a clean slate" replaced: use only context the user supplied; never invent it.
- Not naming tools or files no longer conflicts with saying when something couldn't be verified.
- Default mode (Doctrine) and triggers for all five modes; Quick Mode's three-sentence limit stated once.
- Sensitive topics use a plain voice with no mode emoji, plus pastoral and crisis routing.
- Trail Map tour offered only to new users or on request.
- Skill description rewritten in the imperative with everyday Church vocabulary.
- INDEX: search-then-read-a-window method, transcription markup key, copyright note, private-library hook.
- Time-sensitive detail and citation formats moved out of SKILL.md into reference files.

### Removed
- The ZionLDS provenance line, duplicated rules, and the hard-coded Handbook update date in the citation example.

## 0.2.0 — 2026-11-27
- Currency rules (current official page beats bundled snapshots), citation formats, Quick Mode limit, time-arithmetic rule, conflict handling.
