# GitHub Projects Setup Guide

This guide will help you set up GitHub Projects (Projects v2) for managing work across multiple projects.

## Creating a New Project

1. Navigate to the repository's **Projects** tab
2. Click **New project**
3. Choose **Board** or **Table** layout (Table is recommended for multi-project management)
4. Give your project a descriptive name (e.g., "2025 Q1 Work", "Project A Tasks", "All Work")

## Recommended Custom Fields

Add these custom fields to help organize and prioritize work:

### 1. Status (Single Select)
- Backlog
- Ready
- In Progress
- In Review
- Blocked
- Done

### 2. Priority (Single Select)
- Critical
- High
- Medium
- Low

### 3. Project (Single Select)
- Project A
- Project B
- Project C
- General

### 4. Effort (Single Select)
- Small (< 1 day)
- Medium (1-3 days)
- Large (1 week)
- Extra Large (> 1 week)

### 5. Sprint/Iteration (Text or Number)
- Track which sprint or iteration this work belongs to

### 6. Start Date (Date)
- When work on this item begins

### 7. Due Date (Date)
- When this work should be completed

### 8. Team Member (Text)
- Who is assigned to this work

## Creating Useful Views

### View 1: By Project
- Group by: Project
- Sort by: Priority (descending)
- Filter: Status != Done

This gives you a clear view of all active work grouped by project.

### View 2: Current Sprint
- Filter: Sprint/Iteration = "Current Sprint Number"
- Group by: Status
- Sort by: Priority

Track progress on current sprint work.

### View 3: My Work
- Filter: Team Member = "Your Name"
- Group by: Status
- Sort by: Priority

See all work assigned to you.

### View 4: Priority Queue
- Filter: Status = Backlog OR Status = Ready
- Sort by: Priority (descending), then Effort (ascending)
- Layout: Table

Helps you decide what to work on next.

### View 5: Blocked Items
- Filter: Status = Blocked
- Sort by: Priority
- Layout: Table

Quickly identify and address blockers.

## Automation Workflows

GitHub Projects v2 supports automation. Set up these workflows:

### Auto-add to Project
1. Go to Project Settings → Workflows
2. Enable "Auto-add to project"
3. Configure to add all new issues and PRs from your repository

### Auto-archive Done Items
1. Enable "Auto-archive items"
2. Configure to archive items when Status = Done for 30 days

### Item Added Automation
When an item is added:
- Set Status to "Backlog"
- Set Priority based on issue labels

### Item Closed Automation
When an item is closed:
- Set Status to "Done"

### Pull Request Merged Automation
When a pull request is merged:
- Archive the item after 7 days

## Best Practices

### 1. Regular Triage
- Review "Backlog" items weekly
- Update priorities based on changing needs
- Move items to "Ready" when they have all necessary information

### 2. Sprint Planning
- Create a view filtered to current sprint
- Add capacity planning (sum of effort estimates)
- Review and adjust sprint scope as needed

### 3. Daily Updates
- Move items through Status as work progresses
- Update blockers immediately
- Add comments to issues for important updates

### 4. Multi-Project Management
- Use project labels and custom fields consistently
- Create separate views for each major project
- Use a master "All Work" project for portfolio visibility
- Create individual projects for focused work streams

### 5. Prioritization
- Use the priority labels consistently
- Review priorities during weekly planning
- Consider both urgency and impact
- Adjust based on dependencies

### 6. Effort Estimation
- Estimate at the beginning of planning
- Update if estimates were significantly off
- Use historical data to improve future estimates
- Break down extra-large items when possible

## Example Project Structure

```
Project: All Work (Main Board)
├── Views:
│   ├── All Items (default)
│   ├── Project A
│   ├── Project B
│   ├── Project C
│   ├── Current Sprint
│   ├── Backlog
│   └── Blocked
└── Automation:
    ├── Auto-add issues/PRs
    ├── Auto-archive done items
    └── Status updates

Project: Project A Deep Dive
├── Views:
│   ├── Roadmap (by milestone)
│   ├── Current Work
│   └── Completed
└── Focused on Project A only

Project: Sprint Planning
├── Views:
│   ├── Current Sprint
│   ├── Next Sprint
│   └── Backlog Grooming
└── Time-boxed work tracking
```

## Tips for Success

1. **Start Simple** - Don't create too many custom fields or views initially
2. **Be Consistent** - Use the same terminology and workflow across all projects
3. **Automate** - Let GitHub handle routine updates where possible
4. **Review Regularly** - Schedule weekly reviews of your project boards
5. **Adapt** - Adjust your system as you learn what works best for you
6. **Document** - Keep notes on what works and what doesn't
7. **Integrate** - Use issue references in commits and PRs to auto-link work

## Integration with Labels

The labels in this repository are designed to complement GitHub Projects:

- Use labels for filtering and quick visual identification
- Use project fields for detailed tracking and reporting
- Sync important information (priority, status) between labels and fields when needed
- Consider automation to keep labels and project fields in sync

## Resources

- [GitHub Projects Documentation](https://docs.github.com/en/issues/planning-and-tracking-with-projects)
- [Projects Best Practices](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/best-practices-for-projects)
- [Automating Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project)
