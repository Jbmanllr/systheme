# GitHub Issues

Track Systheme issues and specs in [Jbmanllr/systheme](https://github.com/Jbmanllr/systheme/issues). Use `gh` from this checkout.

Before creating the first issue of a session, run `gh repo view --json nameWithOwner`. If the result differs from `Jbmanllr/systheme`, confirm the target with the user before writing. A fork can default to its upstream repository.

## Working with issues

- To publish a spec or ticket, create an issue with `gh issue create --title "..." --body-file -`. Use a quoted heredoc for multiline Markdown.
- To fetch a ticket and its discussion, run `gh issue view <n> --json number,title,body,labels,comments`.
- To list open issues, run `gh issue list --state open --json number,title,body,labels,comments`. Filter with `--label` or change `--state` as needed.
- To change labels, use `gh issue edit <n> --add-label "..."` or `--remove-label "..."`. Follow the [triage label mapping](triage-labels.md).
- To explain a decision, use `gh issue comment <n> --body "..."`. Post the explanation before running `gh issue close <n>` so it reaches the issue even if the issue is already closed.

## Sub-issues and blockers

Use GitHub’s native relationships. When splitting a spec, create blockers first.

- Add `--parent <parent>` when creating a child, or run `gh issue edit <parent> --add-sub-issue <child>` afterwards.
- Add `--blocked-by <n>,<n>` when creating a ticket, or run `gh issue edit <child> --add-blocked-by <blocker>` afterwards.
- Check open blockers with `gh api repos/{owner}/{repo}/issues/<n> --jq .issue_dependencies_summary.blocked_by`. A ticket is unblocked when every blocker is closed.

If the installed CLI lacks these flags, use `gh api --method POST repos/{owner}/{repo}/issues/<parent>/sub_issues -F sub_issue_id=<child-id>` or `gh api --method POST repos/{owner}/{repo}/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-id>`. Get the numeric database ID of the child or blocker with `gh api repos/{owner}/{repo}/issues/<n> --jq .id`.

If GitHub lacks these relationships, put `Part of #<parent>` and any `Blocked by: #<n>, #<n>` line at the top of the child’s body. Keep a task list of children in the parent and check each listed blocker before starting.

## Pull requests

**PRs as a request surface: no.**

Keep external pull requests out of the issue triage queue. Issues and pull requests share numbers. For an ambiguous reference, try `gh pr view <n>` first, then `gh issue view <n>`.

If this flag changes to `yes`, use the same states for external pull requests. Read the body, comments and changes with `gh pr view <n>`, `gh pr view <n> --comments` and `gh pr diff <n>`. Use `gh pr comment`, `gh pr edit` and `gh pr close` to act on a pull request.

## Wayfinding

Use one `wayfinder:map` issue for the notes, decisions so far and open questions. Link each ticket as a sub-issue with one type label from `wayfinder:research`, `wayfinder:prototype`, `wayfinder:grilling` or `wayfinder:task`. Keep triage labels off these issues.

1. Read the map’s children in order with `gh api --paginate repos/{owner}/{repo}/issues/<map>/sub_issues` or use the fallback task list. Take the first open, unassigned ticket with no open blockers.
2. Claim it with `gh issue edit <n> --add-assignee @me` before making other changes.
3. Comment with the answer, close the ticket and add a short summary and link to the map’s decisions.
