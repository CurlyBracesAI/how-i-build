# How I Build

Nov 20, 2026 · Andrew Collecott

I build production AI apps and agents by directing a small team of AI coding agents, each with a defined role, under written rules, approvals and independent, adversarial review. I decide what gets built and what goes live; the agents write and check the code.

## How a change moves

Every change follows the same path, and nothing skips a step.

1. **I decide the outcome.** A business problem, stated in plain English, with the result I expect.
2. **A planning agent turns it into a brief.** It records what we agreed and hands it on as a direction, not a rigid recipe.
3. **An architect agent audits first.** It reads the current code, specs and past decisions, finds the root cause and writes a handoff. It can push back if the evidence points elsewhere.
4. **A developer agent builds it.** It makes the change, adds tests and reports the cause, the change, the checks and what is still unproven.
5. **The architect reviews independently.** It checks the actual changes and test results, not just the report, and sends back any corrections.
6. **I approve the release.** Committing, deploying, live runs and sending messages each need my explicit approval.
7. **It is checked live.** After deployment the app's health is confirmed, then the change is validated with test records before anyone calls it done.

## The team

Each agent has one job and limits on what it may change.

| Role | Tool | Does | Cannot |
| --- | --- | --- | --- |
| Owner | Me | Decides what is built, what clients see and what goes live |  |
| Planning assistant | Hermes | Helps me set priorities and briefs the architect | Act on its own |
| Architect | Codex (also Cline, Cowork) | Audits, designs, writes handoffs, reviews every change | Edit app code unless I assign it |
| Developer | Claude Code | Builds, tests and releases approved work | Expand its own access or edit its own rules |
| Interface developer | Cursor | Visual and layout work | Change behaviour outside its brief |

The agents coordinate through a shared work log. Every finding, approval, handoff and result is recorded there, so I never relay messages between them.

Tools shift with the job. I often run the architect role across more than one tool — Codex, Cline in VS Code, or Cowork, two at a time — so I get alternative, competing architect views before a change moves forward. The roles stay fixed; the tools behind them vary.

## Rules that keep it safe

These standing rules are written down and every agent reads them at the start of each session.

- **Plain language.** Before a significant change, the business rule must be stated in one plain sentence. Jargon cannot hide an unclear rule.
- **Fix the root cause.** No prompt tweaks or patches over a deeper problem.
- **One path, not many.** Shared logic lives in one place so channels and features cannot drift apart.
- **Fail closed.** If data is missing, unclear or unreadable, the system holds and flags it rather than guessing.
- **Human in the loop.** AI-written messages are drafts until a person reviews and sends them.
- **Approval for anything that matters.** Changes, sends, spending and releases each need my explicit yes. A past approval does not carry over.
- **Privacy first.** No credentials or personal data in logs, reports or code history.

## How I prove it works

A passing test is not treated as proof that the result is right.

- **Every confirmed fault becomes a saved test** with fictional data and a clear expected result, so the same mistake cannot quietly return.
- **Full checks run on every finished change** (type checks, build and the relevant test suites) before anything is committed.
- **Live validation after release** uses test records only, and the result is recorded separately from the deployment.
- **Every AI call is traced**, so I can see what the model was given and what it returned.
- **Status is written down honestly:** each feature is marked as local, deployed or live-validated, and limits are stated rather than glossed over.

## What this means for a client

- **Speed without shortcuts.** Agents do the typing; the review, testing and approval steps stay in place.
- **You see what is happening.** Every decision and its reason is written down and can be shared with you.
- **Your data stays protected.** Sensitive information stays out of logs and shared reports, and only reaches an AI model through an approved, controlled path.
- **It keeps improving after launch.** The same process maintains and extends what I build, as it does for my own two products in daily use.

This process runs RosieCare, an AI patient engagement platform for therapy practices, and RosieRE, the AI onboarding agent behind my own office-matching business.
