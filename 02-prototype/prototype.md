# Prototype · Juno

> Module 2 · Prototype. The working build that tests your idea, made with your build tool of choice.

## Prototype link

**Juno · Launch check-in:** https://claude.ai/artifact/1HgmsNTDWvLDPLMhVhVcAZ

Built in Claude (Code tab) and published as a public Claude artifact. Live runs send Juno's [M1 skill file](../01-prompting/skill-file.md) to Claude word for word, followed by each launch's success criteria and data.

## What it demonstrates

**The problem:** features ship, the team moves on, and nobody goes back to check whether they worked. Success criteria sit in a spec nobody reopens.

**The one flow:** a launch check-in. For every launched feature, Juno takes the success criteria it shipped with, checks them against the data, and returns a scorecard the PM can act on.

- **Candidate:** Launch check-in (Juno pillars: *flagging risks* and *turning signals into insight*; use cases: **Insights**, then **Automation** once it runs on a 30/60/90-day schedule).
- **Who / when:** the PM, at each launch's day-30, day-60 and day-90 checkpoints, and before quarterly planning.
- **What it takes off my plate:** chasing down data for features we've already moved on from: pulling dashboards, Salesforce notes and churn reasons by hand, or more often never doing it at all.
- **Sources (hypothetical access):** success criteria plus **product usage, Salesforce, churn, NPS, Jira, Slack, meeting notes and engineering escalations**.
- **Output, per the skill file's Format:**
  - a one-line bottom line
  - a scorecard ordered Off track → Can't tell → On track, showing target vs. actual for each criterion, a verdict, a confidence label, source IDs and a recommendation (Keep, Iterate, Kill or Instrument)
  - a "Needs a decision" list
  - caveats
  - a collapsible reasoning section
- **Sample run (5 launches):**
  - **Guided team invites** is **Off track**: it missed both goals, and a churned customer said their team "never really got set up".
  - **AI summaries on mobile** and **Dark mode** are **Can't tell**: their criteria were vague or never written.
  - **SAML SSO** and **Bulk export v2** are **On track**.
- **Source toggles:** turning off a source, e.g. product usage, shows how verdicts fall back to "Can't tell" without data.

### Build prompt (Role · Task · Constraints · Format)

- **Role:** Juno, RocketShip's AI Associate PM. A skeptical product analyst that gives verdicts and recommendations, never changes roadmaps or kills features itself.
- **Task:** for each launched feature:
  1. Check its criteria are measurable (metric, target, date).
  2. Find its 30/60/90-day checkpoint.
  3. Compare target vs. actual.
  4. Give a verdict: On track, Off track or Can't tell.
  5. Explain why, using qualitative sources.
  6. Recommend Keep, Iterate, Kill or Instrument.
- **Constraints:**
  - every Met or Missed cites a source ID
  - no measurable criterion means no verdict
  - don't grade a criterion before its date
  - correlation isn't cause
  - a verdict resting on one source is Low confidence
  - remove emails and phone numbers from quotes
  - **refuse** with no criteria or data, or when asked to spin the results
- **Format:** bottom line, scorecard of up to 8 features, needs a decision, caveats, collapsed reasoning.

## Debrief

- **What worked:**
  - The "Can't tell" verdict is the most useful output. It shows that launches with vague goals ("improve engagement") can't be judged at all, which is the real root of the problem.
  - Putting target and actual side by side, with source IDs, makes each verdict easy to check and hard to argue with.
  - Mixing in qualitative sources explains the numbers. Invites missed their goals, and a meeting note and a churn exit survey show why: admins thought the step was optional.
  - The guardrails are also checked in code:
    - every evidence ID must exist in the input
    - a verdict with no measured criterion becomes "Can't tell"
    - single-source verdicts are capped at Low
    - the scorecard is capped at 8 features
    - emails and phone numbers are masked
- **What broke / felt like a toy:**
  - All data is pasted sample text, and Salesforce, usage, churn and the rest are hypothetical. In reality, getting clean per-feature usage data is the hardest part.
  - It only works if success criteria were written down at launch. Juno can flag a vague goal, but it can't fix one after the fact.
  - The example scorecard shown on load was written by hand to the skill file. Only live runs come from Claude, and they vary from run to run.
  - It's a one-off check, not a schedule. Nothing reminds anyone at day 30, 60 or 90 yet.
  - The page holds a copy of the skill file, so editing `skill-file.md` means republishing the prototype.
- **What I'd change next pass:**
  - Capture success criteria at launch: have Juno read the spec or PRD and reject goals without a metric, target and date.
  - Run on a schedule: post a check-in to Slack at each feature's day 30, 60 and 90 (the Automation step).
  - Connect real data: product analytics first, then Salesforce for renewals, expansions and churn.
  - Track each feature's verdict over time, so a launch drifting from On track to Off track gets flagged.
  - Have the page read `skill-file.md` from the repo directly, so the two can't drift apart.
