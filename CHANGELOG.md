# Changelog

Each version of [`SPECIFICATION.md`](SPECIFICATION.md). A report cites the version it was built from.

- **Minor version** (1.0 to 1.1): cases added or clarified, without changing what an existing case expects.
- **Major version** (1.x to 2.0): an existing case expects something different, or is removed.

Ids never change once published, and the id of a removed case is never reused.

## 1.0 (2026-12-06)

The first version. It was written from company-usage, a build that came before the spec ([`builds/company-usage/`](builds/company-usage/)), and reviewed in three rounds by three independent AI reviewers before publication. Builds share a business goal, not an identical behavior: the goals and constraints bind every build, and the cases are a reference behavior each build may adapt, with a reason. The optional blocks are in [`OPTIONAL.md`](OPTIONAL.md), which shares this version.
