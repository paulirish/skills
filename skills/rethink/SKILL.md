---
name: rethink
description: >-
  Rethinks an existing project as a from-scratch v2 that delivers the same user
  value without v1's warts, and writes it up as a document. Use when asked to
  rethink, reimagine, or design a v2 or rewrite of a project. Don't use for
  in-place cleanup of v1 (codebase-reckoning).
---

# Rethink

Most projects written more than a few months ago, by people or agents, are worse than what you'd build today. Design the v2 you'd build now: same user value, roughly the same product scope, with architecture, stack, and UX all open. The user decides afterwards whether to rewrite or adopt pieces into v1. This skill never builds anything or edits the repo.

The core rule: **whoever reads v1's code doesn't design v2.** An agent that has read the code treats its mechanisms as requirements. A harvester reads v1 and passes on facts; the designers never open v1.

## 1. Interview

Use multiple-choice questions when your tool supports it, recommended answer first. Ask only what the repo can't tell you:
- Scope: the whole project or one area?
- Who are the users, and what job do they come to it for?
- What are the must-keeps: stored data, public URLs or APIs people depend on, anything else that must not change?

## 2. Harvest

Send a harvester subagent into v1. It runs the project, then reads the code, tests, git history (reverts and bug-fix commits especially), and issues, discussions, and feedback. Docs and comments are testimony; check them against behavior.

It writes a brief with exactly three sections, each claim citing its evidence:
- **What users can do today.** Journeys and behavior, described from the outside. No file, module, function, class, or table names.
- **World facts v1 paid to learn.** API and platform quirks, data-format oddities, perf limits, and how each was learned. A rebuild would hit these again.
- **Warts.** What kept breaking, where friction and complaints pile up, features users ignore.

Leave v1's architecture and data model out of the brief. Before passing it on, spot-check the evidence and strip any internal names that slipped through.

## 3. Second interview

Ask about what the evidence contradicts or leaves open. For example: "You said most users do X, but most issues are about Y." Only ask questions whose answers would change the design.

## 4. Design

Send two or three designer subagents, each in a fresh context. Give them only the interview answers and the brief; don't give them the repo path, and tell them not to look for v1.

Tell every designer that coding agents will build v2, so don't scope ideas down for build cost. Work that used to be too expensive is now cheap, especially anything with a measurable target an agent can hill-climb (speed, size, accuracy, coverage). Some ideas should be ambitious.

Each designer gets a different starting angle, so they don't all converge on the same sensible design. Pick angles that fit the project, for example:
- **Ambitious:** what would you build if implementation were nearly free?
- **10x smaller:** the smallest v2 that still does the core job.
- **Inversion:** what if the main thing users do today happened automatically, or wasn't needed at all?
- **Borrowed:** how would a tool from another field solve this job?

Each designer produces:
- **Vision and users.**
- **Key journeys,** and what using v2 feels like.
- **System shape** at sketch level: core concepts and data model, the major pieces, the stack.

Then a fresh judge subagent, which also hasn't seen v1, picks the strongest design, folds in the best ideas from the others (across angles), and notes briefly why each alternative lost.

Use the strongest model available for the designers and the judge; the harvester can use a cheaper one.

## 5. Make a document

You've seen v1 through the harvest, so add what the designers couldn't: a **v1-vs-v2 table**. For each area, it shows v1, v2, what changes for users, and whether that change could land in v1 on its own. This helps the user weigh rewrite against adopt; don't make the call for them.

The document contains:
1. Vision and users.
2. Key journeys.
3. System shape.
4. The v1-vs-v2 table.
5. Rejected alternatives.

Write it in plain English, using the project's own domain terms. No build plan.
