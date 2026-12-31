# OpenCode project workflow — design decisions

**Status:** Design agreed in discussion. Validation and implementation are pending.

## Resume here

The next step is to validate the design. The user deferred that exercise until the next session. No validation method or example project has been selected. This document records the decisions so far; it does not authorise implementation, Git operations or GitHub changes.

Suggested prompt for a fresh OpenCode session in this repository:

> Read `PROJECT-WORKFLOW.md` and the existing `skills/feature-workflow/SKILL.md`. Resume the project workflow design at validation. Ask which validation method I want to use. Keep the exercise in the conversation and flag any gaps or conflicting decisions before proposing changes.

The most important decision is that **all feature delivery goes through the existing `/feature` workflow**. This supersedes the earlier hybrid proposal. There is no lightweight delivery path, delivery mode selection or escalation procedure.

## Purpose

The project workflow determines what to build, why it matters and in what order to deliver it. The feature workflow owns implementation and verification of each selected ticket. The project workflow then checks whether the integrated product achieves the intended outcomes.

- Discuss users, use cases, features, architecture, deployment, distribution and operating constraints with the user. Use plain engineering language in discussions, instructions and documents.
- Deliver a useful MVP early. The initial architecture and deployment method can differ from the eventual target.
- Plan in increasing detail as work approaches. Keep room to add, remove, simplify, split, combine, defer or reorder work.
- At every stage, the agent should challenge assumptions and recommend improvements, explaining the evidence, benefits, costs and consequences. Retaining the current approach is a valid recommendation. Revisit rejected suggestions only when new evidence warrants it.
- Persist enough information for a fresh session to resume without the conversation history.

## Initialisation

The user creates the project directory and selects the initial tooling, for example with `uv init` or `cargo new`. Run `/project` from within that directory. Git is optional at initialisation. The user is responsible for checking GitHub repository name availability.

The agent confirms the project root, inspects existing tooling, documentation, code, Git state and remotes, and checks for an existing workflow. Offer to resume an existing workflow. For an existing codebase, establish what already works before proposing changes. Respect prior tooling choices.

Ask early how to track work: **GitHub**, **local**, or **decide later**. Use local tracking provisionally if deferred and revisit the choice before creating the backlog. Once the optional dashboard is available, ask whether to enable it. Obtain permission before creating workflow artifacts.

The agent does not create or rename the project directory, run application scaffolding tools or check for GitHub name collisions. Creating a remote repository requires separate authorisation.

## Lifecycle and session rules

| Project state | Meaning |
| --- | --- |
| `defining` | Discovery, product definition and initial planning |
| `developing` | Active development of milestones |
| `paused` | Work suspended, potentially indefinitely |
| `maintaining` | Product objectives achieved; maintenance and incremental improvements continue |

Milestones can be completed. The project has no `completed` or `archived` state, completion approval gate or closeout procedure. Reaching the MVP triggers a review. The user can continue development, pause or enter maintenance, and can resume development later.

**One stage per session.** A stage may span several sessions. Load only the current stage's instructions and relevant artifacts. At a handoff, record progress, decisions, evidence, blockers and the next action, then stop. The user starts the next session with `/project-resume` or the appropriate feature command. Never infer approval from silence or the existence of a document.

The project control document identifies the repository, tracking choice, lifecycle state, current stage and status, active milestone, ticket and feature references, relevant branch, approvals, pending decisions and next action. Prefer repository-relative paths. Reference detailed records at their source. During feature delivery, the feature control document owns progress; reconcile project state when the project workflow resumes.

## Stages and approval gates

