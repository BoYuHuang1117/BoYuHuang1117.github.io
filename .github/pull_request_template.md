## Initiative

<!-- Explain why this change exists and what problem or opportunity it addresses. -->

- [ ] The initiative is clearly stated.
- [ ] The requested outcome is described in one sentence.
- [ ] The scope and intended user impact are clear.

## What changed

<!-- Summarize the visible and technical changes. -->

- [ ] Navigation or route behavior
- [ ] Visual or layout behavior
- [ ] Project or content updates
- [ ] Documentation or repository configuration
- [ ] Other: <!-- describe -->

### Details

- [ ] Existing routes, URLs, and repository links were preserved unless intentionally changed.
- [ ] The change is focused and does not include unrelated refactoring.
- [ ] Directly related documentation was updated.

## How it was completed

<!-- Describe the implementation sequence so another contributor can repeat it. -->

- [ ] Started from the latest `master`.
- [ ] Created a descriptive feature branch.
- [ ] Implemented the change in one focused branch.
- [ ] Reviewed the complete diff.
- [ ] Committed only related files.
- [ ] Pushed the feature branch to `origin`.
- [ ] Triggered the repository's GitHub Actions workflow.

### Implementation notes

<!-- Add important design decisions, trade-offs, or constraints. -->

- [ ] Important design decisions are documented.
- [ ] Known limitations or intentional omissions are documented.

## Validation

<!-- Record exact checks and outcomes. Do not claim a check that did not run. -->

- [ ] `npm run build` passed
- [ ] `npm run lint` passed
- [ ] `git diff --check` passed
- [ ] Vue script syntax checks passed
- [ ] Existing routes and links were checked
- [ ] Mobile layout was checked
- [ ] Focus and hover states were checked
- [ ] GitHub Actions workflow passed

### Validation evidence

- GitHub Actions run: <!-- link -->
- Build result: <!-- passed / failed / unavailable -->
- Lint result: <!-- passed / failed / unavailable -->
- Additional checks: <!-- describe -->

## Repeatable workflow notes

<!-- Record reusable process details for future agent work. -->

- [ ] Branch naming and scope were documented.
- [ ] Validation commands and evidence were recorded.
- [ ] CI and deployment behavior were explained.
- [ ] PR review and merge requirements were identified.

## Follow-up

<!-- List intentional omissions, known limitations, or next steps. -->

- [ ] Follow-up work is listed, if any.
- [ ] No follow-up is needed.

## Reviewer checklist

- [ ] The PR matches the stated initiative.
- [ ] The change is focused and reviewable.
- [ ] Existing behavior was preserved unless intentionally changed.
- [ ] Validation evidence is accurate and complete.
- [ ] Required checks and approvals are complete.
- [ ] The PR is ready to merge into `master`.
