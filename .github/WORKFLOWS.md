# Common Workflows

Quick reference for common project management workflows in this repository.

## Creating a New Issue

1. Go to **Issues** tab → **New issue**
2. Choose the appropriate template:
   - **Bug Report** - for bugs
   - **Feature Request** - for new features
   - **Task** - for work items
3. Fill in all required fields
4. Select appropriate priority
5. Submit the issue

The issue will automatically get the `needs-triage` label.

## Triaging Issues

1. Review issues with `needs-triage` label
2. Verify the issue has enough information
3. Add appropriate labels:
   - Priority label (`priority: high`, etc.)
   - Project label (`project: A`, etc.)
   - Effort label (`effort: medium`, etc.)
4. Remove `needs-triage` label
5. Add to relevant GitHub Project board
6. Assign to a team member if known

## Working on an Issue

1. Assign yourself to the issue
2. Add `in-progress` label
3. Create a branch: `git checkout -b fix/issue-123` or `feature/issue-456`
4. Make your changes
5. Commit with clear messages
6. Push your branch

## Creating a Pull Request

1. Go to **Pull requests** → **New pull request**
2. Select your branch
3. Fill in the PR template:
   - Description of changes
   - Link to related issues using "Closes #123"
   - Check appropriate type of change
   - List changes made
   - Describe testing
   - Complete checklist
4. Submit PR

The PR will automatically get the `needs-review` label, and linked issues will get the `in-progress` label.

## Reviewing a Pull Request

1. Review the code changes
2. Test the changes locally if needed
3. Add review comments
4. Submit review:
   - **Approve** if changes look good
   - **Request changes** if issues found
   - **Comment** for questions
5. When approved, add `ready-to-merge` label

## Merging a Pull Request

1. Ensure PR has:
   - Approving review
   - All checks passing
   - No conflicts
   - `ready-to-merge` label
2. Click **Merge pull request**
3. Confirm the merge
4. Delete the branch

Linked issues will be automatically closed.

## Handling Blocked Work

1. Add `blocked` label to the issue
2. Add comment explaining:
   - What is blocking the work
   - What is needed to unblock
   - Who can help unblock
3. Remove `in-progress` label if applicable
4. Link to blocking issues using "Blocked by #123"
5. Update project board status to "Blocked"

## Sprint Planning

1. Review backlog in GitHub Project
2. Filter by priority and project
3. Estimate effort for unestimated items
4. Move items to "Ready" status
5. Assign items to team members
6. Set sprint/iteration field
7. Set due dates if applicable

## Weekly Review

1. Check all `blocked` items - can any be unblocked?
2. Review `in-progress` items - are they progressing?
3. Review `needs-review` PRs - can you help review?
4. Triage new `needs-triage` issues
5. Update priorities based on changing needs
6. Check due dates - what's coming up?
7. Archive completed work from last week

## Managing Multiple Projects

### Daily
- Check your assigned issues across all projects
- Update status of work in progress
- Flag blockers immediately

### Weekly
- Review each project's priority items
- Rebalance work across projects if needed
- Update project stakeholders on progress
- Plan next week's focus

### Monthly
- Review overall project health
- Adjust priorities based on business needs
- Archive completed milestones
- Plan upcoming milestones

## Using Labels Effectively

### For Filtering
```
# Find all high-priority bugs
label:"priority: high" label:bug is:open

# Find all Project A tasks
label:"project: A" label:task is:open

# Find all small effort items (quick wins)
label:"effort: small" is:open

# Find items that need triage
label:needs-triage is:open
```

### For Organization
- Apply labels immediately when creating issues
- Keep labels up to date as work progresses
- Use multiple labels to enable flexible filtering
- Remove outdated labels

## GitHub CLI Examples

```bash
# Create a new bug issue
gh issue create --template bug_report.yml

# List all high-priority open issues
gh issue list --label "priority: high"

# View issues assigned to you
gh issue list --assignee @me

# List all open PRs that need review
gh pr list --label needs-review

# Check out a PR locally for testing
gh pr checkout 123

# Create labels from the labels.yml file
# (requires github-label-sync or similar tool)
```

## Tips

- **Link Related Work**: Use issue references (#123) in commits, PRs, and comments
- **Be Descriptive**: Write clear titles and descriptions
- **Update Regularly**: Keep issue status current
- **Communicate**: Use comments to keep everyone informed
- **Close Stale Items**: Regularly review and close outdated issues
- **Use Projects**: Add issues to project boards for better visibility
- **Set Due Dates**: Help prioritize time-sensitive work
- **Estimate Effort**: Helps with capacity planning
- **Document Decisions**: Capture important decisions in issue comments
