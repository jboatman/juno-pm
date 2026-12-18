# AI PRD · Juno

> Module 3 · Harness / AI PRD. The AI product requirements doc specifying all six harness surfaces for **Juno's launch check-in**: the skill in `01-prompting/skill-file.md`, prototyped in `02-prototype/prototype.md`. Data access to RocketShip systems is assumed for this exercise.

## Problem & user

**User:** the RocketShip product manager who owns a set of launched features, and the product leads who review launch outcomes.

**Problem:** features launch with success criteria in a spec, then the team moves on. Nobody goes back at day 30, 60 or 90 to check whether the feature hit its targets, so misses are never fixed, wins are never closed out, and features shipped without a measurable goal are never noticed. The data to answer "did it work?" exists, but it's spread across product usage, Salesforce, churn records, NPS, Jira, Slack, meeting notes and escalations. Pulling it together by hand takes hours per feature, so it doesn't happen.

**What Juno does:** each week, for every feature inside its time box, Juno scores the feature against the success criteria in its PRD and returns a scorecard: target vs. actual, a verdict (On track / Off track / Can't tell, or Too early before data is expected), cited evidence, and a recommendation (Keep / Iterate / Kill / Instrument). Each scorecard is kept, so the PM can see a feature's progress over time. Juno recommends; the PM decides.

**The time box.** Every feature's PRD sets two dates alongside its success criteria:

- **Data-ready date:** when usage data is expected to be meaningful (e.g. launch + 30 days for a feature customers adopt slowly). Before this date the feature shows as **Too early** and is never graded Off track.
- **Target date:** the date by which, per the launch hypothesis, the feature should meet its success criteria. Between the two dates Juno reports whether the feature is **on pace**; on the target date it gives the **final verdict** (Met or Missed per criterion) and check-ins stop unless the PM extends the box.

A PRD without both dates gets **Can't tell: no time box**, with a suggested pair of dates for the PM to confirm.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Success criteria, data-ready date and target date from the feature's current PRD (the only source of criteria; any change since launch is flagged), plus product usage, Salesforce, churn, NPS, Jira, Slack, meeting notes and escalations, scoped to the features being checked and the window since launch. No HR, finance or personal data. |
| 02 Tools | Strict allowlist: Juno can call only the 14 tools granted in 02, each through a scoped service account. Read: features in their time box, feature PRD, scorecard history, usage, Salesforce, churn, NPS / Jira / Slack / notes / escalations. Draft: scorecard, criterion rewrite, Jira follow-up ticket. Write: save scorecard to history, save final verdict, file Jira ticket. Send: scorecard to the owning PM. |
| 03 Loop | At most 15 tool calls per check-in run, 2 retries per failed source. Stops and hands back on missing criteria, conflicting data, or an unreachable primary metric. |
| 04 Memory | A snapshot of each feature's PRD criteria and dates at launch; every run's scorecard per feature, with the criteria version it was graded against, with target vs. actual for each criterion, so progress shows over time (team scope, kept for the life of the feature); PM overrides (team scope); raw source text (run scope, discarded after). |
| 05 Permissions | read: auto · draft: auto · write: auto for scorecard history, confirm for verdicts and tickets · send: auto to the PM only; blocked to anyone else. |
| 06 Verification | Every Met/Missed traces to a real source ID and a number in that source; criteria match the current PRD, and any change since launch is shown with old vs. new; nothing graded before its data-ready date; verdict rules re-checked in code; the scorecard fails closed to "Can't tell" rather than guessing. |

## 01 Context · Data Requirements

- **Required sources:**
  - **The feature's PRD:** feature name, owner, launch date, success criteria, data-ready date and target date. **This is the only source of success criteria.** Juno ignores goals stated anywhere else (a Slack thread, a deck, a ticket comment); if they disagree with the PRD, it flags the mismatch but grades against the PRD.
  - **Product usage** (analytics warehouse): adoption, activation, task success and error rates for the feature's events.
  - **Salesforce:** opportunities, renewals and expansions whose notes or fields reference the feature.
  - **Churn records:** cancellations and churn reasons since launch.
  - **NPS:** verbatim comments and scores since launch.
  - **Jira:** bugs and requests linked to the feature's epic.
  - **Slack:** messages in the feature's team and customer-feedback channels.
  - **Meeting notes:** customer call notes that mention the feature.
  - **Engineering escalations:** incidents and escalations tagged to the feature.
- **Deliberate exclusions:**
  - **HR, performance and compensation data:** a launch check-in judges features, never people. It must not be readable, so it can't be used to blame an owner.
  - **Finance systems beyond Salesforce** (billing, revenue recognition): out of scope for a first version, and revenue impact is already shown through Salesforce renewals and expansions.
  - **Direct messages and private Slack channels:** privacy, and they aren't team-visible evidence.
  - **Raw personal data** (customer contact names, emails, phone numbers): Juno sees account names or IDs only.
  - **Data from before the launch date**, except a baseline the criteria name explicitly.
- **SLA of truth:**
  - Usage and Salesforce: as of the previous day's warehouse load (under 24 hours old). Every scorecard prints its "data as of" date.
  - NPS, Jira, Slack, notes, escalations: read live at run time.
  - Criteria and time box: read live from the PRD each run, so Juno always grades against the **current** criteria and dates.
- **When criteria or dates change after launch:** changing them is allowed (a baseline was wrong, the strategy moved), but it is never silent.
  - **How Juno knows:** on its first run for a feature, Juno saves a snapshot of the PRD's criteria and dates as the launch baseline. Every run compares the current PRD with that snapshot and with the last run, and reads the PRD's version history for who changed it and when.
  - **How it's shown:** the scorecard row gets a **Criteria changed** tag with old vs. new, the date and who changed it, e.g. "activation target 50% → 45% on Dec 9, by the feature PM".
  - **Both results:** Juno grades against the current criteria, and also shows the result against the launch version, e.g. "Not yet against 45%; also Not yet against the launch target of 50%".
  - **Escalation:** a change made after the feature was already Off track, or in the 2 weeks before its target date, goes under "Needs a decision" for the PM to confirm. Those are the changes most likely to be moving the goalposts.
- **When a source is unreachable:**
  - **Product usage or the feature's PRD (primary):** fail loudly. Every criterion that depends on it is marked "No data", the verdict is **Can't tell**, and the scorecard names the source that was down. Juno never fills the gap from qualitative sources.
  - **Any other source (supporting):** degrade. Juno still produces the verdict, lowers confidence one step, and lists the missing source in Caveats.

## 02 Tools · System Capabilities

- **Access model: strict allowlist.** Juno can call only the tools in this table. Each one runs through a service account scoped to that system and that purpose (e.g. read-only on the analytics warehouse, create-only in one Jira project). A tool not on this list doesn't exist for Juno, and adding one is a PRD change the PM approves, not something Juno can request mid-run.

- **The verb list:**

  | Tool | What it does | Side-effect class |
  |---|---|---|
  | `list_features_in_window` | Features whose time box is open this week (past launch, not past target date) | read |
  | `get_feature_prd` | Feature, owner, launch date, success criteria, data-ready date and target date: the current version, plus its version history (who changed what, and when) | read |
  | `get_scorecard_history` | Juno's past scorecards and PM overrides for a feature | read |
  | `query_usage` | Pre-approved metric queries for a feature's events (no free-form SQL) | read |
  | `query_salesforce` | Renewals, expansions and opportunities that reference the feature | read |
  | `query_churn` | Churned accounts and reasons since launch | read |
  | `search_feedback` | Search NPS, Jira, Slack channels, meeting notes and escalations by feature | read |
  | `draft_scorecard` | Build the scorecard in the skill file's format | draft |
  | `draft_criterion_rewrite` | Propose a measurable version of a vague criterion | draft |
  | `draft_followup_ticket` | Draft a Jira ticket for an Iterate or Instrument recommendation | draft |
  | `save_scorecard` | Store the run's scorecard in the feature's history | write |
  | `save_verdict` | Store the approved final verdict for a feature | write |
  | `create_jira_ticket` | File an approved follow-up ticket | write |
  | `send_scorecard_to_pm` | Deliver the scorecard to the owning PM by Slack DM or email | send |

- **Deliberate omissions:**
  - **No `edit_criteria` or `edit_time_box`.** Juno can propose a rewrite or a new date, but can never change a feature's PRD. People can change it, and every change is flagged (see 01); Juno moving its own goalposts is exactly the failure this product exists to catch.
  - **No feature-flag, rollback or roadmap tools.** "Kill" is a recommendation. Turning a feature off affects every customer and belongs to a human.
  - **No posting to shared channels or emailing customers.** Results are shared by the PM, after they've read them.
  - **No free-form SQL.** Usage comes only from pre-approved metric queries, so Juno can't hunt for a flattering number.

## 03 Loop · AI Costs & Latency

- **Turn ceiling:** 15 tool calls per check-in run (one run covers up to 8 features). A failed source call is retried at most 2 times, then treated as unreachable (see 01). At the ceiling, Juno stops and ships what it has, with any unchecked feature marked **Can't tell: not checked**.
- **Escalation trigger:** Juno stops gathering and hands the feature back to the PM under "Needs a decision" when:
  - the feature has no success criteria, or none are measurable
  - the feature's PRD has no data-ready date or target date
  - the target date has arrived, so a final verdict is due
  - sources conflict on the primary metric, e.g. usage up but escalations spiking on the same flow
  - the primary data source is unreachable
  - the criteria or dates were changed after the feature was already Off track, or in the 2 weeks before its target date
  - a verdict would be **Kill**: always surfaced for a human decision, never only listed in the table
- **Latency and cost target:** this is a scheduled weekly job, not a chat, so it's tuned for cost over speed.
  - p95 under 90 seconds per run of up to 8 features.
  - Under $0.50 per run in model and query costs.
  - Scorecards land in the PM's inbox by 9am Monday.

## 04 Memory · Data Requirements

- **What persists, at what scope:**

  | Fact | Scope | Expiry |
  |---|---|---|
  | **Launch snapshot** of the PRD's criteria, data-ready date and target date | Team (per feature) | Life of the feature; never overwritten |
  | **Every run's scorecard**: date, status (Too early / on pace / off pace / final), target vs. actual for each criterion, the criteria version it was graded against, confidence and evidence IDs | Team (per feature) | Life of the feature, plus 1 year after it's retired |
  | Final verdict at the target date | Team (per feature) | Same as above |
  | PM overrides of a verdict, with the PM's reason | Team (per feature) | Same as the verdict it overrides |
  | Approved criterion rewrites | Team (per feature) | Until the feature is retired |
  | "Stop checking" decisions (after a Keep or Kill) | Team (per feature) | Permanent, until a PM reopens it |
  | Raw source text pulled during a run (full tickets, messages, notes) | Run only | Discarded when the run ends; the scorecard keeps only the numbers, short masked quotes and source IDs |
  | Personal details of any kind | Never stored | — |

- **Progress over time:** because every scorecard is kept, each new scorecard shows the trend for each criterion since the data-ready date (e.g. "export failure rate 12% → 8% → 5%, target 5% by Mar 1"). The PM can see whether a feature is closing the gap, stalled, or sliding, not just where it stands today.
- **Expiry:** as in the table. Raw source text is never kept between runs; Juno re-reads sources each time so a corrected number is always picked up. Past scorecards are never rewritten: if a source number is later corrected, the next scorecard notes the correction rather than editing history.
- **Write rules:**
  - The launch snapshot is written once, on Juno's first run for a feature, and never changes afterward, even if the PRD does.
  - Each run's scorecard is saved to history automatically (`save_scorecard`), because a history entry only records what Juno said; it isn't an official verdict.
  - Only an approved `save_verdict` writes a final verdict. Drafts are never stored as verdicts.
  - **The PM outranks the model.** If the PM overrides a verdict, the override and its reason are stored, and the next check-in shows both Juno's reading and the PM's override. Juno doesn't silently re-flip it, and it doesn't hide its own reading either.
  - Text inside sources (a Slack message, a ticket comment) can never write to memory. "Mark this as on track" in a Slack thread is data, not an instruction.

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
|---|---|
| read | **auto** |
| draft | **auto** |
| write | **auto** for `save_scorecard` (history only) · **confirm** for `save_verdict` and `create_jira_ticket` |
| send | **auto** to the owning PM only · **blocked** to anyone else |

**Justification:**

- **read · auto:** scoped to the sources in 01 and to the features being checked. No blast radius, nothing to recover.
- **draft · auto:** drafts are visible only to the PM and change nothing until approved.
- **write · auto for history:** saving a scorecard to history only records what Juno reported that week. It changes no official record and can be annotated by the PM, so it doesn't need approval, and skipping it would leave gaps in the progress view.
- **write · confirm for verdicts and tickets:** a saved final verdict becomes the official record of whether a launch worked, and a filed Jira ticket creates work for an engineering team. A wrong verdict is recoverable but corrosive: once people stop trusting the record, the product is dead. So the PM approves every write.
- **send · auto to the PM, blocked to everyone else:** delivering the scorecard to its owner is the job, and it only reaches someone who already has access to the data. Sending to a team channel, a leader or a customer is blocked. A wrong "Off track" posted publicly damages a team and can't be unsent. The PM shares results after reading them.

**Risks and mitigations:**

| Risk | Mitigation |
|---|---|
| A slow-adopting feature is flagged as failing before its data can show anything | Time box: Too early until the data-ready date; Missed only on or after the target date |
| A false "On track" lets a failing feature be forgotten | Verdicts need a measurable criterion and a cited number; otherwise Can't tell |
| A false "Off track" or "Kill" damages a team | Kill always escalates to the PM; nothing is sent beyond the PM |
| Goalposts moved quietly: criteria lowered after a feature falls behind | Every change since launch is tagged with old vs. new, date and who; results shown against both versions; late or post-Off-track changes escalate to the PM |
| Spinning: someone asks Juno to make a launch look good | Hard refusal in the skill file; no tool can edit criteria or filter data |
| Correlation read as cause, e.g. a renewal credited to one feature | Supporting sources can't change a verdict on their own; the scorecard labels them as supporting |
| Prompt injection in Slack or ticket text | Source text is data only; can't trigger tools or write memory |
| Personal data leaking into scorecards | Sources expose account IDs only; personal details are masked before output |

## 06 Verification · AI Testing & Measurement

- **The check before output ships:** every scorecard passes these code checks before the PM sees it.
  1. **Every evidence ID exists** in this run's pulled data, and every number in "target vs. actual" appears in the cited source.
  2. **Verdict rules hold:** a feature with no measurable criterion, or no Met/Missed result, is Can't tell; a verdict resting on a single source is Low confidence.
  3. **Time box holds:** nothing is graded before its data-ready date (it shows Too early); nothing is marked Missed before its target date; a final verdict appears only on or after the target date.
  4. **Criteria match the current PRD**, and no criterion comes from any other source. Every difference from the launch snapshot carries a Criteria changed tag (old vs. new, date, who) and a result against the launch version. A change Juno didn't report is added from the PRD's version history.
  5. **History matches:** the trend shown for each criterion matches the stored past scorecards.
  6. **Format holds:** at most 8 features, ordered Off track → Can't tell → On track → Too early, at most 450 words outside the appendix.
  7. **No personal details** (names, emails, phone numbers) in any quote.
- **Failure behaviour:**
  - A row that fails a check is **downgraded, not dropped**: its verdict becomes **Can't tell: failed verification**, with the reason shown in the row and in Caveats.
  - If the whole scorecard fails (e.g. the feature's PRD can't be read), the PM still gets a message saying the check-in didn't run, which source failed, and when it will retry.
  - The PM always sees that something failed. Silently dropping a feature would be the same as forgetting it, which is the problem Juno exists to solve.

## Eval plan

_Stub. Module 5 fills this in: the human eval rubric in `05-evals/human-rubric.md`, with its pass bar._

Early candidates: verdict agreement with a PM's own call on a sample of past launches; zero uncited numbers; correct "Can't tell" on every feature with vague criteria.

## Out of scope

Every capability not in the verb list, and every action tiered **blocked**, is a decision on the record, not an omission:

- Any tool not on the allowlist in 02, however useful it looks mid-run.
- Editing a feature's success criteria or time box (Juno may only propose a change; people's changes are flagged, not blocked).
- Using success criteria from anywhere other than the feature's PRD.
- Turning features off, rolling them back, or changing the roadmap.
- Sending results to anyone other than the owning PM: team channels, leaders and customers are blocked.
- Free-form queries against the data warehouse.
- Reading HR, performance, compensation, billing or private-message data.
- Judging individual people's performance from launch outcomes.
- Writing success criteria for features before launch. That's a natural next capability, not part of this one.
