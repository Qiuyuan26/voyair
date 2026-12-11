# Branching, issues, and ticket workflow

Use this workflow for every change so work can be tracked, reviewed, and connected to the project plan.

## Using GitHub Issues

Use GitHub Issues as the team's source of truth for tasks and defects. Open the repository on GitHub, select **Issues**, then **New issue**. If issue forms are available, choose the matching form; otherwise use this structure:

```markdown
## Goal
What needs to be done, and why?

## Acceptance criteria
- [ ] Observable result the team can verify

## Scope and notes
Relevant screens, files, data, or dependencies.

## Blockers or questions
What needs clarification?
```

- Give the issue a short, specific title, such as `Add destination filter to flight search` or `Fix invalid return-date validation`.
- Create one issue per task or defect. Keep it small enough to assign and review; put unrelated work in separate issues.
- For a bug, include steps to reproduce, expected result, actual result, and screenshots or logs when useful. Do not include passwords, tokens, or private user data.
- The PM reviews new issues, adds the repository's agreed labels and priority, confirms acceptance criteria, and assigns the owner. Participants should not start unassigned work unless the PM asks them to.
- If GitHub Projects is set up, keep the issue's project status in sync with its progress. Otherwise, leave concise updates as issue comments.
- When work starts, move the issue to **In Progress** (if available) and comment with the branch name. If blocked, explain the blocker and the decision or help needed. When ready for review, link the pull request and move the issue to **Review** (if available).
- Close the issue after the approved pull request is merged and acceptance criteria are met. Use `Closes #<issue-number>` in the pull request description to close it automatically on merge. If work is deferred, leave it open and tell the PM rather than closing it.

## 1. Choose or request a ticket

- Check the repository issue tracker and the current sprint plan.
- Work only on an issue assigned to you. If no suitable ticket exists, propose one to the PM and wait for it to be created or approved and assigned.
- Confirm the issue has a clear goal, scope, and acceptance criteria. Ask the PM to clarify missing details before coding.
- Tell the PM when you start and update the issue if you become blocked or the scope changes.

## 2. Create a branch

Start from the latest agreed base branch (normally `main`) after syncing it:

```bash
git switch main
git pull origin main
git switch -c <type>/<issue-number>-short-description
```

Examples: `feat/42-flight-search` or `fix/57-date-validation`. Use the ticket number in the branch name. If your local GitHub remote or default branch differs, ask the PM which base to use.

## 3. Work and commit locally

- Keep changes limited to the assigned issue. Raise a separate issue for unrelated work.
- Commit to your feature branch, not directly to `main`:

```bash
git add <files>
git commit -m "#42 Add flight search filters"
```

- Review your own changes and follow the ticket's acceptance criteria.
- Update the issue with progress, decisions, and blockers.

## 4. Get approval before pushing

**Do not run `git push` until the Project Manager has explicitly approved that push.** Notify the PM which ticket and participant progress is ready, and provide the issue number, branch name, a summary of changes, and any checks or review completed. State clearly that you are waiting for approval to push, then wait for the PM's explicit approval in the team's agreed communication channel. Record the approval status in your weekly progress report. If changes are requested, make them locally, update the progress report, and ask again with the revised summary.

After approval, push your branch:

```bash
git push -u origin <your-branch-name>
```

Approval to push is not approval to merge. Follow the team's pull request review and merge process separately.

## 5. Open and finish a pull request

- Open a pull request from your branch to the agreed base branch and link the issue (for GitHub, use `Closes #<issue-number>` where appropriate).
- Describe what changed, how it meets acceptance criteria, and checks performed. Include screenshots for UI changes where useful.
- Request review from the PM or assigned reviewer. Address comments on your branch and update the issue.
- Merge only after the required review and PM/team approval. Confirm the issue is closed or update its status.

## Issue states

Use the repository's available labels and status fields. A practical flow is **Backlog → Ready → In Progress → Review → Done**. The PM manages priority and assignment. If work is blocked, record why and what decision or help is needed; do not silently leave the ticket stale.

## Closing a ticket

A ticket is ready to close when its acceptance criteria are met, the work is reviewed and merged under team policy, and any follow-up work has its own issue. Record relevant verification and link the pull request.



