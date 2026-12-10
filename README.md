# Porter Assistant

An unofficial Claude plugin for Latter-day Saint gospel study. Porter Assistant is not a product of The Church of Jesus Christ of Latter-day Saints, and is not produced, endorsed or reviewed by the Church. The Church's official resources are the Gospel Library app and [ChurchofJesusChrist.org](https://www.churchofjesuschrist.org).

## Install

In Claude (web or desktop app):

1. Open **Customize > Plugins**.
2. Choose **Add > Add marketplace** and enter `distantskunk/porter-assistant`.
3. Add **Porter Assistant** from the list, then connect its connector when asked (no sign-in).

It then works in the mobile apps too. In Claude Code: `claude plugin marketplace add distantskunk/porter-assistant`, then `claude plugin install porter-assistant@porter`.

New releases reach you through the marketplace.

## What's here

- `plugins/porter-assistant/`: the plugin. Its [README](plugins/porter-assistant/README.md) explains what it does, and the root [CHANGELOG](CHANGELOG.md) lists each release.
- `.claude-plugin/marketplace.json`: the marketplace listing.
- `tools/refs.py`: the scripture-reference checker the connector's check_scripture_references was ported from. Kept outside the plugin.
- `CHANGELOG.md`: the plugin's release history.
- `evals/`: Porter's test suite (behavior cases, trigger queries and a red-team pack). Kept outside the plugin so it doesn't ship to users.

Porter uses a small read-only connector at porter-assistant-mcp.vercel.app, which stores nothing about you. See its [privacy policy](https://porter-assistant-mcp.vercel.app/privacy).

## License

Code and instructions: MIT (see LICENSE). Library texts (served by the connector): public domain in the United States. The Porter Assistant icon image © 2026 Ken Konecki. All rights reserved. It is not covered by the MIT License.
