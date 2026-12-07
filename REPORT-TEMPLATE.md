# Report template

Copy this file into `builds/<name>/README.md`, fill it in with your user, and open a pull request with only that folder. Read it before you build, so you know what to note down while you do. A build that stopped halfway is worth a report too: say where it stopped.

A report never holds code, credentials, email addresses, account names or ids, or real allowance figures that could identify an account. Use made-up or blurred figures in screenshots.

---

# <Name of your build>

- **Builder:** <your name or handle>
- **Spec version:** <the version at the top of SPECIFICATION.md, for example 1.0>
- **Repository copy:** <the commit you built from, or the date you copied it; PATTERNS.md can change within a version>
- **Built with:** <the coding agent and model that did the work>
- **Runs on:** <operating system, language, kind of app>
- **Your repository (optional):** <link, or "not shared">
- **Independent build?** <yes: built from the spec alone, without reading other reports | no: say why>
- **Finished?** <yes | stopped at: where, and why>

## What I chose

- **Your agent workflow (D1):** <how your agents start work and ask the router, in a line or two>
- **Providers (D2):** <which ones, and the kind of way each is read>
- **Optional blocks (D5):** <which ones>
- **Other decisions (D3, D4, and D6, D7 in OPTIONAL.md):** <only those you want to share>
- **Defaults you changed:** <which, and to what; or none>

## Goals

For each goal of the spec: met or not, and how it was shown.

| Goal | Met? | How it was shown |
|---|---|---|
| G1 | | |
| G2 | | |
| G3 | | |
| G4 | | |
| G5 | | |

## Cases

One row per case of the core and of the blocks you chose. **Result:** pass, adapted (changed to fit how the user works, with the goals and constraints still holding), fail, not applicable (the case's situation never came up, such as a B case), left out, or unclear; every result but pass has a note saying why. **Checked by:** a test, by hand with the user, or not checked.

**Totals:** core <n> pass, <n> adapted, <n> fail, <n> not applicable, <n> left out, <n> unclear; chosen blocks, the same.

| Case | Result | Checked by | Note |
|---|---|---|---|
| C1.1 | | | |
| … | | | |

## Where the agent had to guess

<Cases or words the spec left open, and what was chosen.>

## How much the user had to help

<What the agent could not do or decide alone.>

## Screenshots

<Images in this folder, each with a line saying what it shows.>

## What I learned

<What surprised you, what took longest, what the spec or the patterns got right or wrong. A way to read a provider that PATTERNS.md lacks is worth its own pull request there.>

## What I thought of the experience

<Would you build from an open spec again? What would make it better?>
