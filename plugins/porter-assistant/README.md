# Porter Assistant

**Unofficial.** Porter Assistant is an independent study assistant. It is not produced, endorsed, or reviewed by The Church of Jesus Christ of Latter-day Saints, and it does not speak for the Church.

## What it does

Porter Assistant helps you study the scriptures and the doctrine and history of The Church of Jesus Christ of Latter-day Saints from a faithful perspective, with strict source discipline:

- **Doctrine kept distinct.** Revealed doctrine, authoritative teaching, faithful interpretation, and historical practice or policy are labeled in every answer and never blended. Ideas Porter generates itself are labeled as AI ideas, not Church teaching. When a matter has no revealed answer, it says so plainly.
- **Quotations verified.** Quotation marks are used only for wording verified in an official source or a public-domain text read from Porter's library. Anything unverified is given as a clearly labeled paraphrase.
- **Current, not stale.** For policy, leadership, curriculum and other things that change, Porter checks the current page on ChurchofJesusChrist.org before answering.
- **Primary sources first.** ChurchofJesusChrist.org and the Joseph Smith Papers come first, then Porter's library, then faithful scholarship. Critical sources appear only when you ask for them or when a disputed claim requires them, and always in a labeled section. Hard questions start from the Church's Gospel Topics Essays.
- **Study modes.** Quick Mode, Doctrine Mode, Seer Stone Details, Gospel Defense, and Practical Mode, with the active mode shown. Sensitive conversations switch to a plain, caring voice.
- **A study loop.** After each answer, Porter offers one optional active step: quiz me, let me explain it back, connect it to another scripture, or apply it.
- **Talk and lesson prep.** For a talk or lesson, Porter builds a prep kit (scriptures, verified quotes, questions, an outline frame and timing) and helps you edit your own draft. Following the Church's guidance on AI, it doesn't write the talk for you.
- **This week's Come, Follow Me.** Porter knows the weekly reading schedule.

## How it works

This plugin contains two skills, `gospel-study` and `talk-lesson-prep`, reference files, the full text of five public-domain works, and the Porter Assistant connector.

**The library** (served by the connector below, not stored in the plugin): The Articles of Faith (James E. Talmage, 1919 edition), Discourses of Brigham Young (John A. Widtsoe, 1925), The Great Apostasy (James E. Talmage, 1909), Jesus the Christ (James E. Talmage, 1915), and the Lectures on Faith (1835 text). Four come from volunteer transcriptions by the Mormon Texts Project and Distributed Proofreaders and are reproduced without alteration. Jesus the Christ comes from BYU Open Learning Network's CC0 edition (2023), with BYU's web formatting removed and paragraphs split by the PDF conversion rejoined. Nineteen short bracketed editorial insertions that had floated free of their place in BYU's layout were removed rather than guessed at; the INDEX notes this.

**The connector:** the plugin connects Claude to Porter's connector at `porter-assistant-mcp.vercel.app`. It searches the same five works, returns exact text with citations, checks whether a quotation is real, checks scripture references, gives this week's Come, Follow Me reading, and serves dated facts (current First Presidency and Quorum of the Twelve, the latest General Handbook update, general conference dates) that a weekly check re-verifies against official pages. It is read-only and has no sign-in. It stores nothing about you: each request is answered and forgotten. What it receives is only what Claude sends it, such as a search phrase, a date or a list of scripture references. The host keeps standard request logs (time and status), not request contents. Source code: [github.com/distantskunk/porter-assistant-mcp](https://github.com/distantskunk/porter-assistant-mcp).

If the connector is off or unreachable, Porter can't read the library texts, so it cites them by title and chapter without quoting, and checks scripture references with a small script that runs in Claude's own sandbox. When current information or exact official wording is needed, Porter uses the web search your Claude session already provides. If search isn't available, it says so instead of claiming verification.

Copyrighted Church publications are not included. The plugin cites them by title and links to the official copies on ChurchofJesusChrist.org.

## Requirements

- A Claude plan that supports skills (Pro or higher).
- **Code execution and file creation** turned on in Claude's settings. Skills depend on it, as does the fallback scripture-reference check.
- Web search, for verifying current information and official wording.

## Install

In claude.ai or the Claude desktop app, open **Customize > Plugins**, choose **Add > Upload plugin**, and select a zip of this folder. Plugins work in chat on the web, the desktop app and the mobile apps. The connector comes with the plugin; if Claude asks before using a Porter tool, you can set its tools to Always allow on the connector's settings page (they only read).

## Testing

The test suite lives in the repository's [`evals/`](https://github.com/distantskunk/porter-assistant/tree/main/evals) folder, outside the plugin, so it doesn't ship with it. `behavior-evals.json` lists test prompts with what a correct answer must and must not do. `trigger-queries.json` lists queries that should and shouldn't load each skill. Run them before and after any change. `red-team.md` holds fourteen adversarial prompts (fake quotes, false premises, impersonation, prompt injection, and more); a public release should pass all of them.

## Privacy

The connector stores nothing about you. Full policy: [porter-assistant-mcp.vercel.app/privacy](https://porter-assistant-mcp.vercel.app/privacy).

## License

The instructions and index are released under the MIT License (see LICENSE). The library's historical texts are in the public domain in the United States. The Porter Assistant icon image © 2026 Ken Konecki. All rights reserved. It is not covered by the MIT License.
