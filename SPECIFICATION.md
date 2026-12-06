# Specification

This file is binding. It names no language, package, library, command or file format: those are the builder's choice.

## Three levels

Everything in this spec is one of three things:

- **Constraint:** fixed for everyone. No user answer and no builder choice changes it.
- **Mandatory decision:** the user decides, but the building agent must ask. The spec gives the question, the options, what each one implies and a recommendation.
- **Free:** whatever this spec does not settle is the builder's choice: the language, how things are stored, how an interface looks.

## Core and optional blocks

The **core** is what every implementation does. The **optional blocks** are chosen by the user at build time ([D2](#d2-optional-blocks)). An optional block is optional to choose, not to finish: once chosen, every case in it holds. An optional block adds behavior; it never changes a core case. When a block needs another one, it says so.

## How to read a case

Each case has an id, the moment it belongs to (**build** or **use**), and three parts:

- **Given:** the state of the world, with concrete numbers, times and states.
- **When:** what happens.
- **Then:** the expected result. An implementation passes or fails it, with no interpretation.

When the reason behind a case is not obvious, a **Why** line says it, so a builder can keep the intent where the details differ.

Your agent writes its own executable tests from these cases, in whatever form fits its implementation.

## Words

- **Provider:** a company whose AI subscription the user pays for.
- **Window:** one allowance of a provider that runs out and resets on its own clock, such as "5 hours" or "weekly". A provider has one or more.
- **Short window:** a window of a day or less. **Long window:** longer than a day.
- **Spent:** the share of a window already used, from 0% to 100%.
- **Reset:** the moment a window starts over at 0%.
- **Part of:** a window that spends the same allowance as another one on the same clock, such as a weekly limit for one model inside the provider's general weekly limit. Spending it spends the other one too.
- **Reading:** what the software last learned about a provider's windows. A reading is **live** (recent), **old** (kept from earlier, with its age) or **unknown** (there is none).
- **Agent:** a provider's model at an effort level, run through a given tool. An agent plays one or more roles and spends one or more windows.
- **Role:** a kind of work, such as "coding, medium effort" or "security review". The user names the roles.
- **Room:** what a window has left that may still be planned.
- **Pace:** how much of a long window should be spent by now if it were used evenly until its reset.

## Constraints

These hold in every case, at both moments, in the core and in every optional block.

- **C1. A credential is never shown.** A password, key, token or session never appears in anything the software or the building agent shows, prints, logs, answers or saves outside the place the user keeps it. When filling in an answer would reveal one, that part of the answer is withheld and the answer says it was withheld.
- **C2. A change never silently overwrites another.** When two changes to the user's settings are made at the same time, by people or agents, neither one is lost without notice: the second is refused, says why, and can be made again on top of the first.
- **C3. One provider never stops another.** When one provider cannot be read, or one of its credentials cannot be found, the other providers are read and routed as usual.
- **C4. Spending beyond the plan follows the user's answer to [D3](#d3-who-may-spend-beyond-the-plan).** Whatever lets work spend more than the plan allows (paid overage, a reset marked as available, a released reserve) can be turned on only by whom the user chose.

## Mandatory decisions

The building agent asks each of these at build time. The answers belong to the user, not to this spec: they are kept where the user keeps their own things, and a rebuild reuses them and asks only what is new ([B6](#b6-a-rebuild-reuses-the-answers)).

### D1. Providers

- **Question:** which AI providers do you pay for, and which ones should be routed to?
- **Then, for each provider included:** the agent researches how to read its usage, tells the user what kind of way it found before using it, and the user picks when there is more than one ([B3](#b3-the-user-picks-how-a-provider-is-read)). The kinds, from most to least stable: an official, documented way; the provider's own tool reporting it; reading what the provider's tool keeps on the machine; an undocumented way, which may break without notice and may go against the provider's terms.
- **Recommendation:** include every provider the user pays for; read each one the most stable way available.

### D2. Optional blocks

- **Question:** which optional blocks do you want? (See [Optional blocks](#optional-blocks).)
- **Before asking about a block that only fits some situations, ask about the situation.** For example: do you work on more than one computer? Only then offer shared settings.
- **Recommendation:** the human view and the change history; the rest when the user has a reason for it.

### D3. Who may spend beyond the plan

- **Asked only when** a chosen block lets work spend beyond the plan (the reserve, a reset available, paid overage).
- **Question:** who may turn these on: only you, or also an agent?
- **Options:** *only a person*: an agent that tries is refused and told why. *A person or an agent*: either may, and the change records who did it.
- **Recommendation:** only a person. These cost money or spend what was kept for later.

### D4. Roles and agents

- **Question:** what kinds of work do you hand to agents, and which models at which effort should play each one?
- **Recommendation:** start from a few roles by effort (light, medium, heavy) and one for review; the user can change them at any time later.

## Core

### N1. Setup with the user (build time)

#### B1. A provider with no way to read its usage with what the user has

- **Given** the user wants to include a provider, and the only way the agent found to read its usage needs a key the user does not have,
- **when** the agent finishes researching,
- **then** it explains what is missing and what it is for, and asks whether the user prefers to get it, leave the provider out, or enter its usage by hand, and goes on as the user chose.

#### B2. Only the providers the user chose

- **Given** the user pays for providers A, B and C and answered [D1](#d1-providers) with A and B,
- **when** the software is built and used,
- **then** it never asks C for anything, and C appears nowhere.

#### B3. The user picks how a provider is read

- **Given** the agent found two ways to read provider A: an official one that needs a key with read-only rights, and an undocumented one that works with the login already on the machine,
- **when** it presents them,
- **then** it names the kind of each, says that the undocumented one may break without notice and may go against A's terms, recommends the official one, and uses the one the user picks.

#### B4. The reading matches the provider

- **Given** provider A is set up,
- **when** the agent shows the user the first live reading,
- **then** it asks the user to compare it with what A itself shows, and A counts as set up only once the user confirms it matches.
- **Why:** this is the only check that does not depend on how the reading was obtained.

#### B5. Optional blocks follow the situation

- **Given** the user said they work on one computer,
- **when** the agent asks [D2](#d2-optional-blocks),
- **then** it does not offer shared settings across computers.

#### B6. A rebuild reuses the answers

- **Given** the user answered D1 to D4 for an earlier build, and the spec has since added one new mandatory decision,
- **when** an agent builds the software again,
- **then** it reuses the earlier answers and asks only the new decision.

### N2. Read the usage (use time)

#### N2.1 What a reading holds

- **Given** provider A has a 5-hour window 40% spent that resets at 15:00 and a weekly window 70% spent that resets Thursday at 02:00,
- **when** A is read at 12:00,
- **then** the reading lists both windows with their share spent and reset time, says it was read at 12:00, and is live.

#### N2.2 A recent reading is reused

- **Given** A was read 30 seconds ago,
- **when** anyone asks for A's usage without asking for a fresh reading,
- **then** A is not asked again, and the reading is returned as live.
- **Why:** asking a provider on every request wastes its rate limits.

#### N2.3 A reading turns old

- **Given** A's last reading is 15 minutes old and nobody asked A since,
- **when** anyone asks what is known without asking any provider,
- **then** A's reading is returned as old, with its age, and no provider is asked.

#### N2.4 A fresh reading on demand

- **Given** A was read 3 minutes ago,
- **when** someone asks for a fresh reading,
- **then** A is asked again. If A was read less than a minute ago, it is not asked again and that reading is returned.

#### N2.5 A failed read keeps the last good one

- **Given** A's last good reading is from 11:40, and reading A at 12:00 fails,
- **when** the result is shown,
- **then** it is the 11:40 reading, marked old, with its age.

#### N2.6 The provider asks to wait

- **Given** A answers at 12:00 that it should not be asked again for 10 minutes,
- **when** anyone asks for a fresh reading of A at 12:05,
- **then** A is not asked; its last reading is returned as old. At 12:10 A may be asked again.

#### N2.7 No login or no plan: no reading

- **Given** A has a reading from yesterday, and today A answers that there is no login, or that the account has no plan,
- **when** A is read,
- **then** A's reading becomes unknown, the kept one is dropped, and the answer says why.
- **Why:** a kept reading would look usable again as soon as its windows reset, and work would be sent to an account with no allowance.

### N3. Agents and roles (use time)

#### N3.1 An agent spends what its windows share

- **Given** agent X spends provider A's "model weekly" window, which is part of A's general weekly window; "model weekly" is 30% spent and the general weekly is 100% spent,
- **when** an agent asks who should do work that X can play,
- **then** X is skipped because the general weekly window is spent.

#### N3.2 An effort the model does not offer

- **Given** agent X is set to effort "max", and A's model list says X's model offers only "low", "medium" and "high",
- **when** routing considers X,
- **then** X is skipped, and the reason names the effort that is not offered.

#### N3.3 An unknown role is refused

- **Given** the user's roles are "coding-light", "coding-medium" and "review",
- **when** an agent asks who should do work for "backend",
- **then** the request is refused, and the answer lists the known roles.
- **Why:** an empty answer would read as "nobody has room".

### N4. Decide who gets the work (use time)

#### N4.1 The allowance most likely to go unused comes first

- **Given** at the same moment provider A's weekly window is 60% spent with 3.5 of its 7 days left, and provider B's weekly window is 30% spent with 2 of its 7 days left, and both have an agent for the role,
- **when** an agent asks who should do work for that role,
- **then** B's agent comes first.
- **Why:** B has more allowance left for the time remaining, so it is the one most likely to reset unused. Measured against its pace, A is at 0.8 and B at 2.45 (what is left, over the share of the window still to run).

#### N4.2 A short window nearly full takes no new work

- **Given** the user set provider A's short-window limit at 95%, and A's 5-hour window is 96% spent,
- **when** an agent asks who should do work that A's agents can play,
- **then** A's agents are skipped, and the reason names the 5-hour window.
- **Why:** work started that close to the limit is likely to be cut off midway.

#### N4.3 A spent window

- **Given** A's weekly window is 100% spent and resets Thursday at 02:00,
- **when** routing considers A's agents on Wednesday,
- **then** they are skipped, and the reason names the weekly window.

#### N4.4 A reset that has passed

- **Given** A's last reading says its 5-hour window is 100% spent and resets at 15:00, and it is now 15:10 with no newer reading,
- **when** routing considers A's agents,
- **then** that window counts as 0% spent.

#### N4.5 What routing cannot judge is skipped

- **Given** A's reading is unknown, or one of the windows an agent spends has no known length,
- **when** routing considers that agent,
- **then** it is skipped, with the reason.

#### N4.6 Every skip has a reason

- **Given** providers A and B both have an agent for the role "coding, medium effort"; A has 0% left in its 5-hour window, which resets at 15:00; B has 60% left,
- **when** at 14:10 an agent asks who should do a piece of work for that role,
- **then** the answer is B, with the model and effort set for that role, and it says A was skipped because its 5-hour window is spent until 15:00.

#### N4.7 Leaving someone out

- **Given** the agent asking wrote the work and wants a review from someone else,
- **when** it asks for a reviewer and leaves out its own model, or its whole provider, or its tool,
- **then** every agent that matches what was left out is skipped as excluded.

#### N4.8 Several from different providers

- **Given** a role has five agents with room, three of them from provider A, one from B and one from C,
- **when** an agent asks for three candidates from different providers,
- **then** it gets the best-ranked agent of each of A, B and C.

#### N4.9 Fewer than asked

- **Given** only two agents for a role have room,
- **when** an agent asks for three,
- **then** it gets the two, and the answer says one is missing.

### N5. Answer the agent (use time)

#### N5.1 What the answer holds

- **Given** provider A's agent X, model "m-large" at effort "high", run through tool T, comes first,
- **when** the answer is given,
- **then** it names the provider, the model, the effort, and what to give tool T so it runs that model at that effort.

#### N5.2 How to tell a tool is a setting

- **Given** tool T changes how it takes the effort,
- **when** the user, or an agent, updates how T takes the model and the effort,
- **then** the next answers use the new form, and no rebuild is needed.

#### N5.3 Not known how to tell the tool

- **Given** nobody set how tool T takes the model and the effort,
- **when** X is the answer,
- **then** the answer names the model and effort and says it does not know how to give them to T, instead of guessing.

### N6. An agent hit the limit (use time)

#### N6.1 One window

- **Given** a reading at 11:00 shows A's 5-hour window at 80%, and at 11:20 an agent running on A gets an "allowance used up" error on that window, which resets at 13:00,
- **when** it reports it,
- **then** routing treats that window as spent until 13:00, and the reason says it was reported at 11:20. A fresh reading of A is asked for.

#### N6.2 A window with no known reset, or the whole provider

- **Given** an agent reports that provider A is used up without naming a window,
- **when** it is reported,
- **then** every window of A counts as spent until its own reset. A window whose reset is unknown, or already past, counts as spent for one hour.

#### N6.3 A reading clears the report

- **Given** A was reported spent at 11:20,
- **when** a live reading at 11:30 shows that window below 100%,
- **then** the report no longer holds.

### N7. Say when a provider cannot be read (use time)

#### N7.1 The last good reading and why

- **Given** A's last good reading is from 08:55, and every read of A since has failed because its login is out of date,
- **when** anyone asks for A's usage at 12:00,
- **then** the answer shows the 08:55 reading as old, with its age, says the latest read failed because the login is out of date, and says what the user can do about it.
- **Why:** the software cannot know when the provider stopped answering, only when it last got a good reading. That age is what tells the user how far to trust it.

#### N7.2 The others go on

- **Given** A cannot be read,
- **when** an agent asks who should do work,
- **then** B and C are routed as usual (C3), and A's agents are skipped with the reason.

### N8. Follow each provider's changes (use time)

#### N8.1 The first look only records

- **Given** A's model list has never been read,
- **when** it is read for the first time,
- **then** every model in it is recorded as known, and none is announced as new.

#### N8.2 A new model

- **Given** A's model list was read yesterday, and today it has a model nobody has seen before, that no agent uses and that the user has not dismissed,
- **when** the list is read,
- **then** the model is announced as new until the user makes an agent with it or dismisses it.

#### N8.3 A retired model

- **Given** agent X uses model "m-old", and A's latest model list no longer has it,
- **when** routing considers X,
- **then** X is skipped as retired.

#### N8.4 Model lists are not read on every request

- **Given** A's model list was read 3 hours ago,
- **when** an agent asks who should do work,
- **then** the list is not read again. It is read at most once a day unless the user asks for it.

#### N8.5 A new window

- **Given** A's readings have always shown a 5-hour and a weekly window, and today's live reading also shows a "monthly" window,
- **when** the reading arrives,
- **then** "monthly" is announced as a new window until the user acknowledges it.

#### N8.6 A window that is gone

- **Given** A's "model weekly" window has been missing from every live reading of A for 24 hours, over at least 3 readings,
- **when** routing considers the agents that spend it,
- **then** the window counts as gone: it no longer blocks anyone. An agent whose only windows are gone is skipped, and the reason says to pick new ones. An agent whose gone window was part of another one keeps spending that other one.

#### N8.7 Forget or replace a gone window

- **Given** "model weekly" is gone, and A now shows "model weekly v2",
- **when** the user replaces the first with the second,
- **then** every agent and setting that named the old window names the new one. Forgetting it instead removes it from every agent and setting.

## Optional blocks

_The cases of each block are still to be written._

| Block | What it adds | Needs |
|---|---|---|
| **O1. Human view** | A view where a person sees each provider's windows, how spent each one is against its pace, and what is old or cannot be read; marking one provider as the main one; hiding providers from the view | |
| **O2. Settings editor for humans** | A place where a person changes providers, agents, roles and limits, and sets or removes a provider's key without ever seeing it again | |
| **O3. Change history** | Every change to the settings keeps who made it, why, and the version before it; any version can be brought back | |
| **O4. Settings shared across computers** | Every computer that chooses a shared place uses the same settings; a computer that cannot reach them routes on its last copy and says so | O3 |
| **O5. Reserve** | A share of each long window that routing never plans, and releasing it until the next reset (follows D3) | |
| **O6. Reset available** | A provider marked as having a reset to use goes first and may be spent to 100% until the mark ends by itself (follows D3) | |
| **O7. Role escalation** | When a role has no room, routing asks the next role up, never an easier one | |
| **O8. Turn a provider off** | A provider can be left out of everything without forgetting its windows, agents and roles, and brought back as it was | |
| **O9. Paid overage** | A provider whose plan allows paying beyond the allowance can be used past 100% (follows D3) | |
