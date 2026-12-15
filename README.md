# Design-Log Methodology
A structured approach to AI-assisted software development that eliminates "context drift" and transforms AI from a simple coder into a true architectural partner.

## Overview
As projects grow, AI models often hit a "Context Wall" - making suggestions that conflict with previous decisions or losing track of the codebase's architectural evolution. The **Design-Log Methodology** solves this by maintaining a version-controlled history of intent, decisions, and implementation results.

Instead of writing complex prompts, you maintain a `./design-log/` folder. The AI reads these logs to understand the "why" behind your code before it ever touches a line of production logic.

![The workflow](./the%20workflow.png)

## Key Principles
- **Read Before You Write**: The AI must check existing logs to understand constraints and reuse existing patterns.

- **Design Before You Implement**: No code is written until a Markdown log is created, reviewed, and approved.

- **The Socratic Method**: The AI is instructed to ask questions within the log to clarify edge cases and logic gaps before implementation.

- **Immutable History**: The "Design" section of a log is frozen once coding begins. All changes, deviations, and results are appended to an "Implementation Results" section, ensuring the history remains honest.

- **Subtract and Reality-Check Before You Present**: Do the hard work in the first draft, not in review. Prefer subtraction — justify why an existing primitive doesn't already suffice before adding new surface — and trace any runtime-touching design through the actual code (with `file:line` citations) rather than reasoning about it abstractly. A good review catches over-built designs and hand-wavy runtime claims; the cheapest place to catch them is the author's own first draft.

- **Claims Are Tagged, Corrections Travel**: Every checkable claim in a log is marked ✅ verified, ⚠️ assumed, or ♻️ inherited from an earlier log. Assumptions are resolved before the phase that depends on them. When a claim turns out wrong, a Correction is appended (never edited in place) and pointed to from every log that relied on it, so one mistake does not keep spreading through later designs.

## Benefits
- **Zero-Drift Implementation**: Prevents the AI from hallucinating or ignoring previous architectural choices.

- **Simple Prompting**: You can initiate complex features with a single sentence because the AI finds its own context in the logs.

- **Traceable Decisions**: Unlike traditional documentation, logs capture the state of mind and the "Questions & Answers" that led to a specific design.

