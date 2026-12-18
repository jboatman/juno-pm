# Prototype · Juno

> Module 2 · Prototype. The working build that tests your idea, made with your build tool of choice.

## Prototype link

**Juno · Launch check-in:** https://claude.ai/artifact/1HgmsNTDWvLDPLMhVhVcAZ

Built in Claude (Code tab) and published as a public Claude artifact. Live runs send Juno's [M1 skill file](../01-prompting/skill-file.md) to Claude word for word, followed by each feature's PRD criteria and time box, past scorecards and data.

## What it demonstrates

**The problem:** features ship, the team moves on, and nobody goes back to check whether they worked. Success criteria sit in a PRD nobody reopens.

**The one flow:** a launch check-in. For every launched feature, Juno takes the success criteria and time box from its PRD, checks them against the data, compares with past scorecards, and returns a scorecard the PM can act on.

- **Candidate:** Launch check-in (Juno pillars: *flagging risks* and *turning signals into insight*; use cases: **Insights**, then **Automation** once it runs weekly on its own).
- **Who / when:** the PM, weekly while any feature is inside its time box, and before quarterly planning.
- **What it takes off my plate:** chasing down data for features we've already moved on from: pulling dashboards, Salesforce notes and churn reasons by hand, or more often never doing it at all.
- **The time box:** each feature's PRD sets a **data-ready date** (when usage data should mean something) and a **target date** (when, per the launch hypothesis, it should meet its criteria). Before the data-ready date a feature shows as **Too early** and is never flagged as failing. Between the dates Juno judges whether it's on pace. At the target date it gives the final verdict.
- **Sources (hypothetical access):** the feature's PRD (the only source of success criteria), past scorecards, plus **product usage, Salesforce, churn, NPS, Jira, Slack, meeting notes and engineering escalations**.
- **Output, per the skill file's Format:**
  - a one-line bottom line
  - a scorecard ordered Off track → Can't tell → On track → Too early, showing each feature's time box, target vs. actual for each criterion, the trend across past scorecards, a verdict, a confidence label, source IDs and a recommendation (Keep, Iterate, Kill, Instrument or Wait)
  - a "Needs a decision" list
  - caveats
  - a collapsible reasoning section
- **Sample run (6 launches, as of Dec 14):**
  - **Guided team invites** is **Off track** with a month still to go: both numbers have barely moved in six weeks (3.1 → 2.9 days; 41% → 42%), so it can't reach its Jan 15 target. A meeting note and a churned customer show why. Its activation target was lowered from 50% to 45% after it fell behind, so the row is tagged **Criteria changed**, shows the result against both versions, and asks the PM to confirm the change.
  - **AI summaries on mobile** and **Dark mode** are **Can't tell**: one has a vague goal, the other has no PRD criteria or dates.
  - **SAML SSO** is **On track**, met early. Slack mentions a bigger goal ("all 5 deals"), but it isn't in the PRD, so it isn't graded.
  - **Bulk export v2** is **On track**: both targets met by its Dec 1 target date.
  - **Usage alerts** is **Too early**: it's at 4% of a 30% target, but its data-ready date is Jan 1, so it isn't flagged.