| Stage | Output or activity | Gate |
| --- | --- | --- |
| Discovery | `brief.md`: problem, users, use cases, desired outcomes, success measures, constraints, assumptions, non-goals and open questions | Human approval |
| Product definition | `product.md`: capabilities classified as MVP, next, later or excluded; end-to-end MVP acceptance scenarios | Human approval |
| Technical direction | `architecture.md` and significant decision records: current, MVP and target architecture and deployment | Human approval |
| Roadmap | `roadmap.md`: ordered milestones, user value, dependencies, risks, exclusions and acceptance scenarios | Human approval |
| Backlog | Approved, ordered tickets for the immediate milestone | Human approval |
| Ticket selection | Recommend a ready ticket and explain its priority, dependencies and contribution to the milestone | Human approval of the ticket |
| Feature delivery | Existing `/feature` workflow, including its own approval gates | Implementation complete with verification and evaluation evidence |
| Integration and evaluation | Check actual integration, regressions and applicable end-to-end scenarios | Acceptance criteria satisfied; any exceptions require explicit human acceptance |
| Reassessment | Review what changed and recommend amendments where justified | Human approval of proposed changes, if any |
| Milestone review | Demonstrate the intended outcome and review remaining work, limitations, technical debt and release readiness | Human approval of milestone completion |

Repeat selection, delivery, integration and reassessment. At milestone boundaries, review the roadmap and prepare the next backlog. Workflow approval and repository review are separate: neither substitutes for the other.

## Project documents

Reusable OpenCode commands, skills and templates belong in the OpenCode configuration. The following state belongs in the **target project**. Create files only when there is content to record.

```text
.engineering/
├── project/
│   ├── workflow.md       # Current state, approvals and handoff
│   ├── brief.md          # What are we building and why?
│   ├── product.md        # Agreed capabilities and MVP boundary
│   ├── architecture.md   # Current, MVP and target technical direction
│   ├── roadmap.md        # Intended outcomes and delivery order
│   ├── ideas.md          # Possibilities discussed with the user
│   ├── backlog.md        # Only when tracking locally
│   ├── decisions/        # Significant architectural decisions and rationale
│   └── evaluations/      # Milestone and product evaluation evidence
├── changes/
│   └── <feature-id>/     # Existing /feature artifacts and closeout rules
└── dashboard/
    └── index.html        # Optional generated view, excluded from Git
```

Keep permanent project documents under version control. Preserve important feature decisions and evidence in durable project or ticket records before feature artifacts are removed.

### Revising decisions

Approved project documents can be amended at any time. Explain effects on related documents, tickets, completed functionality and evaluations. Obtain explicit approval for amendments, grouping related changes where useful. Preserve earlier decisions and their rationale. There is no formal reopening of project stages or automatic invalidation of downstream approvals. The existing feature workflow retains its own stricter revision rules.

### Ideas, roadmap and backlog

| Record | Commitment |
| --- | --- |
| `ideas.md` | A possibility worth remembering, with no commitment to deliver it |
| `roadmap.md` | An agreed intention to achieve an outcome |
| Backlog | Approved, actionable work |

**Discuss and obtain agreement before recording an idea**, including suggestions from the agent. Capture origin, status, rationale and any useful trigger for reconsideration. Discussing a possibility does not change approved scope or interrupt active delivery.

- Assess ideas against product goals, cost, value, timing, complexity and opportunity cost. The user can accept, defer or reject them.
- Significant accepted ideas update the relevant product or architecture documents and roadmap, then become tickets as the milestone approaches. Link the original idea to the resulting records.
- Small improvements within approved objectives can move directly from ideas to the backlog. Bugs, regressions and necessary work can enter the backlog directly. Keep the applicable approval gates.
- An agreed roadmap item can return to the ideas list if its justification weakens.
- Review relevant ideas after each ticket, before milestone planning, during architecture revisions and on request. Review all outstanding ideas at milestone boundaries.

## Planning and evaluation

Identify important dependencies and risks across the entire roadmap early. For deferred technical decisions, record why they can wait, current limitations, the conditions for revisiting them and likely migration work. Consider an early working end-to-end version if it would expose risks before the MVP.

| Horizon | Detail |
| --- | --- |
| Current milestone | Fully specified, independently verifiable tickets |
| Next milestone | Outline tickets, intended outcomes and dependencies |
| Later milestones | Capabilities, objectives and significant dependencies |
| Speculative work | Discussed ideas only |

