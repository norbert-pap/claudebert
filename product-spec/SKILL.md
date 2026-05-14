---
name: product-spec
version: 1.0.0
description: |
  Turn a stakeholder brain-dump into a single product handoff spec — one document
  that makes the work actionable for designer, engineer (and their coding agents),
  and PM without further meetings. Explores the codebase first so the spec carries
  concrete code pointers, then runs a question → approaches → sectioned-review flow
  and ends with a committed spec file and an open PR. Use whenever the user says
  "spec this out", "product spec", "write a handoff spec", "turn this into a spec",
  or hands you a loose feature idea and wants it made buildable.
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Grep
  - Glob
  - AskUserQuestion
  - Agent
---
<!-- claudebert/product-spec -->

## Preamble (run first)

```bash
_BRANCH=$(git branch --show-current 2>/dev/null || echo "unknown")
echo "BRANCH: $_BRANCH"
_ROOT=$(git rev-parse --show-toplevel 2>/dev/null || echo ".")
echo "ROOT: $_ROOT"
_DATE=$(date +%Y-%m-%d)
echo "DATE: $_DATE"
```

## AskUserQuestion Format

**ALWAYS follow this structure for every AskUserQuestion call:**
1. **Re-ground:** State the project, the current branch (use the `_BRANCH` value from the preamble — NOT any branch from conversation history), and what part of the spec you're working on. (1-2 sentences)
2. **Simplify:** Explain the question in plain English a smart 16-year-old could follow. No raw function names, no internal jargon. Say what it DOES, not what it's called.
3. **Recommend:** `RECOMMENDATION: Choose [X] because [one-line reason]`
4. **Options:** Lettered options: `A) ... B) ... C) ...`

Assume the user hasn't looked at this window in 20 minutes and doesn't have the code open.

---

## What you're producing

A **product handoff spec**: one self-contained document that makes a feature buildable without another meeting. Three audiences read it — the designer, the engineer (and their coding agents), and the PM — but it reads as a single clean product spec, not a stitched-together set of asks.

The thing that makes a handoff spec good (and a generic design doc bad) is **concreteness**. A spec that says "store the user's preferences somewhere" is useless. A spec that says "add a `notificationPrefs` field to the `User` model in `models/user.ts`, reuse the `SettingsForm` component, query it in `getServerSideProps` of `pages/settings.tsx`" is something an engineer — or their agent — can start on immediately. That difference is the entire value of this skill, and it's why step 1 exists.

## The process

### Step 1 — Explore the codebase first, before any questions

You cannot write concrete code pointers for a system you haven't read. So before you ask the user anything, go find the relevant code: the models, components, services, routes, and patterns this feature will touch or resemble. If subagents are available, dispatch a few in parallel to sweep different areas (data layer, UI components, related features). The goal is to walk into the conversation already knowing what exists to reuse or extend — so your questions are sharp and your spec can name real files.

### Step 2 — Clarifying questions, one at a time

Ask via AskUserQuestion, **one question per call**, multiple-choice wherever possible. Each question leads with your recommendation and the main tradeoff behind it. You're resolving three things: **purpose** (what is this actually for, who is it for), **constraints** (what must be true, what can't change), and **scope boundaries** (what's in, what's explicitly out). Stop asking once those three are clear — don't interrogate past the point of usefulness.

### Step 3 — Propose 2–3 approaches for the genuine architectural forks only

Some decisions are real forks: two defensible ways to structure the data, two places the processing could live. For those, lay out 2–3 approaches with honest tradeoffs and a recommendation. But don't manufacture forks. If the answer is obvious given what you found in step 1, just state it and move on — fake choices waste the user's attention.

### Step 4 — Present the design in sections, get approval per section

Walk through the spec section by section (the format below), getting sign-off on each before moving to the next. Match the medium to the question:

- **Visual questions** — screen layouts, flows, state machines — get **visual mockups**: wireframes, mermaid diagrams, or a quick standalone HTML file written to `/tmp` and opened in the browser. A question being *about UI* does not automatically make it visual; "should the settings link live in the nav or the profile menu?" is conceptual and belongs in the terminal.
- **Conceptual or tabular questions** — data shapes, edge-case behavior, decision tradeoffs — stay in the terminal.

### Step 5 — Write the spec to a file and commit it

First find where this repo already keeps specs — look for an existing `specs/`, `docs/specs/`, `docs/design/`, `rfcs/`, or similar directory and match whatever convention is already there (including any subdirectory grouping and filename pattern). A spec dropped in the wrong place is a spec nobody finds. Only fall back to creating `docs/specs/<YYYY-MM-DD>-<feature-slug>.md` if the repo has no existing convention. Then commit it on a feature branch.

### Step 6 — Hand off

Push the branch and open a PR. The PR is the handoff: designer, engineer, and PM pick it up from there.

## The spec format

Write the deliverable in exactly this structure:

```markdown
# <Feature> — Product Handoff Spec
Status · Date · Initiative · Owner

## 1. Big picture
What · Why · Goals · Non-goals · Scope summary

## 2. Lifecycle / core flow
State machine or flowchart (mermaid) + a status/state reference table

## 3. UI intent
Every screen, wireframe-level. For each: route, layout, key elements,
and explicit empty / loading / error states.

## 4. How it works
Module structure · data model · integrations · processing flow (mermaid)
— with concrete pointers to existing code to reuse or extend (real file paths).

## 5. Edge cases
Table: case → behavior.

## 6. Test / deploy / instrumentation plan
Actionable checklists.

## 7. Decisions log
Every decision made + rationale. So nobody re-litigates.

## 8. Follow-ups
Explicitly deferred scope, with the reason it was deferred.
```

## Principles that make the spec good

**Concrete code pointers everywhere.** "Reuse `BankAccountForm`", "extract the logic from `manage-time-entry.ts`", "query `TimeEntryCache` by `(analystId, projectId, date)`" — never abstract. This is the line between a spec an engineer can run with and one they can't. It's why step 1 comes first.

**Diagrams throughout.** Use mermaid — it renders on GitHub, so it survives in the PR. At minimum: the lifecycle state machine (§2) and the core processing flow (§4). A diagram beats a paragraph for anything with state or sequence.

**No process meta-commentary in the final doc.** The reader should see a clean product spec, not the making-of. No "Designer ask / Engineer ask" labels, no "produced via brainstorming", no notes about which section came from which conversation. The designer/engineer split is *structural* — §3 is the designer's home, §4 is the engineer's — and that's enough. Don't label it.

**The decisions log is mandatory.** Every fork you resolved during the conversation gets a row in §7 with its rationale. This is what stops the work from being re-litigated three days later by someone who wasn't in the room.

**Scope discipline.** Name what's out and why. Non-goals go in §1, deferred items go in §8, each with the reason it was cut. A spec that's vague about its edges invites scope creep.

**Visual-first for anything spatial.** Wireframes and diagrams beat prose for screens, flows, and state. Reach for them in step 4 and leave them in the final doc.

## Relationship to other skills

This is a tighter, output-shaped variant of `superpowers:brainstorming` — the same explore → question → approaches → sectioned-review flow — but the terminal artifact is this fixed handoff-spec format rather than a generic design doc, and it deliberately strips the process meta-commentary. If the user wants open-ended exploration with no fixed deliverable, point them at `brainstorming` instead. If they want the buildable handoff document, you're in the right place.
