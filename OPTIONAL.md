# Optional blocks

Part of [`SPECIFICATION.md`](SPECIFICATION.md), version 1.0, and binding for the blocks your user chose in [D5](SPECIFICATION.md#d5-optional-blocks). Read only the blocks that were chosen, with D6 and D7 when O4 or O7 is among them. A block's cases are reference behavior, adaptable like the core's, while the goals and constraints hold. A block adds behavior and changes no core case, except where it says **Changes the core**.

Defaults of the blocks, which the user may change like the core's: the change history keeps at least the last 50 changes ([O3.4](#o34-how-much-is-kept)); routing log entries are kept for 90 days ([O8.2](#o82-how-long-it-is-kept)).

| Block | What it adds | Needs |
|---|---|---|
| [O1. Human view](#o1-human-view) | A person sees each provider's windows against their pace, and what is old or cannot be read | |
| [O2. Settings editor for humans](#o2-settings-editor-for-humans) | A person changes the settings and sets provider keys | |
| [O3. Change history](#o3-change-history) | Every change keeps who, why and the version before; any version can be brought back | |
| [O4. Reserve](#o4-reserve) | A share of each long window that routing never plans, and releasing it until the next reset | |
| [O5. Role escalation](#o5-role-escalation) | When a role has no room, routing asks the next role in a chain the user sets | |
| [O6. Turn a provider off](#o6-turn-a-provider-off) | A provider is left out of everything without forgetting how it was set up | |
| [O7. Paid overage](#o7-paid-overage) | A provider whose plan bills usage past its allowance may be relied on past 100% | |
| [O8. Routing log](#o8-routing-log) | A record of what routing answered and why | |
| [O9. Provider news](#o9-provider-news) | New models and new windows are announced until the user deals with them | |

## When several blocks change routing

Every reason to skip, in the core and in the chosen blocks, applies first, except a window at 100% of a provider whose paid overage is on when D7 is "new work too". Then the answer lists, in this order: the asked role's agents with room, in rank order, with the reserve set aside ([O4](#o4-reserve)); then agents with room from escalated roles ([O5](#o5-role-escalation)); then agents that run on paid overage ([O7](#o7-paid-overage)). It stops at the number asked.

## Spending beyond the plan

Releasing a reserve (O4) and paid overage (O7) let work spend more than the plan allows. Each can be turned on only by whom the user chose in D6.

How the build tells a person from an agent is settled with the user at D6 and recorded with the answer: for example, a confirmation that only the user can give. A caller that cannot show it is a person is treated as an agent.

### D6. Who may spend beyond the plan

- **Asked only when** O4 or O7 is chosen, for each of them.
- **Question:** who may turn it on: only you, or also an agent? Each gets its own answer.
- **Options:** *only a person*: an agent that tries is refused and told why. *A person or an agent*: either may, and the change records which.
- **Recommendation:** only a person for paid overage, which costs money. For releasing the reserve, either is reasonable: it only spends what the user set aside, until the next reset.

### D7. What paid overage allows

- **Asked only when** O7 is chosen.
- **Question:** when paid overage is on for a provider and one of its windows is at 100%, may new work still go there?
- **Options:** *a safety net only*: routing plans as if the allowance ended at 100%, and overage only means work already running is not cut off by the provider. *New work too*: that provider's agents may get new work past 100%, after every agent with room.
- **Recommendation:** a safety net only. New work past 100% is paid for, and an agent would choose it without the user seeing the bill.

## O1. Human view

#### O1.1 Each window against its pace

- **Given** provider A's weekly window is 60% spent, and 3.5 of its 7 days have run,
- **when** a person looks at A,
- **then** they see the window 60% spent next to a mark at 50%, where an even pace would stand now.

#### O1.2 Looking never reads a provider

- **Given** the view is open and refreshes what it shows every few minutes,
- **when** it refreshes,
- **then** it shows what is known and starts no read. A person may ask for a fresh reading ([U1.5](SPECIFICATION.md#u15-a-fresh-reading-on-demand)).
- **Why:** a view that is always open would otherwise spend the providers' rate limits on its own.

#### O1.3 Old and unknown are visible

- **Given** A's reading is 40 minutes old and B cannot be read because its login is out of date,
- **when** a person looks,
- **then** A shows its age, and B shows why it cannot be read ([U1.7](SPECIFICATION.md#u17-when-a-read-fails)).

#### O1.4 The view changes no settings

- **Given** a person is looking at the view,
- **when** they act on it,
- **then** no setting changes from the view, except releasing or holding a reserve ([O4](#o4-reserve)) when that block is chosen and D6 allows.

## O2. Settings editor for humans

#### O2.1 A mistake is refused, naming it

- **Given** a person makes one of the mistakes [U2.5](SPECIFICATION.md#u25-settings-with-a-mistake) lists,
- **when** they save,
- **then** nothing is saved, and the refusal names the setting that is wrong and why.

#### O2.2 A key is set, never shown again

- **Given** provider A is read with a key,
- **when** a person sets A's key in the editor,
- **then** from then on the editor shows only whether the key is set and where it is kept, never its value. Removing it asks for a confirmation first.
- **And** when the key could come from more than one place, the editor says which is in use; a blank key counts as not set; and when the place a key is kept cannot be read, the key shows as unknown, not as not set.

#### O2.3 Sign-in status per provider

- **Given** A's login is missing on this computer,
- **when** a person opens the editor,
- **then** A shows a warning that says what is missing and how to fix it.

#### O2.4 See the order before saving

- **Given** a person changed which agents play "coding-medium", without saving,
- **when** they ask to see the order for "coding-medium",
- **then** they see the order routing would give now with those changes, each agent's score and the window that limits it, or why it is skipped. Nothing is saved, and nothing is added to a routing log ([O8](#o8-routing-log)).

## O3. Change history

**Changes the core:** a change that does not say who makes it and why is refused ([O3.1](#o31-who-why-and-what)).

#### O3.1 Who, why and what

- **Given** a caller lowers provider A's short-window limit from 95% to 90% and says why,
- **when** the change is saved,
- **then** the history keeps who made it, the reason, a short description of what changed, and the settings as they were before.
- **And** a change that does not say who makes it and why is refused; an editor may give the reason for the person it acts for. A change that would change nothing keeps no new version.

#### O3.2 Going back

- **Given** the history has changes 1 to 12,
- **when** someone goes back to before change 10,
- **then** the settings are as they were before change 10, and going back is itself a new change, so it can be undone too.

#### O3.3 Going back never spends beyond the plan

- **Given** paid overage ([O7](#o7-paid-overage)) is chosen, and was turned off after change 10,
- **when** someone goes back to before change 10,
- **then** paid overage stays off: going back never turns on what D6 protects.
- **Why:** an undo meant for an agent's settings must not turn on spending nobody chose again.
- **And** when the current settings cannot be read, going back is refused, because what it must keep cannot be known; the refusal says how to recover.

#### O3.4 How much is kept

- **Given** there have been 80 changes,
- **when** someone looks at the history,
- **then** at least the last 50 are there.

## O4. Reserve

**Changes the core:** usable in [the rank](SPECIFICATION.md#the-rank) becomes 100% minus the reserve.

#### O4.1 The reserve is never planned

- **Given** provider A has a 20% reserve, and A's weekly window is 80% spent with 3 of its 7 days left,
- **when** routing considers A's agents,
- **then** they are skipped, and the reason names the weekly window: what is left is the reserve. The reserve applies to long windows only; short windows keep their limit. With a reserve of 100%, every long window of A is skipped as spent.

#### O4.2 A reserve does not lower a provider's rank

- **Given** A has a 20% reserve and its weekly window is 40% spent, B has no reserve and its weekly window is 50% spent, and both windows are halfway through,
- **when** routing ranks them,
- **then** both score exactly 1, and neither ranks below the other because of A's reserve.
- **Why:** pace is measured against what may be planned. With the reserve set aside, A may plan 80%, and halfway through it has spent half of that.

#### O4.3 Releasing the reserve

- **Given** A has a 20% reserve, its weekly window resets Thursday at 02:00 and its monthly window on the 1st, and on Tuesday the reserve is released,
- **when** routing considers A until Thursday at 02:00,
- **then** A's long windows may be planned to 100%, A ranks by its score like any other, and its short windows keep their limit. At Thursday 02:00, the earliest of those resets still ahead, the reserve holds again by itself, with no reading needed.
- **And** the release keeps who made it and when. Releasing again replaces the earlier release, and holding the reserve ends a release at once. When what was released cannot be read, nothing counts as released.

#### O4.4 Nothing to release against

- **Given** none of A's long windows has a known reset,
- **when** someone tries to release A's reserve,
- **then** it is refused, and the reason says to read A first.

#### O4.5 Only whom the user chose

- **Given** the user answered D6 with "only a person" for releasing the reserve,
- **when** an agent tries to release A's reserve,
- **then** it is refused, and the reason says only a person may.

## O5. Role escalation

**Changes the core:** when a role has fewer agents with room than asked, the answer is filled from the next role in the chain.

#### O5.1 The next role fills the gap

- **Given** "coding-light" escalates to "coding-medium", and a caller asks for two agents for "coding-light", which has only one agent with room,
- **when** routing answers,
- **then** the "coding-light" agent comes first, the best "coding-medium" agent follows and says it came from "coding-medium", and the answer lists the roles it asked. The asked role's agents come first even when an escalated agent has a higher score, and a role that already has enough agents with room never escalates. When the next role also falls short, routing goes on down the chain until the answer is full or the chain ends. Exclusions and "from different providers" apply across the whole answer.

#### O5.2 No loops

- **Given** a person sets "coding-medium" to escalate to "coding-light", where "coding-light" already escalates to "coding-medium",
- **when** they save,
- **then** the change is refused because the chain would loop. A role with no next role never escalates.

#### O5.3 An agent is listed once

- **Given** an agent plays both "coding-light" and "coding-medium" and was skipped for "coding-light",
- **when** routing escalates to "coding-medium",
- **then** that agent is not listed a second time.

#### O5.4 A role a chain names stays

- **Given** "coding-light" escalates to "coding-medium",
- **when** someone removes "coding-medium",
- **then** it is refused until the chain no longer names it.

## O6. Turn a provider off

**Changes the core:** a provider turned off is skipped, a reason the core does not have.

#### O6.1 Off means left alone

- **Given** provider A is turned off,
- **when** anyone asks for usage, a fresh reading or a model list,
- **then** A is never read, and routing never picks A's agents. Asked about directly, A's last reading is shown and marked off. When chosen, the human view ([O1](#o1-human-view)) leaves A out, and A's news ([O9](#o9-provider-news)) is not announced.

#### O6.2 On again, as it was

- **Given** A was off for a week, with its windows, agents and roles kept,
- **when** A is turned on again,
- **then** every one of them is back as it was, and A is read the usual way before routing uses it.

## O7. Paid overage

Paid overage means A's plan bills usage past its allowance, the provider has that billing on, and the user lets routing rely on it. What it allows is D7.

**Changes the core**, only when D7 is "new work too": a provider's agents with a spent window may be listed after every agent with room.

#### O7.1 Turning it on

- **Given** provider A's plan bills usage past its allowance, and D6 allows the caller to turn paid overage on,
- **when** it turns paid overage on for A,
- **then** the same caller confirms it, with a confirmation that names A, before it takes effect, and the change records who turned it on and confirmed it. A caller D6 does not allow is refused, with the reason.

#### O7.2 Past 100%, as a safety net only

- **Given** D7 is "a safety net only", paid overage is on for A, and A's weekly window is 100% spent,
- **when** routing considers A's agents,
- **then** they are skipped, and the reason names the weekly window, as without overage.

#### O7.3 Past 100%, new work too

- **Given** D7 is "new work too", paid overage is on for A, A's weekly window is 100% spent, and B's agent has room,
- **when** a caller asks for two agents that both can play,
- **then** B's agent comes first and A's second; A's agent is not skipped as spent, and the answer says it runs on paid overage.
- **And** overage lifts only the skip for a window at 100%. A short window at its limit below 100%, an account out of credits, and every other reason to skip still hold.

## O8. Routing log

#### O8.1 Every answer is recorded

- **Given** the routing log is chosen,
- **when** a caller asks who should do work for "review", leaving out provider B,
- **then** the log keeps when it was asked, the role, what was left out, the agents in the answer with their score and the window that limits each, the agents skipped with their reasons, and any escalation. It never keeps what to give the tool ([U4](SPECIFICATION.md#u4-answer-the-agent)). A refused request ([U2.3](SPECIFICATION.md#u23-an-unknown-role-is-refused)) keeps no entry.

#### O8.2 How long it is kept

- **Given** the log has entries from 100 days ago,
- **when** a new entry is added,
- **then** the entries older than 90 days are dropped.

## O9. Provider news

**Announced** means shown where the user's workflow ([D1](SPECIFICATION.md#d1-your-agent-workflow)) shows news, or in the human view when chosen, or else kept for whoever asks, until the user deals with it: makes an agent with a new model or dismisses it, or acknowledges a new window.

#### O9.1 The first look only records

- **Given** A's model list has never been read,
- **when** it is read for the first time,
- **then** every model in it is recorded as known, and none is announced as new.

#### O9.2 A new model

- **Given** A's model list was read yesterday, and today it has a model nobody has seen before, that no agent uses and that the user has not dismissed,
- **when** the list is read,
- **then** the model is announced as new until the user makes an agent with it or dismisses it.
- **And** a model announced as new that leaves A's list and comes back is announced again.

#### O9.3 A new window

- **Given** A's good reads have always shown a 5-hour and a weekly window, and today's also shows a "monthly" window,
- **when** the read arrives,
- **then** "monthly" is announced as a new window until the user acknowledges it.
