# pepe-time-organiser
This project will help me organise myself

## Project Management

This repository uses GitHub's project management features to organize and prioritize work across multiple projects.

### Issue Templates

We have three types of issue templates to help categorize and track different types of work:

1. **Bug Report** - For reporting bugs or issues
   - Use this when something isn't working as expected
   - Includes fields for steps to reproduce, expected vs actual behavior, and priority

2. **Feature Request** - For suggesting new features or enhancements
   - Use this when you have an idea for improvement
   - Includes fields for problem statement, proposed solution, alternatives, and priority

3. **Task** - For general work items and tasks
   - Use this for tracking specific pieces of work
   - Includes fields for project association, acceptance criteria, dependencies, priority, and effort estimation

### Labels

This repository uses a comprehensive labeling system to organize issues and pull requests:

#### Priority Labels
- `priority: critical` - Must be addressed immediately
- `priority: high` - Should be addressed soon
- `priority: medium` - Normal priority work
- `priority: low` - Can be addressed when time permits

#### Type Labels
- `bug` - Something isn't working
- `enhancement` - New feature or request
- `task` - General task or work item
- `documentation` - Documentation improvements
- `refactoring` - Code refactoring

#### Status Labels
- `needs-triage` - Needs to be reviewed and prioritized
- `in-progress` - Currently being worked on
- `blocked` - Blocked by dependencies
- `on-hold` - Work is paused
- `needs-review` - Awaiting review
- `ready-to-merge` - Approved and ready to merge

#### Project Labels
- `project: A` - Related to Project A
- `project: B` - Related to Project B
- `project: C` - Related to Project C

#### Effort Labels
- `effort: small` - Less than 1 day of work
- `effort: medium` - 1-3 days of work
- `effort: large` - About 1 week of work
- `effort: extra-large` - More than 1 week of work

### Workflow

1. **Create Issues** - Use the appropriate issue template to create new work items
2. **Label Issues** - Apply relevant labels for priority, type, project, and effort
3. **Organize with Projects** - Add issues to GitHub Projects for visual organization
4. **Track Progress** - Update issue status labels as work progresses
5. **Link PRs** - Reference issues in pull requests using `Closes #<issue-number>`
6. **Review** - Use the PR template to ensure all necessary information is included

### Using GitHub Projects

To maximize organization across multiple projects:

1. Go to the repository's **Projects** tab
2. Create a new Project (Projects v2 recommended)
3. Add relevant issues to the project board
4. Use custom fields to track additional metadata:
   - Sprint/Iteration
   - Team member assignment
   - Start/Due dates
5. Use views to filter by project, priority, or status
6. Set up automation to move items based on issue/PR status changes

### Tips for Multi-Project Management

- Use **project labels** (`project: A`, `project: B`, etc.) to quickly filter issues by project
- Create **GitHub Project boards** for each major initiative
- Use **milestones** to group related issues for releases or major features
- Leverage **saved searches** with label combinations to quickly find relevant work
- Set up **notifications** for specific labels to stay informed
- Use the **priority labels** consistently to help decide what to work on next

### Setting Up Labels

The label definitions are stored in `.github/labels.yml`. You can:
- Manually create these labels in the repository settings
- Use a tool like [github-label-sync](https://github.com/Financial-Times/github-label-sync) to sync them automatically
- Use GitHub CLI: `gh label create "<name>" --color "<color>" --description "<description>"`
