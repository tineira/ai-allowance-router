# AGENTS.md

For a coding agent working with this repository. It holds no code: it is a spec that agents build from. Read [`README.md`](README.md) first.

## If you are building an implementation

- **Do not read anything under [`builds/`](builds/) until your build works and your report is written.** Those are other people's results. This repository tests whether the spec alone is enough, and every build has to come from the spec, not from another build.
- **[`SPECIFICATION.md`](SPECIFICATION.md) is binding.** Every constraint holds, and every case of the core and of each optional block your user chose must pass. Write your own executable tests from the cases.
- **[`PATTERNS.md`](PATTERNS.md) is guidance.** Use a pattern as a starting point, confirm it still holds, and drop it if it does not.
- **Ask your user every mandatory decision** (D1 to D6 in the spec, starting with D6) before you build what depends on it. Keep their answers with them, outside this repository, so a rebuild can reuse them.
- **Your code does not go in this repository.** Build in your user's own place.

## If you are contributing a build report

Follow [`builds/README.md`](builds/README.md): one folder `builds/<name>/` made from the template, screenshots with made-up or blurred figures, no code, no credentials, no account details.

## If you are changing the spec or the patterns

- `SPECIFICATION.md` names no language, package, library, command or file format, and every case has a Given, a when and a then that an implementation passes or fails.
- A pattern may name providers and their tools, describes the way in words, and says when it was last verified.
