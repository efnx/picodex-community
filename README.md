# picodex community

Public home for [picodex](https://picodex.app): bug reports, feature requests,
and the future home of the plugin SDK and example crates.

Compute like it's 1999!

## Report a bug

Open an issue with the **Bug report** template. Please include:

- picodex version and channel (`stable`, `beta`, `dev`) from `pdx update`
- OS and version
- steps to reproduce and what you expected
- relevant logs: `pdx logs -n 200`, or attach the relevant tail of
  `<px dir>/logs/px.log` (default `~/.config/px/logs/px.log`)
- screenshots or a scrubbed session export if useful

Never paste API keys, tokens, or personal data. Session exports use the
standard scrub policy, but check them before attaching.

## Feature requests

Use the **Feature request** template: describe the problem first, then the
change you want.

## Downloads and feeds

- Landing page: <https://picodex.app/>
- Stable downloads: <https://picodex.app/releases/stable/index.html>
- Dev builds: <https://picodex.app/releases/dev/index.html>
- Feeds: <https://picodex.app/releases/stable/latest.json> and
  <https://picodex.app/releases/dev/latest.json>

## Plugin SDK (planned)

This repo will host the picodex plugin API and published crates (`picodex`,
`picodex-plugin`) once the plugin system lands. Until then, use the issue
tracker for plugin API design feedback.

The app source, CI, and releases live in the private `efnx/picodex` repo.
