# Leadership Coach — an AI-enabled weekly coaching workflow

A weekly coaching workflow that uses Claude to provide sustained, compounding leadership development for senior leaders in the UK civil service — or any equivalent context. Runs on about an hour a week and gets more useful over time.

## What this is

A structured Friday coaching session with an AI coach, fed by a Thursday capture prepared on the work device. After each main session, a small expert panel provides an independent outside-perspective review. Once a month, the workflow reviews itself and proposes improvements. Everything is governed by markdown prompts loaded into a Claude Project.

The architecture rests on a single idea: each session compounds on the last via an enduring **coaching log**. Without the log, every Friday resets. With it, the coaching sharpens.

## Who it's for

Primarily UK civil servants in senior or aspiring-senior roles — broadly, Grade 6 to Deputy Director level, with an eye on the Senior Civil Service. The workflow assumes a civil-service-shaped context: SCS behaviours as the reference framework, a work device with Copilot available, and an information boundary between work and personal devices.

It adapts readily for other senior leaders in the public sector — NHS, local government, devolved administrations, arms-length bodies. See the section on adapting below.

## How it works

**Thursday afternoon, ~10 minutes (work device).** Run the Thursday capture prompt in Copilot to produce a paraphrased, anonymised summary of last week and a calendar-shape view of next week. Add personal reflections, three priorities, and anything to bring to the session. Email to personal address.

**Friday morning, ~50 minutes (personal device, Claude Project).**

| Stage | Time | What |
|---|---|---|
| 1. Initial report | 5 min | Coach reads the capture and produces 2–3 observations, one provocation, 2–3 questions. |
| 2. Read and react | 5 min | You mark which threads to pick up. |
| 3. Coaching conversation | 20 min | Free-form Q&A, balanced with challenge. |
| 4. Wrap-up artefacts | 5 min | Coach produces session summary, commitments, draft log update, process notes. |
| 5. Panel review (new chat) | 10 min | Three panellists contribute or defer; chair closes. |
| 6. Update project knowledge | 5 min | Approve and apply the log update. |

**Last Friday of the month, ~50 minutes.** Iteration session replaces the normal Friday session. Reviews the workflow, inputs, and patterns from the month's coaching. Produces agreed changes and 1–3 watch-items for the coming month. Panel does not convene that week.

## The files

**Prompts — the engine:**

- `friday-session-prompt.md` — governs the main weekly coaching session.
- `thursday-capture-prompt.md` — runs in Copilot on the work device to produce the weekly capture.
- `panel-convening-prompt.md` — runs the panel review in a separate chat after the main session.
- `monthly-iteration-prompt.md` — replaces the normal Friday session once a month to review the workflow itself.

**Panellist template:**

- `panellist-template.md` — guidance and structure for creating your four panellist briefs. You create four files of your own following this template; each brings a distinct substantive lens to the review.

**Input templates — the context:**

- `coaching-log.md` — the evolving record of the coaching relationship. The most important file; contains a fictional worked example.
- `leadership-statement.md` — your leadership USPs and aspirations.
- `role-and-objectives.md` — your current role and accountabilities.
- `scs-behaviours.md` — the SCS leadership behaviours framework (or your sector's equivalent). Instructions for sourcing from gov.uk.
- `prior-reflections.md` — a digest of your prior leadership learning.
- `prior-achievements.md` — evidence of your leadership from prior roles and applications.

## Getting started

See `start-here.md` for step-by-step setup instructions. That file walks you through creating a Claude Project, uploading the files, filling in the templates, and running a "session zero" before your first real session.

## Adapting beyond the UK civil service

The workflow generalises with light edits. The main adjustments:

- **Competency framework.** Replace `scs-behaviours.md` with your sector's senior-leadership framework.
- **Information handling.** The Thursday capture prompt references OFFICIAL-SENSITIVE classifications — standard UK government terminology. Adjust the information-handling rules if this doesn't apply to your context.
- **Work device AI tool.** The workflow uses Copilot for the Thursday capture. Any capable AI assistant available on your work device works; adjust the prompt heading accordingly.
- **Panel composition.** Your four panellists should reflect your sector and context. `panellist-template.md` guides you through this.

The core design principles — compounding log, balanced-with-challenge coaching style, built-in iteration, panel as outside perspective — apply regardless of sector.

## Provenance and licence

This workflow was developed and refined by one civil service leader over a number of months and is shared in the hope that it is useful. MIT licence — see `LICENSE`. No attribution required, though linking back to the repository if you adapt it is appreciated.

## Status

This is a working recipe, not a finished product. Improvements and adaptations — particularly from people who have run it in different contexts — are welcome via pull request or issue.