Prefer tickets that deliver a working, demonstrable improvement across the necessary parts of the application. Give technical investigations and infrastructure work explicit outcomes too. A ready ticket has a clear purpose, bounded scope, exclusions, measurable acceptance criteria, verification method, references and satisfied dependencies. Keep it small enough to implement and review independently.

Define evaluations progressively: product journeys during product definition, milestone scenarios during roadmap planning and ticket criteria during backlog creation. Recommend automated checks or manual assessment as appropriate. Record actual evidence, failures, blocked checks and accepted exceptions. **Closing every ticket does not establish milestone completion.** Demonstrate the integrated outcome and check for regressions.

## Tracking and feature delivery

Maintain **one authoritative backlog**. Use GitHub Issues and milestones when selected, with GitHub Projects as an optional board. Manage GitHub through `gh` or the GitHub MCP server. For local tracking, use `backlog.md`. Changing trackers requires an explicitly approved migration. An outage does not authorise a second backlog.

Check for existing issues before publishing approved tickets. Verify remote changes and avoid duplicates on retries. Respect permissions for issue updates, commits, pushes, pull requests, merges and deployments. Keep project-specific CI/CD and deployment work separate from `/feature` and preserve its existing safeguards.

For a selected ticket, the proposed invocation is `/feature #14` for GitHub or the corresponding local ticket reference. The feature workflow detects project context, reads the tracker choice and relevant approved documents, retrieves the ticket and records its reference in the feature control document. Reuse settled answers and raise conflicts for discussion. Preserve standalone `/feature` behaviour when no project workflow exists.

Continue with `/feature-resume <feature-id>` as needed. After delivery, `/project-resume` checks available feature evidence, ticket, Git state, pull request and checks. Distinguish implemented, verified, integrated and released work. A finished feature workflow alone establishes neither merge nor release.

## Branches and review

- Use short-lived documentation branches for coherent groups of changes. For example, `docs/project-definition` can span all five initial stages, with separate sessions and approvals, followed by one pull request. Use the repository's own naming conventions where available.
- Use dedicated feature branches under the existing feature safeguards. Avoid a long-lived project branch and direct documentation commits to the base branch. Confirm the base branch and respect protections, reviews and required checks.
- Establish a clean, consistent starting point for feature work. Never silently stash, discard or overwrite changes. Never automatically commit, push or merge.
- Use ticket, pull request and feature records for routine delivery progress. Group permanent documentation changes for review when content changes or milestones are assessed.

## Optional dashboard

Treat the dashboard as a later feature. Rely on existing tools first. The agent gathers project, Git and available GitHub information and populates a consistent, self-contained, read-only HTML template with embedded CSS. No application server, database, build process or client-side logic is required.

- Support both on-demand `/project-dashboard` and automatic refresh at stage handoff when enabled. Use the same skill and template.
- Link to relevant documents, tickets, milestones, boards, pull requests, checks, releases and deployments where available. Omit irrelevant remote sections for local projects.
- Show the refresh time and unavailable or stale sources. A refresh failure is reported and never blocks a handoff.
- Include no credentials, authentication logic or unique project state. The file can be deleted and regenerated. Do not change project document formats solely for rendering.

## Validation still to do

Choose an interactive dry run, a complete worked example, or a consolidated specification review first. Keep the exercise read-only until implementation is explicitly approved. Proposed commands and paths describe the intended design; they have not been implemented or tested here.

Walk a project from discovery through MVP review. Include a feature handoff, a revised requirement, idea promotion, a paused project and a fresh-session resume. Check GitHub and local tracking, unavailable GitHub access, interrupted work, architectural conflicts and failed evaluation.

Resolve these practical details during validation:

- How does a fresh session find the current handoff across documentation and feature branches without requiring a documentation pull request for every ticket?
- What evidence remains available after optional feature artifact closeout? How is an unmerged pull request handled?
- How should local ticket references be distinguished from standalone feature descriptions? How does a project without Git adopt the branch procedures later?
- Which additional proposed commands (`/project-status`, `/project-next`, `/project-review`) and separate skills are actually useful? Keep the implementation as small as the exercise permits.
