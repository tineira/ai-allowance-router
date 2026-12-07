# Specification

> **Building from this spec?** Do not read the reports under [`builds/`](builds/) until your build works and your own report is written. See [`AGENTS.md`](AGENTS.md).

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

- **C1. A credential is never shown.** A password, key, token or session never appears in anything the software or the building agent shows, prints, logs, answers or saves outside the place the user keeps it. When an answer would reveal one, the whole value it is in is withheld, or the whole answer when cutting part of it could change what it means, and the answer says so.
- **C2. A change never silently overwrites another.** A change to the user's settings is applied to them as they are at that moment and touches only what it changes, so changes to different settings made at the same time, by people or agents, all hold. A change worked out on a view of the settings that has changed since, such as an editor opened before someone else saved, is refused, says why, and can be made again on top.
- **C3. One provider never stops another.** When one provider cannot be read, or one of its credentials cannot be found, the other providers are read and routed as usual.
- **C4. Spending beyond the plan follows the user's answer to [D3](#d3-who-may-spend-beyond-the-plan).** Whatever lets work spend more than the plan allows (paid overage, a reset marked as available, a released reserve) can be turned on only by whom the user chose for it.
- **C5. Reading the usage leaves the user's things alone.** Reading a provider never rewrites the user's logins or any other file of the provider's tools, and never looks through the user's sessions, conversations or history. It spends none of the provider's allowance, unless the user accepted a way that does ([D1](#d1-providers)).

## Mandatory decisions

