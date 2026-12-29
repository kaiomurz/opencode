# PR Handoff: {{feature-id}}

- Feature workflow: `workflow.md`
- Feature branch: {{feature/<feature-id> or recorded value}}
- Base branch: {{base branch}}
- Handoff status: {{draft | complete}}

## Implementation summary

{{Concise summary of the implemented change and affected areas.}}

## Diff review

- Command(s) inspected: {{for example git status --short, git diff --stat, git diff}}
- Intended changes: {{summary}}
- Unintended or suspicious changes: {{none observed, or concrete findings}}
- Uncommitted or untracked files: {{list or none}}

## Verification and evaluation evidence

- `results.md`: {{relative reference and concise summary}}
- Verification outcome: {{result and key commands}}
- Evaluation outcome: {{criteria satisfied or documented exceptions}}
- Known limitations or risks: {{list or none}}

## Requirement coverage

- {{requirement IDs and short note on how they are addressed or verified}}

## Suggested PR title

{{title}}

## Suggested PR description

### Summary

{{summary}}

### Testing

{{exact local checks and results}}

### Limitations / notes

{{limitations, follow-ups or none}}

## Authorization and CI/CD boundary

- Push / PR creation authorization: {{not requested | explicitly authorised by user; record scope and date if known}}
- CI/CD or deployment actions: not performed by this workflow; project-specific GitHub Actions workflows own CI/CD independently.
