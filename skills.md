# Portfolio Feature Development Skill

Use this process for future portfolio changes that should be implemented on a feature branch, validated by GitHub Actions, and reviewed through a pull request.

## When to use

Use this workflow when the requested work:

- Changes the portfolio or repository behavior
- Requires review before merging into `master`
- Should be validated by the existing GitHub Actions workflow
- Needs a clear record of the initiative, implementation, validation, and follow-up

## 1. Confirm the requested outcome

Before editing:

- [ ] Restate the requested outcome in one sentence.
- [ ] Identify the files or repository areas that will change.
- [ ] Identify existing behavior that must remain unchanged.
- [ ] Ask for clarification only when a required decision cannot be made safely from the repository.

## 2. Prepare a feature branch

Start from the latest `master`:

```bash
git fetch origin master
git switch master
git pull --ff-only origin master
git switch -c feature/<short-descriptive-name>
```

Branch naming:

- Use `feature/<short-descriptive-name>`
- Keep names lowercase and hyphen-separated
- Describe the change, not the person or date

Examples:

- `feature/skills-pr-template`
- `feature/reorg-tabs`
- `feature/agent-case-study`

## 3. Implement the change

- [ ] Keep the change focused on one initiative.
- [ ] Follow existing Vue, CSS, Markdown, and repository conventions.
- [ ] Preserve existing routes, URLs, repository links, and public behavior unless the request explicitly changes them.
- [ ] Use the smallest complete change that satisfies the request.
- [ ] Do not modify unrelated files or revert unrelated work.
- [ ] Use `apply_patch` for manual file edits.

When a change has several parts, complete them coherently:

1. Establish the required structure or data.
2. Apply the implementation.
3. Update directly related documentation.
4. Verify the result.

## 4. Validate before committing

Run the smallest relevant checks first, then escalate when needed.

For this Vue portfolio:

```bash
npm run build
npm run lint
git diff --check
```

Also verify:

- [ ] Existing routes still resolve.
- [ ] Navigation and links still target the correct pages.
- [ ] Mobile layout remains usable.
- [ ] Focus and hover states remain visible.
- [ ] Markdown and template syntax are valid.
- [ ] No secrets, credentials, generated output, or unrelated files are included.

If dependencies are unavailable, do not silently skip validation. Record the missing prerequisite and use the repository's GitHub Actions workflow as the authoritative validation path.

## 5. Review the diff

Before committing:

- [ ] Read the complete diff, not only the changed file list.
- [ ] Confirm the change matches the requested outcome.
- [ ] Remove debug output, temporary files, and accidental changes.
- [ ] Confirm the commit contains only files related to the feature.
- [ ] Confirm the PR description can explain the initiative, implementation, validation, and follow-up.

## 6. Commit the feature

Use a concise, descriptive commit message:

```bash
git add <related-files>
git commit -m "<short descriptive message>"
```

Include the required Copilot trailer when the change was authored with Copilot:

```text
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
```

Commit guidance:

- One logical feature per commit when possible
- No generated build output unless it is intentionally tracked
- No unrelated refactoring

## 7. Push and trigger CI

Push the feature branch:

```bash
git push -u origin feature/<short-descriptive-name>
```

Confirm:

- [ ] The remote branch exists.
- [ ] The pushed commit SHA matches the local commit.
- [ ] The repository's `Build and deploy` workflow was triggered.
- [ ] The workflow completed successfully before merge.

The workflow currently validates feature branches and pull requests with the `build` job. Deployment remains restricted to `master`.

## 8. Open a pull request

Create a pull request from the feature branch to `master`.

Use `.github/pull_request_template.md` and complete every applicable checkbox.

The PR description must include:

- **Initiative:** why the change exists
- **What changed:** the visible and technical changes
- **How it was completed:** the implementation and validation sequence
- **Validation:** exact commands, workflow run, and outcomes
- **Repeatable workflow notes:** reusable process details
- **Follow-up:** known next steps or intentional omissions

Do not claim validation that did not occur. If a check was unavailable, say so explicitly.

## 9. Review and merge

Before merging:

- [ ] CI is green.
- [ ] Review feedback has been addressed.
- [ ] Required repository checks or approvals are complete.
- [ ] The PR description accurately reflects the final diff.
- [ ] The merge target is `master`.
- [ ] No unrelated changes are included.

Merge only after all required checks and review requirements are satisfied.

## 10. Record the completion

After the PR is created or merged:

- [ ] Record the PR URL in the task result.
- [ ] Note the PR number and title.
- [ ] Link the successful GitHub Actions run.
- [ ] Report any intentional omissions or follow-up work.

## Definition of done

A feature is complete when:

- [ ] The requested outcome is implemented.
- [ ] Existing behavior was preserved unless intentionally changed.
- [ ] Relevant validation passed or unavailable checks were disclosed.
- [ ] The feature branch is pushed.
- [ ] The GitHub Actions workflow ran for the branch.
- [ ] A structured pull request exists.
- [ ] Required review and merge protections are satisfied.

