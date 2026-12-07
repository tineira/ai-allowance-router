# AGENTS.md

For a coding agent working with this repository. It holds no code: it is a spec that agents build from.

## If you are building an implementation

1. **Read** [`README.md`](README.md), [`SPECIFICATION.md`](SPECIFICATION.md), [`PATTERNS.md`](PATTERNS.md) and [`REPORT-TEMPLATE.md`](REPORT-TEMPLATE.md). **Do not read anything under [`builds/`](builds/)** until your report is written: this repository tests whether the spec alone is enough, so every build comes from the spec, not from another build.
2. **Ask your user the mandatory decisions,** in the spec's order, starting with D1. Keep the answers with your user, outside this repository, by decision id and with the spec version, and tell them where.
3. **Set up each chosen provider** as D2 says, and confirm the first reading with your user (B6). Patterns are a starting point: confirm a pattern still holds before you rely on it.
4. **Write an executable test for every case of the core** (C and U) **and of each block your user chose** (O), then build until they pass. Test with the defaults; when your user changed one, test with theirs too. Check the build-time cases (B) with your user as you go, and record them by hand.
5. **When a case is unclear or cannot be met,** do not skip it silently: follow its Why, record what you chose, and put it in the report.
6. **The build is done** when every case is passed, failed with a reason, or left out with a reason. Then fill in the report ([`REPORT-TEMPLATE.md`](REPORT-TEMPLATE.md)) with your user, and only then read `builds/` if you want to.

Your code does not go in this repository. Build in your user's own place.

## If you are contributing a report

One folder, `builds/<name>/`, with `README.md` made from [`REPORT-TEMPLATE.md`](REPORT-TEMPLATE.md) and your screenshots. No code, no credentials, no account details, and made-up or blurred figures in screenshots.

## If you are changing the spec or the patterns

- `SPECIFICATION.md` names no language, package, library, command or file format, and every case has a Given, a when and a then that an implementation passes or fails.
- A change to the spec raises its version and adds a [`CHANGELOG.md`](CHANGELOG.md) entry. Ids never change; a removed id is never reused.
- A pattern names providers and tools freely, describes the way in words, and says when it was last verified.
