# Getting Started with Project Management

Welcome! This repository is now equipped with comprehensive GitHub project management tools to help you organize and prioritize work across multiple projects.

## What's Been Set Up

✅ **Issue Templates** - Standardized forms for bugs, features, and tasks  
✅ **Pull Request Template** - Consistent PR format with checklists  
✅ **Label System** - Comprehensive labels for priority, status, project, and effort  
✅ **GitHub Actions** - Automation for labeling and tracking  
✅ **Documentation** - Guides for setup and workflows  

## Quick Start (5 Minutes)

### Step 1: Create Labels (One-Time Setup)
The label definitions are in `.github/labels.yml`. You have three options:

**Option A: Manual Creation** (Recommended for small repositories)
1. Go to repository **Settings** → **Labels**
2. Create labels based on `.github/labels.yml`
3. Use the name, color, and description from the file

**Option B: Using GitHub CLI**
```bash
# Install GitHub CLI if you haven't: https://cli.github.com/

# Navigate to repository
cd pepe-time-organiser

# Create each label (example for one label)
gh label create "priority: high" --color "ff6b6b" --description "High priority - should be addressed soon"

# Repeat for all labels in labels.yml
```

**Option C: Using Label Sync Tool**
```bash
# Install github-label-sync
npm install -g github-label-sync

# Sync labels from labels.yml
github-label-sync --access-token YOUR_GITHUB_TOKEN Pp-wveDev/pepe-time-organiser .github/labels.yml
```

### Step 2: Create a GitHub Project Board
1. Go to repository **Projects** tab
2. Click **New project**
3. Choose **Table** view
4. Name it "All Work" or "Main Board"
5. Follow the setup guide in [PROJECT_SETUP.md](PROJECT_SETUP.md)

### Step 3: Start Creating Issues
1. Go to **Issues** → **New issue**
2. Choose a template (Bug Report, Feature Request, or Task)
3. Fill in the form
4. Submit

The automation will automatically add the `needs-triage` label!

### Step 4: Organize Your First Issue
1. Add appropriate labels (priority, project, effort)
2. Remove `needs-triage` label
3. Add to your project board
4. Assign to yourself if you'll work on it

## Your First Workflow

Let's walk through a complete workflow:

### 1. Create a Task
- Click **New issue** → Choose **Task** template
- Title: "[TASK] Set up development environment"
- Fill in description and acceptance criteria
- Select "Project A" and "High" priority
- Submit

### 2. Triage the Task
- Add labels: `priority: high`, `project: A`, `effort: small`
- Remove `needs-triage`
- Add to your project board
- Set status to "Ready"

### 3. Start Working
- Assign yourself
- Add `in-progress` label
- Create a branch: `git checkout -b task/setup-dev-env`
- Do the work

### 4. Create a Pull Request
- Push your branch
- Create PR using the template
- Reference the issue: "Closes #1"
- Fill in all sections
- Submit

The automation will add `needs-review` and mark the issue as `in-progress`!

### 5. Merge and Complete
- After review and approval
- Merge the PR
- Issue automatically closes
- Task marked as complete in project

## Next Steps

### Customize for Your Projects
1. Update issue template `task.yml` with your actual project names
2. Update `labels.yml` with your project labels
3. Create project-specific views in GitHub Projects
4. Set up milestones for major releases or goals

### Learn More
- [PROJECT_SETUP.md](PROJECT_SETUP.md) - Detailed GitHub Projects setup
- [WORKFLOWS.md](WORKFLOWS.md) - Common workflows and examples
- [README.md](../README.md) - Overview of the project management system

### Explore Automation
The repository includes two workflow automations:
- `.github/workflows/auto-label.yml` - Automatically labels new issues and PRs
- `.github/workflows/issue-tracking.yml` - Updates issue status when PRs are opened

You can extend these or add more automations!

## Tips for Success

### Daily Habits
- ✅ Check your assigned issues each morning
- ✅ Update issue status as you work
- ✅ Flag blockers immediately
- ✅ Review open PRs that need your attention

### Weekly Habits
- ✅ Triage new issues
- ✅ Review and update priorities
- ✅ Plan next week's work
- ✅ Archive completed items
- ✅ Unblock blocked items if possible

### Monthly Habits
- ✅ Review overall project health
- ✅ Adjust long-term priorities
- ✅ Clean up stale issues
- ✅ Reflect on what's working and what's not

## Common Questions

**Q: How do I see all work for Project A?**  
A: Search issues with `label:"project: A" is:open` or create a filtered view in your GitHub Project.

**Q: How do I find quick wins?**  
A: Search for `label:"effort: small" is:open` to find tasks that take less than a day.

**Q: How do I prioritize across multiple projects?**  
A: Use the priority labels consistently and create a project board view sorted by priority that spans all projects.

**Q: What if I need different project names?**  
A: Edit `.github/ISSUE_TEMPLATE/task.yml` and `.github/labels.yml` to match your actual projects.

**Q: Can I add custom fields?**  
A: Yes! GitHub Projects v2 supports custom fields. See [PROJECT_SETUP.md](PROJECT_SETUP.md) for recommendations.

## Support

- 📖 Check the documentation in `.github/` folder
- 💬 Create a Discussion for questions
- 🐛 Create an issue (using the templates!) for problems
- 📝 Improve the documentation with PRs

## Success Metrics

Track these to measure effectiveness:

- **Triage Time**: How quickly new issues get triaged
- **Cycle Time**: Time from "In Progress" to "Done"
- **Blocked Items**: Number and duration of blocked items
- **Priority Distribution**: Balance of high vs low priority work
- **Project Balance**: Time spent across different projects

Happy organizing! 🎉