The building agent asks each of these at build time, starting with [D6](#d6-your-agent-workflow), since the others build on it. The answers belong to the user, not to this spec: they are kept where the user keeps their own things, and a rebuild reuses them and asks only what is new ([B6](#b6-a-rebuild-reuses-the-answers)).

### D1. Providers

- **Question:** which AI providers do you pay for, and which ones should be routed to?
- **Then, for each provider included:** the agent researches how to read its usage, tells the user what kind of way it found before using it, and the user picks when there is more than one ([B3](#b3-the-user-picks-how-a-provider-is-read)). The kinds, from most to least stable: an official, documented way; the provider's own tool reporting it; reading what the provider's tool keeps on the machine; an undocumented way, which may break without notice and may go against the provider's terms. For the way it means to use, the agent reads the provider's terms and tells the user whether they allow it, forbid it or say nothing about it, quoting the line it relies on. The account is the user's, and so is the decision.
- **If the only way to read a provider spends its allowance,** for example by sending it a prompt, the agent says so before using it: what each reading costs and how often it would read. The user chooses whether to accept that cost, enter the usage by hand, or leave the provider out ([B7](#b7-a-way-to-read-that-spends-allowance)).
- **Recommendation:** include every provider the user pays for; read each one in the most stable way available that spends nothing.

### D2. Optional blocks

- **Question:** which optional blocks do you want? (See [Optional blocks](#optional-blocks).)
- **Before asking about a block that only fits some situations, ask about the situation.** For example: do you work on more than one computer? Only then offer shared settings. Do you expect to add or drop providers often? Only then offer providers added after the build.
- **Recommendation:** the human view and the change history; the rest when the user has a reason for it.

### D3. Who may spend beyond the plan

- **Asked only when** a chosen block lets work spend beyond the plan (the reserve, a reset available, paid overage).
- **Question, for each of these that a chosen block offers:** who may turn it on: only you, or also an agent? Each one gets its own answer.
- **Options:** *only a person*: an agent that tries is refused and told why. *A person or an agent*: either may, and the change records who did it.
- **Recommendation:** only a person for paid overage, which costs money, and for marking a reset. For releasing the reserve, either is reasonable: it only spends what the user set aside, until the next reset.

### D4. Roles and agents

- **Question:** what kinds of work do you hand to agents, and which models at which effort should play each one?
- **Recommendation:** start from the roles the user's workflow already has ([D6](#d6-your-agent-workflow)); with none, from a few roles by effort (light, medium, heavy) and one for review. The user can change them at any time later.

### D5. What paid overage allows

- **Asked only when** the user chose paid overage ([O9](#o9-paid-overage)).
- **Question:** when paid overage is on for a provider and one of its windows is at 100%, may new work still go there?
- **Options:** *a safety net only*: routing plans as if the allowance ended at 100%, and overage only keeps work already running from being cut off. *New work too*: that provider's agents still get new work past 100%, after every agent that has room left in its allowance.
- **Recommendation:** a safety net only. New work past 100% is paid for, and an agent would choose it without the user seeing the bill.

### D6. Your agent workflow

- **Asked first.** The router is meant to fit into the way the user already works with agents, not to replace it.
- **Questions:** How do your agents start work today, and who picks their model? Who will ask the router: an orchestrating agent, a script, or you? Which roles or kinds of work do you already name? Where do your agents report when they hit a limit?
- **Then:** the agent builds the answer ([N5](#n5-answer-the-agent-use-time)) and the reports ([N6](#n6-an-agent-hit-the-limit-use-time)) where and how that workflow expects them ([B8](#b8-the-build-fits-the-workflow-the-user-already-has)).
- **Recommendation:** change the build until it fits the workflow completely; the spec says what must hold, not how it plugs in.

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
- **then** it names the kind of each, says that the undocumented one may break without notice, quotes what A's terms say about using A that way (or says they say nothing), recommends the official one, and uses the one the user picks.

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

#### B7. A way to read that spends allowance

- **Given** the only way the agent found to read provider A sends A a short prompt, which spends a little of A's allowance each time,
- **when** it presents that way,
- **then** it says what one reading costs and how often the software would read A, and asks whether the user accepts that cost, prefers to enter A's usage by hand, or leaves A out. It uses that way only if the user accepts.
- **And** once accepted, A is read no more often than the user agreed, and A's reading says that reading it has a cost.

#### B8. The build fits the workflow the user already has

- **Given** the user answered [D6](#d6-your-agent-workflow): an orchestrating agent starts every piece of work for roles named "light", "heavy" and "review", and passes each agent its model through a launch line it builds itself,
- **when** the agent builds the router,
- **then** "light", "heavy" and "review" become the roles of [D4](#d4-roles-and-agents), the orchestrating agent can ask the router for a role and get what to put in its own launch line ([N5](#n5-answer-the-agent-use-time)), and an agent that hits a limit can report it from where that workflow already reports trouble ([N6](#n6-an-agent-hit-the-limit-use-time)).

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
- **And** when A asks to wait without saying how long, it is not asked again for 15 minutes. The wait holds even when someone asks for a fresh reading.

#### N2.7 No login or no plan: no reading

- **Given** A has a reading from yesterday, and today there is no login for A on the machine, or A answers that the account has no plan,
- **when** A is read,
- **then** A's reading becomes unknown, the kept one is dropped, and the answer says why.
- **Why:** a kept reading would look usable again as soon as its windows reset, and work would be sent to an account with no allowance.
- **And** answers like these are not live readings, so days of them never make one of A's windows gone ([N8.6](#n86-a-window-that-is-gone)).

#### N2.8 A login that is refused or out of date

- **Given** A has a reading from 11:40, and at 12:00 A refuses the login it is asked with, or the login is out of date and cannot be renewed,
- **when** A is read,
- **then** the 11:40 reading is kept and returned as old, and the answer says why ([N7.1](#n71-the-last-good-reading-and-why)).
- **Why:** unlike [N2.7](#n27-no-login-or-no-plan-no-reading), the account still has its plan; only the way in needs fixing.

#### N2.9 An answer that is not a reading

- **Given** A answers with something that is not a usage report, such as an error page or a report in a shape nobody knows,
- **when** A is read,
- **then** it counts as a failed read ([N2.5](#n25-a-failed-read-keeps-the-last-good-one)), not as a reading with no windows. A report that is valid and has no windows, such as an account whose plan has none, is a live reading with no windows.

#### N2.10 What a window may lack

- **Given** A reports a window without a reset time, and another without its length,
- **when** A is read,
- **then** both windows are kept: the first with its reset unknown, the second with its length unknown. When A does not give a window's length, the user may set it; when A gives it, A's length wins.

### N3. Agents and roles (use time)

#### N3.1 An agent spends what its windows share

- **Given** agent X spends provider A's "model weekly" window, which is part of A's general weekly window; "model weekly" is 30% spent and the general weekly is 100% spent,
- **when** an agent asks who should do work that X can play,
- **then** X is skipped because the general weekly window is spent.

#### N3.2 An effort the model does not offer

- **Given** agent X is set to effort "max", and A's model list says X's model offers only "low", "medium" and "high",
- **when** routing considers X,
- **then** X is skipped, and the reason names the effort that is not offered.
- **And** when A's model list says nothing about which efforts X's model offers, or does not list the model at all, X is not skipped for its effort.

#### N3.3 An unknown role is refused

- **Given** the user's roles are "coding-light", "coding-medium" and "review",
- **when** an agent asks who should do work for "backend",
- **then** the request is refused, and the answer lists the known roles.
- **Why:** an empty answer would read as "nobody has room".
- **And** a refused request changes nothing: no state is kept, and no provider or model list is asked.

#### N3.4 No role: every agent

- **Given** an agent asks who should do work without naming a role,
- **when** routing answers,
- **then** it considers every agent, including agents with no role.

#### N3.5 Settings with a mistake

- **Given** the user's settings have a mistake, such as an agent playing a role that does not exist,
- **when** anyone asks for usage or for who should do work,
- **then** the usage is read and shown as usual; routing is refused with a message that names the mistake and where the settings are; and the settings are never repaired or overwritten by the software.

### N4. Decide who gets the work (use time)

#### N4.1 The allowance most likely to go unused comes first

- **Given** at the same moment provider A's weekly window is 60% spent with 3.5 of its 7 days left, and provider B's weekly window is 30% spent with 2 of its 7 days left, and both have an agent for the role,
- **when** an agent asks who should do work for that role,
- **then** B's agent comes first.
- **Why:** B has more allowance left for the time remaining, so it is the one most likely to reset unused. Measured against its pace, A is at 0.8 and B at 2.45 (what is left, over the share of the window still to run).

#### N4.2 A short window nearly full takes no new work

- **Given** the user set provider A's short-window limit at 95%, and A's 5-hour window is 96% spent,
- **when** an agent asks who should do work that A's agents can play,
- **then** A's agents are skipped, and the reason names the 5-hour window. At exactly 95% they are skipped too.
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
- **And** an old reading is not a reason to skip: routing uses it, as the best that is known.

#### N4.6 Every skip has a reason

- **Given** providers A and B both have an agent for the role "coding, medium effort"; A has 0% left in its 5-hour window, which resets at 15:00; B has 60% left,
- **when** at 14:10 an agent asks who should do a piece of work for that role,
- **then** the answer is B, with the model and effort set for that role, and it says A was skipped because its 5-hour window is spent until 15:00.

#### N4.7 Leaving someone out

- **Given** the agent asking wrote the work and wants a review from someone else,
- **when** it asks for a reviewer and leaves out its own model, or its whole provider, or its tool,
- **then** every agent that matches what was left out is skipped as excluded.
- **And** a value that matches nothing is pointed out, so a typo does not go unnoticed.

#### N4.8 Several from different providers

- **Given** a role has five agents with room, three of them from provider A, one from B and one from C,
- **when** an agent asks for three candidates from different providers,
- **then** it gets the best-ranked agent of each of A, B and C.

#### N4.9 Fewer than asked

- **Given** only two agents for a role have room,
- **when** an agent asks for three,
- **then** it gets the two, and the answer says one is missing.

#### N4.10 The provider says the account is out of credits

- **Given** A's windows are below 100%, but A reports that the account is out of credits,
- **when** routing considers A's agents,
- **then** they are skipped, and the reason says A is out of credits. A window at 95% or 100% is never read as "out of credits" by itself.

#### N4.11 An agent that spends several windows

- **Given** agent X spends A's 5-hour window, which has plenty of room, and A's weekly window, which is close to its pace,
- **when** routing ranks X,
- **then** X ranks by the weekly window, its tightest, and the answer names that window as the one that limits X.

#### N4.12 A window the reading does not show

- **Given** agent X spends A's "model weekly" window, and A's latest reading does not list it,
- **when** routing considers X,
- **then** that window counts as not started (0% spent), until it counts as gone ([N8.6](#n86-a-window-that-is-gone)). If it is part of another window, X still spends that other one.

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

#### N5.4 Only the model and the effort

- **Given** an agent gets an answer for tool T,
- **when** it reads what to give T,
- **then** it finds only what sets the model and the effort. The answer never carries anything that changes T's permissions or skips T's own approvals; how the agent is launched beyond the model and the effort belongs to whoever launches it.

#### N5.5 A model name that could change the launch

- **Given** agent X's model name has spaces, starts with a dash, or holds characters that the tool could read as more instructions,
- **when** routing considers X,
- **then** X is skipped, and the reason says its model name is unsafe to pass to the tool.

### N6. An agent hit the limit (use time)

#### N6.1 One window

- **Given** a reading at 11:00 shows A's 5-hour window at 80%, and at 11:20 an agent running on A gets an "allowance used up" error on that window, which resets at 13:00,
- **when** it reports it,
- **then** routing treats that window as spent until 13:00, and the reason says it was reported at 11:20. A fresh reading of A is asked for.

#### N6.2 A window with no known reset, or the whole provider

- **Given** an agent reports that provider A is used up without naming a window,
- **when** it is reported,
- **then** every window of A counts as spent until its own reset, including the windows A's agents spend that the last reading did not show. A window whose reset is unknown, or already past, counts as spent for one hour.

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
- **And** each reason is said as itself: a login out of date, the provider's tool not found on the machine, or a renewal that did not finish in time each have their own message. The message stays until a good reading of A replaces it.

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
- **And** a model announced as new that leaves A's list and comes back is announced again.

#### N8.3 A retired model

- **Given** agent X uses model "m-old", and A's latest model list no longer has it,
- **when** routing considers X,
- **then** X is skipped as retired.

#### N8.4 Model lists are not read on every request

- **Given** A's model list was read 3 hours ago,
- **when** an agent asks who should do work,
- **then** the list is not read again. It is read at most once a day unless the user asks for it, and never more than once a minute. After a failed read it is not read again for an hour; after A asks to wait, not for six hours, even if the user asks.

#### N8.5 A new window

- **Given** A's readings have always shown a 5-hour and a weekly window, and today's live reading also shows a "monthly" window,
- **when** the reading arrives,
- **then** "monthly" is announced as a new window until the user acknowledges it.

#### N8.6 A window that is gone

- **Given** A's "model weekly" window has been missing from every live reading of A for 24 hours, over at least 3 readings,
- **when** routing considers the agents that spend it,
- **then** the window counts as gone: it no longer blocks anyone. An agent whose only windows are gone is skipped, and the reason says to pick new ones. An agent whose gone window was part of another one keeps spending that other one.
- **And** a window that shows up again is no longer gone. Only live readings count toward the 24 hours and the 3 readings: a kept reading shown again is not a new one.

#### N8.7 Forget or replace a gone window

- **Given** "model weekly" is gone, and A now shows "model weekly v2",
- **when** the user replaces the first with the second,
- **then** every agent and setting that named the old window names the new one. Forgetting it instead removes it from every agent and setting.
- **And** a window that live readings still show cannot be forgotten: it would come back as new at the next reading.

#### N8.8 A model list that looks wrong

- **Given** A's last good model list had 10 models,
- **when** A's next list comes back empty, or with 1 model,
- **then** it is not trusted: the last good list is kept, marked old, and no agent is marked retired because of it.
- **Why:** a broken answer would otherwise retire every agent of A at once.

#### N8.9 No settings, no judging

- **Given** the user's settings cannot be read, or do not exist yet,
- **when** the model lists are due,
- **then** no model list is read, and nothing is announced as new or retired until the settings can be read.


## Optional blocks

The user picks these at build time ([D2](#d2-optional-blocks)).

| Block | What it adds | Needs |
|---|---|---|
| [O1. Human view](#o1-human-view) | A person sees each provider's windows against their pace, and what is old or cannot be read | |
| [O2. Settings editor for humans](#o2-settings-editor-for-humans) | A person changes providers, agents, roles and limits, and sets provider keys | |
| [O3. Change history](#o3-change-history) | Every change keeps who, why and the version before; any version can be brought back | |
| [O4. Settings shared across computers](#o4-settings-shared-across-computers) | Every computer that chooses a shared place uses the same settings | O3 |
| [O5. Reserve](#o5-reserve) | A share of each long window that routing never plans, and releasing it until the next reset | |
| [O6. Reset available](#o6-reset-available) | A provider with a reset to use goes first until its allowance is spent | |
| [O7. Role escalation](#o7-role-escalation) | When a role has no room, routing asks the next role up, as the user chained them | |
| [O8. Turn a provider off](#o8-turn-a-provider-off) | A provider is left out of everything without forgetting how it was set up | |
| [O9. Paid overage](#o9-paid-overage) | A provider whose plan lets the user pay beyond the allowance may be used past 100% | |
| [O10. Routing log](#o10-routing-log) | A record of what routing answered and why, to check its decisions later | |
| [O11. Providers added after the build](#o11-providers-added-after-the-build) | Add or remove a provider whose way of reading was not built in, with no rebuild | |

### O1. Human view

#### O1.1 Each window against its pace

- **Given** provider A's weekly window is 60% spent, and 3.5 of its 7 days have run,
- **when** a person looks at A,
- **then** they see the window 60% spent next to a mark at 50%, where an even pace would stand now, so they can tell it is being spent faster than its pace.

#### O1.2 Looking never asks a provider

- **Given** the view is open and refreshes what it shows every few minutes,
- **when** it refreshes,
- **then** it shows what is already known and asks no provider. A provider is asked only when the person asks for a refresh, and that refresh is a fresh reading ([N2.4](#n24-a-fresh-reading-on-demand)).
- **Why:** a view that is always open would otherwise spend the providers' rate limits on its own.

#### O1.3 Old and unknown are visible

- **Given** A's reading is 40 minutes old and B cannot be read because its login is out of date,
- **when** a person looks,
- **then** A shows its age, and B shows why it cannot be read ([N7.1](#n71-the-last-good-reading-and-why)).

#### O1.4 The main provider at a glance

- **Given** the person chose A as their main provider, and A's most spent window is at 92%,
- **when** they glance at the summary that is always visible,
- **then** it shows 92%, and it stands out because it is at 90% or more. A window at 100% shows as spent. Until the person chooses, the first provider is the main one.

#### O1.5 Hiding is only for the view

- **Given** the person hid provider C from the view,
- **when** an agent asks who should do work,
- **then** C is read and routed as usual; it is only missing from the view.

#### O1.6 News from the providers

- **Given** A has 3 new models and 1 window gone ([N8](#n8-follow-each-providers-changes-use-time)),
- **when** a person looks at A,
- **then** A shows "3 new models · 1 window gone". When the settings editor ([O2](#o2-settings-editor-for-humans)) is chosen, each item leads to the place where it is handled.

#### O1.7 What the view may change

- **Given** a person is looking at the view,
- **when** they act on it,
- **then** they may choose the main provider, and, when the reserve block ([O5](#o5-reserve)) is chosen, release or hold a provider's reserve, as [D3](#d3-who-may-spend-beyond-the-plan) allows. Nothing else changes from the view. A reset marked elsewhere ([O6](#o6-reset-available)) shows in the view, with the provider it is for.

### O2. Settings editor for humans

#### O2.1 A mistake is refused, naming it

- **Given** a person sets an agent's role to one that does not exist,
- **when** they save,
- **then** nothing is saved, and the refusal names the setting that is wrong and why. The same holds for removing a role an agent still plays, listing a role twice, an agent naming a provider or tool that does not exist, and a share outside 0% to 100%.

#### O2.2 A key is set, never shown again

- **Given** provider A is read with a key,
- **when** a person sets A's key in the editor,
- **then** from then on the editor shows only whether the key is set and where it is kept, never its value. Removing it asks for a confirmation first.
- **And** when the same key could come from more than one place, the editor says which one is in use. A blank or malformed key counts as not set. When the place a key is kept cannot be read, the key shows as unknown, not as not set.

#### O2.3 Sign-in status per provider

- **Given** A's login is missing on this computer,
- **when** a person opens the editor,
- **then** A shows a warning that says what is missing and the one step that fixes it.

#### O2.4 See the order before saving

- **Given** a person changed which agents play "coding-medium", without saving,
- **when** they ask to see the order for "coding-medium",
- **then** they see the order routing would give now with those changes, each agent's room and the window that limits it, or why it is skipped. Nothing is saved.

#### O2.5 Someone else saved first

- **Given** a person opened the editor at 10:00, and an agent changed the settings at 10:05,
- **when** the person saves at 10:10,
- **then** the save is refused because the settings changed, and the person can load the new ones and make their change again ([C2](#constraints)).

### O3. Change history

#### O3.1 Who, why and what

- **Given** an agent lowers provider A's short-window limit from 95% to 90% and says why,
- **when** the change is saved,
- **then** the history keeps who made it, the reason, a short description of what changed, and the settings as they were before.
- **And** a change that does not say who makes it and why is refused. A change that would change nothing keeps no new version.

#### O3.2 Going back

- **Given** the history has changes 1 to 12,
- **when** someone goes back to before change 10,
- **then** the settings are as they were before change 10, and going back is itself a new change, so it can be undone too.

#### O3.3 Going back never spends beyond the plan

- **Given** paid overage ([O9](#o9-paid-overage)) was turned off after change 10, and a reset was marked ([O6](#o6-reset-available)) after change 11,
- **when** someone goes back to before change 10,
- **then** paid overage stays off and the reset stays marked: going back never changes what [D3](#d3-who-may-spend-beyond-the-plan) protects.
- **Why:** an undo meant for an agent's settings must not turn on spending nobody chose again.
- **And** when the current settings cannot be read, going back is refused, because what it must keep cannot be known; the refusal says how to recover.

#### O3.4 How much is kept

- **Given** there have been 80 changes,
- **when** someone looks at the history,
- **then** at least the last 50 are there.

### O4. Settings shared across computers

#### O4.1 What is shared and what stays

- **Given** a person chooses a shared place, such as a folder a sync service keeps the same on every computer,
- **when** the change is made,
- **then** the settings and their history move there. The readings, the credentials, the reports of used-up windows and a released reserve stay on each computer. Choosing the same place again changes nothing.

#### O4.2 The place already has settings

- **Given** another computer chose the same place first,
- **when** this computer chooses it,
- **then** the person is asked whether to use the settings already there or replace them with this computer's. Replaced settings stay in the place's history.

#### O4.3 The shared settings cannot be used

- **Given** the shared settings cannot be reached, are damaged, or were written by a newer version of the software,
- **when** an agent asks who should do work,
- **then** routing uses the copy this computer kept at its last good read, the answer says so and why, and any change is refused until the shared settings can be used again.
- **Why:** a computer never stops routing because the shared place is offline, and never overwrites settings it cannot read.
- **And** a computer that has no copy yet refuses to route and says why, rather than falling back to settings nobody chose. When the record of which place was chosen is itself damaged, the computer uses its own settings and says so.

#### O4.4 Copies left by a sync service

- **Given** the sync service left a conflicting copy next to the shared settings,
- **when** the settings are read,
- **then** only the shared settings themselves are used, and the copy is pointed out so the person can deal with it.

#### O4.5 Back to this computer

- **Given** this computer uses the shared settings,
- **when** the person brings them back to this computer,
- **then** this computer keeps the settings as the shared ones are at that moment, and the shared place is left as it is.

### O5. Reserve

#### O5.1 The reserve is never planned

- **Given** provider A has a 20% reserve, and A's weekly window is 80% spent with 3 of its 7 days left,
- **when** routing considers A's agents,
- **then** they are skipped, and the reason names the weekly window: what is left is the reserve. The reserve applies to long windows only; short windows keep their limit ([N4.2](#n42-a-short-window-nearly-full-takes-no-new-work)).

#### O5.2 A reserve does not lower a provider's rank

- **Given** A has a 20% reserve and its weekly window is 40% spent, B has no reserve and its weekly window is 50% spent, and both windows are halfway through,
- **when** routing ranks them,
- **then** both are exactly on pace, and neither ranks below the other because of A's reserve.
- **Why:** pace is measured against what may be planned. With the reserve set aside, A may plan 80%, and halfway through it has spent half of that.

#### O5.3 Releasing the reserve

- **Given** A has a 20% reserve, its weekly window resets Thursday at 02:00 and its monthly window resets on the 1st, and on Tuesday the reserve is released,
- **when** routing considers A until Thursday at 02:00,
- **then** A's long windows may be planned to 100%, A ranks by its room like any other, and its short windows keep their limit. At Thursday 02:00, the earliest of those resets still ahead, the reserve holds again by itself, with no reading needed.
- **And** the release keeps who made it and when. Releasing again replaces the earlier release, and holding the reserve ends a release at once. When what was released cannot be read, nothing counts as released.

#### O5.4 Nothing to release against

- **Given** none of A's long windows has a known reset,
- **when** someone tries to release A's reserve,
- **then** it is refused, and the reason says to read A first.

#### O5.5 Only whom the user chose

- **Given** the user answered [D3](#d3-who-may-spend-beyond-the-plan) with "only a person" for releasing the reserve,
- **when** an agent tries to release A's reserve,
- **then** it is refused, and the reason says only a person may. The same holds for marking a reset ([O6](#o6-reset-available)) and paid overage ([O9](#o9-paid-overage)), each by its own answer.

### O6. Reset available

#### O6.1 The marked provider goes first

- **Given** A is marked as having a reset to use; A's agent has less room than B's; A's 5-hour window is 97% spent with a 95% limit, and A has a 20% reserve,
- **when** an agent asks who should do work,
- **then** A's agent comes first, B's follows as the fallback, and neither A's reserve nor its short-window limit holds back A. A window at 100% still counts as spent, and every other reason to skip still holds: A turned off, an unknown reading, a window reported used up, an exclusion.
- **Why:** the reset will give A a fresh allowance anyway, so whatever A has left is worth spending now.

#### O6.2 One at a time

- **Given** A is marked,
- **when** B is marked,
- **then** A no longer is.
- **And** marking A again while it is marked changes nothing. When the change history ([O3](#o3-change-history)) is chosen, marking, clearing and the mark ending by itself each keep an entry, with the software itself as the author of the last.

#### O6.3 The mark ends by itself

- **Given** A was marked, and a live reading since then showed its most spent window at 70%,
- **when** a later live reading, after the reset, shows that window at 3%,
- **then** the mark ends by itself. It ends at the first live reading at 5% or less after a reading above 10%; a mark on a provider that never goes above 10% stays until someone clears it.
- **And** A's most spent window decides, so one window back at 0% while another is not means the reset has not been used yet. Only live readings of A count: old, failed or unknown readings, and other providers' readings, change nothing.

### O7. Role escalation

#### O7.1 The next role up fills the gap

- **Given** "coding-light" escalates to "coding-medium", and an agent asks for two candidates for "coding-light", which has only one agent with room,
- **when** routing answers,
- **then** the "coding-light" agent comes first, the best "coding-medium" agent follows and says it came from "coding-medium", and the answer lists the roles it asked. The asked role's agents come first even when an escalated agent has far more room, and a role that already has enough agents with room never escalates.

#### O7.2 Never down, never in a loop

- **Given** a person sets "coding-medium" to escalate to "coding-light", where "coding-light" already escalates to "coding-medium",
- **when** they save,
- **then** the change is refused because the chain would loop. A role with no next role up never escalates.

#### O7.3 An agent is listed once

- **Given** an agent plays both "coding-light" and "coding-medium" and was skipped for "coding-light",
- **when** routing escalates to "coding-medium",
- **then** that agent is not listed a second time.

#### O7.4 A role a chain names stays

- **Given** "coding-light" escalates to "coding-medium",
- **when** someone removes "coding-medium",
- **then** it is refused until the chain no longer names it.

### O8. Turn a provider off

#### O8.1 Off means left alone

- **Given** provider A is turned off,
- **when** anyone asks for usage, a fresh reading or a model list,
- **then** A is never asked, routing never picks A's agents, and A's last reading is shown as off. A's news ([N8](#n8-follow-each-providers-changes-use-time)) is not counted, and the human view ([O1](#o1-human-view)) leaves A out.

#### O8.2 On again, as it was

- **Given** A was off for a week, with its windows, agents and roles kept,
- **when** A is turned on again,
- **then** every one of them is back as it was.

### O9. Paid overage

#### O9.1 Turning it on

- **Given** provider A's plan lets the user pay beyond the allowance,
- **when** whom the user chose in [D3](#d3-who-may-spend-beyond-the-plan) turns paid overage on for A,
- **then** it asks for a confirmation that names A before it takes effect.

#### O9.2 Past 100%, as a safety net only

- **Given** the user answered [D5](#d5-what-paid-overage-allows) with "a safety net only", paid overage is on for A, and A's weekly window is 100% spent,
- **when** routing considers A's agents,
- **then** they are skipped, and the reason names the weekly window, as without overage.

#### O9.3 Past 100%, new work too

- **Given** the user answered [D5](#d5-what-paid-overage-allows) with "new work too", paid overage is on for A, A's weekly window is 100% spent, and B's agent has room,
- **when** an agent asks who should do work that both can play,
- **then** B's agent comes first and A's agent follows; A's agent is not skipped as spent, and the answer says it runs on paid overage.

### O10. Routing log

#### O10.1 Every answer is recorded

- **Given** the routing log is chosen,
- **when** an agent asks who should do work for "review", leaving out provider B,
- **then** the log keeps when it was asked, the role, what was left out, the first candidates with their room and the window that limits each, the agents skipped with their reasons, and any reset mark or escalation. It never keeps what to give the tool ([N5](#n5-answer-the-agent-use-time)), so it cannot hold a credential.

#### O10.2 A preview leaves no trace

- **Given** a person looks at the order for a role before saving ([O2.4](#o24-see-the-order-before-saving)),
- **when** the order is shown,
- **then** nothing is added to the log.

#### O10.3 How long it is kept

- **Given** the log has entries from 100 days ago,
- **when** a new entry is added,
- **then** the entries older than 90 days are dropped.

### O11. Providers added after the build

A build made to measure reads only the providers chosen at build time ([D1](#d1-providers)). This block lets the user add or remove a provider later. How a provider is described (a definition, a script, a plugin) is the builder's choice; what must hold is below. Turning a provider off without forgetting it is [O8](#o8-turn-a-provider-off), not this.

#### O11.1 Add a provider without a rebuild

- **Given** the software was built for providers A and B, and the user adds a description of provider E: how to read its usage, where its credential is kept, and which kind of way it is,
- **when** the user approves it ([O11.2](#o112-nothing-runs-before-the-user-approves)),
- **then** E is read and routed like A and B, with no rebuild, and E passes the same core cases they do: a failed read keeps the last good one ([N2.5](#n25-a-failed-read-keeps-the-last-good-one)), a reason is shown when E cannot be read ([N7](#n7-say-when-a-provider-cannot-be-read-use-time)), its changes are followed ([N8](#n8-follow-each-providers-changes-use-time)).

#### O11.2 Nothing runs before the user approves

- **Given** the user adds a description of provider E that starts a program on the machine, or reads E in an undocumented way,
- **when** it is added,
- **then** the user is shown the kind of way it is ([D1](#d1-providers)) and what it will run, and nothing of it runs until the user approves. A way that spends E's allowance is shown with its cost, as in [B7](#b7-a-way-to-read-that-spends-allowance). An approved description that changes asks for approval again.
- **Why:** a description someone else wrote runs with the user's rights and next to the user's credentials.

#### O11.3 A credential is named, never held

- **Given** a description of provider E,
- **when** it is added,
- **then** it names where E's credential is kept and never holds the credential itself. A description that holds one is refused, without showing it ([C1](#constraints)).

#### O11.4 A broken description stops only itself

- **Given** the description of provider E cannot be loaded, or reading E with it fails,
- **when** anyone asks for usage or who should do work,
- **then** A and B are read and routed as usual ([C3](#constraints)), and E shows why it cannot be read.

#### O11.5 Remove a provider

- **Given** agents X and Y and the role "review" use provider E,
- **when** the user removes E,
- **then** E is no longer read or routed, and the user is told which agents and roles used E. X and Y are skipped with the reason that E was removed, until the user changes or removes them; nothing is dropped without telling the user.

#### O11.6 The same rules as any other provider

- **Given** provider E was added after the build,
- **when** it is read,
- **then** every constraint holds for it as for A and B: its credential is never shown ([C1](#constraints)), and reading it leaves the user's things alone ([C5](#constraints)).