- **Two tabs, so the product and the stand-ins don't blur together:**
  - **Readout:** what the PM sees each week, as a dashboard: status tiles with a count per verdict (🚨 Off track, 🤷 Can't tell, ✅ On track, 🌱 Too early), the bottom line next to "Needs a decision", then one card per feature showing its time box as a timeline with a "today" marker, each criterion with a status emoji (✅ Met, ⏳ Not yet, ❌ Missed, 🕳️ No data, ❓ Not measurable), a trend sparkline from past scorecards, the recommendation (👍 Keep, 🔧 Iterate, 🛑 Kill, 📏 Instrument, ⏳ Wait) and the evidence behind it.
  - **Simulator:** everything that stands in for the real systems: the editable sample data, a live **Run check-in** button, the harness checks applied to the current readout, and a **Simulate a source outage** panel. Taking a source down re-checks the readout instantly: with product usage down, its criteria show "No data" and those features become "Can't tell"; with a supporting source down, confidence drops one level; with PRD criteria down, every verdict is "Can't tell". The readout names the sources that are down.

### Build prompt (Role · Task · Constraints · Format)

- **Role:** Juno, RocketShip's AI Associate PM. A skeptical product analyst that gives verdicts and recommendations, never changes roadmaps, edits PRDs or kills features itself.
- **Task:** for each launched feature:
  1. Read its success criteria from the PRD only, and check they're measurable.
  2. Place it in its time box: too early, in progress or final.
  3. Compare target vs. actual.
  4. Show the trend across past scorecards.
  5. Give a verdict: On track, Off track, Can't tell or Too early.
  6. Explain why, using qualitative sources.
  7. Recommend Keep, Iterate, Kill, Instrument or Wait.
- **Constraints:**
  - criteria and dates come only from the PRD
  - changes are never silent: a criterion changed since launch is graded against the current version, tagged with old vs. new, date and who, and also scored against the launch version
  - nothing is graded before its data-ready date, and nothing is Missed before its target date
  - every Met, Not yet or Missed cites a source ID
  - no measurable criterion means no verdict
  - past scorecards are never rewritten
  - correlation isn't cause
  - a verdict resting on one source is Low confidence
  - remove emails and phone numbers from quotes
  - **refuse** with no criteria or data, or when asked to spin the results or move the dates
- **Format:** bottom line, scorecard of up to 8 features with time box and trend, needs a decision, caveats, collapsed reasoning.

## Debrief

- **What worked:**
  - The "Can't tell" verdict is the most useful output. It shows that launches with vague goals ("improve engagement") can't be judged at all, which is the real root of the problem.
  - The time box removes the biggest false alarm: slow-adopting features aren't flagged as failing before their data can show anything.
  - Criteria can change, but never silently. Showing the launch version next to the current one makes a lowered target visible without blocking legitimate fixes.
  - Past scorecards turn a snapshot into a trend. Invites hasn't missed its target yet, but the trend shows it will, so the PM can act a month early.
  - Putting target and actual side by side, with source IDs, makes each verdict easy to check and hard to argue with.
  - The guardrails are also checked in code:
    - a criterion that doesn't come from a PRD line isn't graded
    - every criterion changed since launch is tagged from the PRD's change history, even if Juno misses it, and a late or post-Off-track change is added to "Needs a decision"
    - nothing is graded before its data-ready date
    - nothing is Missed before its target date, and a Missed target at the target date means Off track
    - a feature with no time box is "Can't tell"
    - every evidence ID must exist in the input
    - a verdict with no measured criterion becomes "Can't tell"
    - single-source verdicts are capped at Low
    - emails and phone numbers are masked
- **What broke / felt like a toy:**
  - All data is pasted sample text, and Salesforce, usage, churn and the rest are hypothetical. In reality, getting clean per-feature usage data is the hardest part.
  - It only works if each PRD has measurable criteria and both dates. Juno can flag what's missing, but it can't fix it after the fact.
  - Past scorecards are pasted in by hand. Nothing stores them yet.
  - The example scorecard shown on load was written by hand to the skill file. Only live runs come from Claude, and they vary from run to run.
  - It's a one-off check, not a schedule.
  - The page holds a copy of the skill file, so editing `skill-file.md` means republishing the prototype.
- **What I'd change next pass:**
  - Require the time box at launch: have Juno review each PRD and flag goals without a metric, a target, a data-ready date and a target date.
  - Run weekly on its own and post the scorecard to the PM (the Automation step).
  - Store every scorecard automatically, as the M3 harness specifies, instead of pasting history in.
  - Connect real data: product analytics first, then Salesforce for renewals, expansions and churn.
  - Have the page read `skill-file.md` from the repo directly, so the two can't drift apart.