## Resources
- Full Methodology & Rules: [Why I Stop Prompting and Start Logging: The Design-Log Methodology](https://www.wix.engineering/post/why-i-stop-prompting-and-start-logging-the-design-log-methodology) (Wix Engineering Blog)

- Deep Dive Presentation: [Download the Presentation PDF](./Why%20I%20Stop%20Prompting%20and%20Start%20Logging_%20The%20Design-Log%20Methodology.pdf)

## How to Use This Repo

To implement this methodology, you need to provide your AI agent with the specific "rules of the game."

### The Rule itself

This is a copy of the rule file [design-log.mdc](./design-log.mdc).

````markdown
---
description: "This rule provides standards for design log files"
alwaysApply: true
---

# Design Log Methodology

The project follows a rigorous design log methodology for all significant features and architectural changes. **The design log is the source of truth.** Any plan — whether provided by the user, generated during plan mode, or inferred — must be validated against the design log before implementation. If a plan deviates from the design log, flag the deviation and follow the design log. Do not accept or implement plans that contradict the design log without explicit user approval to change the design.

## Before Making Changes
1. **Check design logs first** — Before searching the codebase or guessing at how things work, read `./design-log/index.md`, then the related design logs. They explain the architecture, patterns, rationale, and constraints. Use them as your starting point for understanding any area, not blind code searching.
2. **For new features**: Create design log first, get approval, then implement
3. **Prioritize prevention over features** — For any new task, bug, or feature, evaluate solutions in this order:
   - **Validation first** — Can the problem be caught at build/validation time (a validator, lint rule, or type check)? Add a check that detects the issue and reports it with a clear message. Most bugs become non-issues if they're caught early.
   - **Documentation second** — Can the problem be prevented by better guidance? Update or create a guide (or agent instructions) so AI agents and humans avoid the pattern that causes the issue.
   - **New code last** — Only add new mechanisms (APIs, runtime features, new syntax) when validation and documentation cannot solve the problem. New surface has the highest maintenance cost.
4. **Name the shared cause before the second workaround** — if a change works around the same obstacle as a recent related DL, say so in Prior Art; two workarounds for one obstacle means redesign the obstacle.
5. **Serial-supersession tripwire** — if a DL supersedes or reverses (Creating #17) part of its own predecessor twice in a short span, stop and write a root-cause retrospective DL before the next increment.

## When Creating Design Logs
1. **Structure**: Decisions for the Implementer (TL;DR) → Background → Problem → Prior Art / Adjacent Mechanisms → Questions and Answers → Design → Verification Criteria → Scope Pre-mortem → Implementation Plan → Examples → Trade-offs
2. **Lead with a "Decisions for the Implementer" TL;DR**: at the very top, list the settled decisions and the non-obvious constraints (the things a dev would otherwise reconstruct by reading the whole Q&A thread). Thoroughness lives below; navigability lives on top.
3. **Prior Art / Adjacent Mechanisms section**: before designing, enumerate the existing mechanisms in the same area (related primitives, subsystems, and related design logs) and state whether each solves or constrains the problem. This is the author's job up front — do not rely on review to surface what already exists.
4. **Minimize new surface (null hypothesis first)**: for every proposed new mechanism (API, type, syntax, runtime facility), first state why an _existing_ primitive does not already suffice. Prefer subtraction. The simpler model is often also the more correct one — reach for new surface only after the null hypothesis fails.
5. **Trace it through the real code**: for any design touching runtime behavior or a data/update path, walk one concrete change through the actual functions with file:line citations _before_ declaring the design sound. Do not reason about runtime behavior abstractly — update gates, reference checks, and lifecycle order are where designs break. Tag each step's claims per #16.
6. **Be specific**: Include file paths, type signatures, validation rules
7. **Show examples**: Use ✅/❌ for good/bad patterns, include realistic code
8. **Explain why**: Don't just describe what, explain rationale and trade-offs
9. **Ask Questions (in the file)**: For anything that is not clear, or missing information
10. **When answering question**: keep the questions, just add answers
11. **Be brief**: write short explanations and only what most relevant
12. **Draw Diagrams**: Use mermaid inline diagrams when it makes sense
13. **Define verification criteria**: how do we know the implementation solves the original problem
14. **Scope pre-mortem**: before the Implementation Plan, list what this will _not_ handle and decide each gap (defer / own DL). A multi-subsystem design is a program — decompose it; a long tail of follow-ups patching foreseeable gaps means the surface was under-specified.
15. **Boundary / multi-target changes need fixtures + a live example up front**: changes that cross a boundary (module or component boundary, client/server, build targets, processes or services) often fail _silently_ — invisible to types and validation — so plan cross-boundary fixtures and a running example from the start, not a late phase.
16. **Tag claims**: mark every checkable claim, above all the load-bearing ones (a file:line, "no new runtime", "primitive X suffices", a platform behavior), ✅ verified (with the file:line read / command / test run), ⚠️ assumed, or ♻️ inherited (cite source DL §). Inherited claims count as assumed until re-verified in current code. Code comments are claims, not evidence. Unverified claims are what review attacks first.
17. **Reversals**: when a DL reverses a decision of an earlier DL, append `↩️ Reversed by DL#N: <reason>` to the original DL and its index line. (A reversal overturns one decision; `[Superseded by #N]` means the whole DL was replaced.) For high-stakes decisions, rejected alternatives may state "Revisit if: <observation>".

## When Implementing
1. **Follow the implementation plan** phases from the design log
2. **Never rewrite the initial design sections** once implementation started — append-only from here.
3. **Resolve assumptions first**: before each phase, verify its ⚠️/♻️ claims against the code or by running them.
4. **Then write tests** or update existing tests to match new behavior, before the implementation.
5. **Implementation Results**: append results, findings, bugs, and deviations (with why the implementation differs from the design) as you go; after implementation, end with a summary of deviations.
6. **Run tests**: Include test results (X/Y passing) in Implementation Results
7. **Claims falsified**: list in Implementation Results every claim (this DL or earlier) found wrong, and how. Write "none" if none.
8. **Corrections travel**: on finding a wrong claim in any DL: append a ⚠️ Correction block (never edit in place), add a ⚠️ pointer in every DL that depends on it (grep design-log/), append `⚠️ Corrected by DL#N` to its index line, and fix code/comments repeating it.
9. **A new mini-design gets its own DL**: don't embed speculative design (own options/status) in an Implementation Results appendix — split and link it.

## When Answering Questions
1. **Reference design logs** by number when relevant (e.g., "See DL#50")
2. **Use codebase terminology**: the project's own names for its types, modules, and concepts
3. **Show type signatures** and interfaces when they clarify the answer

## On User Feedback
1. **Assess feedback type**: Clarification → answer directly; Bug → fix or design log; Feature → evaluate design log need; Implementation issue → append to existing log
2. **Append to existing design log** if: relates to in-progress work, missed constraint, implementation deviation, or refines existing design
3. **Create new design log** if: new feature, multi-component change, architectural challenge, or affects multiple design logs
4. **Ask clarifying questions** when: goal unclear, scope ambiguous, trade-offs exist, or missing context
5. **Proceed directly** when: feedback specific and actionable, solution straightforward, no significant trade-offs
6. **When uncertain**: State assumptions, propose options (quick fix vs. proper solution), ask for preference

## Design Log Index

1. **Maintain `./design-log/index.md`**: Catalog important design logs by category in markdown tables
2. **After creating/updating**: Add new entries to appropriate category table
3. **One line per entry, led by a status tag**: **[Design]** / **[Implemented]** / **[Parked]** / **[Rejected]** / **[Retrospective]** / **[Promoted]** / **[Superseded by #N]**. A partially implemented DL may qualify the tag with its phases (**[Implemented: A1–A3]**). After the tag, append any `↩️ Reversed by DL#N` (Creating #17) or `⚠️ Corrected by DL#N` (Implementing #8) markers. Keep descriptions to one short line — detail lives in the DL.
4. **Table format**:
```markdown
   ## Category Name
   | # | Title | Description |
   |---|-------|-------------|
   | NN | title | **[Status]** brief description |
```
5. **Group by feature area**: e.g. Core, API, UI, Infrastructure
````

### 1. Setup Instructions

#### For Cursor
1. Create a `.cursor/rules` folder in your project root.
2. Copy the file [design-log.mdc](./design-log.mdc) into that folder.
3. Cursor will now automatically follow the methodology when you use **Composer** or **Chat**.

#### For Claude Code (CLI)
1.Copy the file [design-log.mdc](./design-log.mdc) into `claude.md`

### 2. Initialize the Directory
Create a directory named `design-log` in your project root:
```bash
mkdir design-log
```