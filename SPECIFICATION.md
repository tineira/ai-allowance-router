# Specification

This file is binding. It names no language, package, library, command or file format: those are the builder's choice.

## How to read a case

Each case has an id, the moment it belongs to (**build** or **use**), and three parts:

- **Given:** the state of the world, with concrete numbers, times and states.
- **When:** what happens.
- **Then:** the expected result. An implementation passes or fails it, with no interpretation.

When the reason behind a case is not obvious, a **Why** line says it, so a builder can keep the intent where the details differ.

Your agent writes its own executable tests from these cases, in whatever form fits its implementation.

## Constraints

These hold in every case, at both moments.

- **C1. A credential is never shown.** A password, key, token or session never appears in anything the software or the building agent shows, prints, logs or saves outside the place the user keeps it.

_More constraints to be extracted._

## Build-time cases

### B1. A provider with no way to read its usage with what the user has

- **Given** the user wants to include a provider, and the only way the agent found to read its usage needs a key the user does not have,
- **when** the agent finishes researching,
- **then** it explains what is missing and what it is for, and asks whether the user prefers to get it, leave the provider out, or enter its usage by hand, and goes on as the user chose.

_More cases to be extracted._

## Use-time cases

### U1. The preferred provider has no room left

- **Given** the role "coding, medium effort" prefers provider A, then provider B; A has 0% left in its 5-hour window, which resets at 15:00; B has 60% left,
- **when** at 14:10 an agent asks who should do a piece of work for that role,
- **then** the answer is B, with the model and effort set for that role, and it says A was skipped because it is spent until 15:00.

_More cases to be extracted._
