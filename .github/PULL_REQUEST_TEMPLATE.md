## Objective
<!-- Describe the problem this PR solves and link the related issue (e.g., Closes #123). -->
Closes #

## Plan
<!-- Make the plan inspectable before reviewing the diff. -->
- Steps taken:
- Expected files / scope:
- Key assumptions:

## Evidence
<!-- Attach verification results: CI checks (Brakeman, RuboCop, tests), workflow runs, logs, or artifacts. -->
- [ ] Brakeman security scan passed (`bin/brakeman --no-pager`)
- [ ] RuboCop lint passed (`bin/rubocop -f github`)
- [ ] Rails test suite passed (`bin/rails db:test:prepare test test:system`)

## Rollback / Escalation
<!-- Specify how to revert safely or who/what to escalate to for high-risk changes. -->
- Revert strategy:
- Escalation path (if high risk):

## Agent PR Review Rubric
- [ ] **Intent**: Clear objective and visible plan
- [ ] **Scope**: Modified files match the plan
- [ ] **Evidence**: Required checks pass with logs/artifacts
- [ ] **Owners**: `CODEOWNERS` reviewed sensitive areas
- [ ] **Policies**: Complies with rulesets, branch rules, and environments
- [ ] **Fallback**: Rollback or escalation path is clear for high-risk changes
