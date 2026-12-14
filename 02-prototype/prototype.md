# Prototype · Juno

> Module 2 · Prototype. The working build that tests your idea, made with your build tool of choice.

## Prototype link

**Juno · Weekly signal brief:** https://claude.ai/artifact/1HgmsNTDWvLDPLMhVhVcAZ

Built in Claude (Code tab) and published as a public Claude artifact. Live runs send Juno's [M1 skill file](../01-prompting/skill-file.md) to Claude word for word, followed by the week's signals.

## What it demonstrates

**The one flow:** a PM's Monday morning synthesis. One week of signals from all six places RocketShip's signals live today (**Jira, NPS, Slack, meeting notes, usage data, engineering escalations**) goes in. A ranked insight brief the PM can act on comes out.

- **Candidate:** Weekly signal brief (Juno pillar: *turning scattered signals into insight*; use case: **Insights**).
- **Who / when:** the PM, first thing Monday before weekly planning, or mid-sprint when a thread starts spiraling.
- **What it takes off my plate:** about 2 hours of hand-tagging tickets, counting repeats and hunting for quotes every week.
- **Output, per the skill file's Format:** a one-line bottom line; up to 5 ranked themes, each with signal count, customer count, source types, a real quote and source ID, a confidence label, and a next step (investigate, spec it, or watch); up to 3 conflicts and gaps; and a collapsible reasoning section.
- **Source toggles:** each source can be switched off, to test how much a theme depends on one source.

### Build prompt (Role · Task · Constraints · Format)

- **Role:** Juno, RocketShip's AI Associate PM. An evidence-first researcher that recommends and never acts on its own.
- **Task:** take one week of signals from the six sources and return a ranked insight brief.
- **Constraints:**
  - every quote traces to a real source ID
  - count customers, not tickets
  - usage data and escalations count as signals, not customers
  - fewer than 3 customers means Low confidence
  - remove emails and phone numbers from quotes
  - **refuse** with fewer than 5 signals
- **Format:** bottom line, ranked table of at most 5 themes, conflicts and gaps, collapsed reasoning.

## Debrief

- **What worked:**
  - Running every signal through one skill file kept the output honest. Counts are per customer, every quote traces to a source ID, and thin themes are labelled Low instead of oversold.
  - Mixing sources was the real win. Exports show up in all six sources plus a 38% failure rate in usage data, so it's an obvious #1. Mobile logouts have only 1 named customer, but usage shows re-logins up 4x. The brief flags that as a conflict instead of hiding it.
  - The guardrails are also checked in code, not just in the prompt: the under-5-signals refusal, the 5-theme cap, Low confidence under 3 customers, flagging any source ID that isn't in the input, and masking emails and phone numbers.
- **What broke / felt like a toy:**
  - The signals are pasted sample text. Nothing is pulled from Jira, Slack, NPS or usage dashboards yet, and the IDs and accounts are made up.
  - The example brief shown on load was written by hand to the skill file. Only live runs come from Claude, and they vary from run to run.
  - The page holds a copy of the skill file, so editing `skill-file.md` means republishing the prototype.
  - The confidence rule ignores usage data. A problem that shows up broadly in usage but comes from only one vocal customer still scores Low.
  - It can take a few seconds to load, and it looks blank until it does.
- **What I'd change next pass:**
  - Connect real sources: Jira first, through the Atlassian connector, then Slack and usage data.
  - Let strong usage data raise confidence, e.g. a theme that also shows up in usage data with a large change gets bumped up a level.
  - Weight sources differently: an escalation or renewal-risk mention should count more than a single NPS comment.
  - Save each week's brief so themes can be tracked week over week (rising, falling or new).
  - Have the page read `skill-file.md` from the repo directly, so the two can't drift apart.
