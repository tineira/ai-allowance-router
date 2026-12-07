# AGENTS.md

For a coding agent working with this repository. It holds no code: it is a spec that agents build from.

## If you are building an implementation

1. **Read** [`README.md`](README.md), [`SPECIFICATION.md`](SPECIFICATION.md), [`PATTERNS.md`](PATTERNS.md) and [`REPORT-TEMPLATE.md`](REPORT-TEMPLATE.md), and later the blocks of [`OPTIONAL.md`](OPTIONAL.md) your user chooses. **Do not read anything under [`builds/`](builds/)** until your report is written: this repository tests whether the spec alone is enough, so every build comes from the spec, not from another build.
2. **Ask D1 and D2.** Keep every answer with your user, outside this repository, by decision id and with the spec version, and tell them where.
3. **Set up each chosen provider** as D2 says, and confirm its first reading with your user and that reads leave no trace (B5, B6); a quick read you throw away later is fine for this. Patterns are a starting point: confirm a pattern still holds before you rely on it.
4. **Ask D3 to D5,** now that the windows and models are known, and then the decisions of the blocks your user chose.
5. **Build to meet every goal (G) and constraint (C).** The cases (U, and O for the chosen blocks) are the reference behavior: keep each one, or adapt it to how your user works when that serves them better, as long as the goals and constraints still hold, and record why. Write an executable test for every C case and every kept or adapted U and O case, against made-up providers and a clock the test sets, then build until they pass. A case about what a person sees may be checked by hand with your user. Test with the defaults; when your user changed one, test with theirs too. Check the build-time cases (B) with your user as you go, and record them by hand.
6. **When a case is unclear or cannot be met,** do not skip it silently: follow its Why and the goals, record what you chose, and put it in the report.
7. **The build is done** when every goal and every case has a result. It **meets the spec** as [How this spec works](SPECIFICATION.md#how-this-spec-works) says: every goal shown met, every C case passing, every decision asked, and every other case passing, adapted with a reason, or not applicable. Then fill in the report ([`REPORT-TEMPLATE.md`](REPORT-TEMPLATE.md)) with your user, and only then read `builds/` if you want to.

Your code does not go in this repository. Build in your user's own place.

## If you are contributing a report

One folder, `builds/<name>/`, with `README.md` made from [`REPORT-TEMPLATE.md`](REPORT-TEMPLATE.md) and any screenshots, plus your row in [`builds/README.md`](builds/README.md). No code, no credentials, no account details, and made-up or blurred figures in screenshots.

## If you are changing the spec or the patterns

- `SPECIFICATION.md` and `OPTIONAL.md` name no language, package, library, command or file format, every case has a Given, a when and a then that a build keeping it passes or fails, and the goals say what every build must reach.
- A change to the spec raises its version and adds a [`CHANGELOG.md`](CHANGELOG.md) entry. Ids never change; a removed id is never reused.
- A pattern names providers and tools freely, describes the way in words, and says when it was last verified.
