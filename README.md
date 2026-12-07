# AI-Assisted Software Development Workflow

### A human-led, evidence-driven process for building software with AI agents

I develop software with AI assistance while continuously building my own
engineering judgment. This document summarizes the workflow I designed and
keep refining (current version: V2.1, originally written in Chinese) so that
AI speed never comes at the cost of control, scope discipline, or verifiable
results.

**Core principles**

- **Human-led** — product direction, policy, scope, and acceptance are decided
  by the human, never delegated to the model.
- **AI collaboration within boundaries** — AI discusses, analyzes, and executes
  inside an explicitly authorized scope.
- **Evidence-driven** — "done" means code diffs, test results, and logs, not
  a model's claim that something works.
- **Scope-controlled** — every new requirement is classified before it enters
  the current version; scope never expands silently.
- **Continuous learning** — each project is also training: understand more,
  judge better, verify independently.

> A suggestion is not an authorization.
> No evidence, not done.

## Three dimensions

### 1. Delivery process — 11 steps, in order

1. Requirements and planning
2. Architecture design (business permissions and data boundaries are decided here)
3. Feature development
4. Business-level testing
5. Version freeze and Git tagging (only after acceptance)
6. Licensing logic (machine binding, issuance, verification)
7. Packaging and hardening
8. Release-candidate testing in a clean, customer-like environment
9. Deployment and delivery
10. Support and iteration
11. Intellectual property and compliance (throughout, not a final step)

A key distinction runs through the process: a commercial **license** (who may
use the software) is a different system from in-app **business permissions**
(who may see or change which data). One never substitutes for the other.

### 2. Design decisions — 8 axes

For every product, one option is chosen on each axis and recorded in a
`DECISIONS.md` that later work must respect:

| Axis | Options |
|---|---|
| Deployment | local / cloud / hybrid |
| Pricing model | one-time / subscription / freemium / ads / revenue share |
| License protection | none / local check / online check / cloud-dependent |
| Target users | B2B / B2C / B2G |
| Architecture | monolith / microservices |
| Data storage | customer device / vendor server / customer private cloud |
| Open source | closed / open / hybrid |
| Updates | automatic / vendor-assisted / customer self-service |

### 3. Control system — governing the AI collaboration

- **Task tiers.** Light (copy, styling, small fixes), standard (new features,
  multi-module changes), heavy (permissions, security, schema changes,
  licensing core, production deployment). Process weight follows risk:
  simple work stays fast, dangerous work gets the full process plus
  independent review. If a task turns out heavier mid-way, work stops and
  the tier is raised — an agent may suggest raising a tier, never lowering it.
- **Seven gates (G0–G6)** for every work package: discuss the idea → approve
  policy and scope (including explicit non-goals) → read-only investigation
  of the current state → formal implementation authorization → focused
  implementation → verification and review → final acceptance and close-out.
- **Requirement intake (A–E).** New findings are classified before any code
  changes: A = real defect inside approved scope (fix minimally now);
  B = independent security defect (record and assess immediately, never
  dismissed as out of scope); C = new feature or enhancement (backlog);
  D = unproven theoretical risk (investigate first, don't expand scope);
  E = already solved with evidence (reuse, don't re-audit or rebuild).
- **Agent permission levels.** Reading code, editing business logic, changing
  a database schema, running migrations, committing, pushing, tagging a
  release, and deploying to production each require separate authorization.
  Approving one never implies approving another. Production databases are
  off-limits by default, enforced by real technical permissions — separate
  test environments, branch protection, least-privilege accounts — not by
  prompts alone.
- **Verification.** Acceptance is based on real diffs, test output, command
  logs, and final Git state. Major stages follow one rhythm: inventory known
  issues → fix them in one concentrated pass → local and integration
  verification (including permission-boundary and data-integrity tests) →
  one final full regression.
- **Model selection by task, not by hype.** Routine models for high-frequency
  discussion, flagship/high-reasoning models for architecture, security, and
  hard root-cause analysis, execution agents for approved implementation.
  A stronger model never replaces independent verification on high-risk work.

## Learning mechanism

The goal is not to memorize every line of code, but to reach the level where
I can judge and verify. Progress is tracked in six levels:

1. **Recognize** — know what a technology is
2. **Understand** — know why it exists
3. **Apply** — know when to use it
4. **Judge** — compare alternative approaches
5. **Direct** — get an agent to execute correctly
6. **Verify** — tell whether the result is actually right

Before any important technical decision, the AI must answer five questions in
plain language: What problem does this solve? Why do we need it now? What
happens if we skip it? Is there a simpler option? How do we verify it was
done correctly?

## Why I work this way

AI agents are fast executors but poor owners: they expand scope, repeat
solved work, and report success without evidence. This workflow keeps the
human as product owner and final approver, gives agents a bounded work
package with explicit stop conditions, and turns every project into both a
deliverable and a step up the learning ladder.

*This is a living document. The full Chinese guide (V2.1) includes work-package
templates, completion-report formats, and a one-page quick reference.*

## Version history

The full guide (originally written in Chinese) evolved through four versions,
kept in [`versions/`](versions/) to show the thinking process:

| Version | What changed |
|---|---|
| [V1.0](versions/guide-v1.0.pdf) | Initial 11-step development process and 8 design axes |
| [V1.1](versions/guide-v1.1.pdf) | Refinements to the process |
| [V2.0](versions/guide-v2.0.pdf) | Added the control axis: AI collaboration and engineering governance (roles, scope control, agent permissions, verification, learning mechanism) |
| [V2.1](versions/guide-v2.1.pdf) | Added task tiers (light / standard / heavy), gate-to-step mapping, and a ready-to-use `AGENTS.md` |

[`AGENTS.md`](AGENTS.md) is the distilled rule set I drop into project roots so
every AI tool follows the same boundaries.
