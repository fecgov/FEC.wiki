# Current State

## Data Team
- Merged view of 5 repos
- Pain points
    - Overload of issues - hard to discern what is committed for the sprint
    - High number of columns on board

## Legal Team
- Uses fec-eregs as "parent repo"
- Pain points
    - Actual PRs are not in fec-eregs repo so manual sync at end of sprint to close out issues.
    	- Lose out on "auto-issue-close" functionality when associated PR is merged

## Design Team
- Floats between Data and Legal Team dashboards, no central view of what data folks have to accomplish in the sprint

# Proposed State

## Goals
- Separate "roadmappy" "portfolio mgt" type needs from sprint dashboard type needs
- Provide visibility and insulation
- Address Design need for consolidated view of things to work on

## Mid Term

- Align on number of columns
    - New
    - Backlog (Ungroomed)
    - Ready (ToDo)
    - In Progress
    - Done
- Other columns
	- `Icebox` -- unsure why needed on top of backlog
	- `Waiting on Feedback` -- migrate to label
	- `Usability issues` -- migrate to the Design dashboard
	- `FEC Wishlist,	Prioritized, In Progress` -- migrate to FEC Repo
- Repos
	- `FEC`: 
        	- Becomes the high level theme (epic) tracker and portfolio tracker
            	- Can be used to house issues FEC needs to vet, discuss, prioritize
			- previous FEC wishlist/prioritized/in progress list is sanitized in conjunction with FEC.  Only when teams actually implement do those stories get moved to the child repos (and team dashboard).
			- "Theme" related labels should be epics in FEC
			- expose just how much of a backlog they need to better manage (and control feedback input)
        - In short, `FEC` becomes the roadmap/portfolio management repo and view
- Dashboards
	- Option 1:  Use Labels to flag which team is taking on a story
		- Labels : Data, Legal, Design
			- When viewing the dashboard, set the appropriate label filter to zoom into team's actual workstream for the sprint
		- By Using Label: 
			- Can have stories appear in multiple "dashboards"
			- When Agile BPA begins, there can be a new label for that "team" (if they don't operate with Team 2)
			- Risk of Label overload
			- Have to be disciplined in applying the team label
			- Unclear where the sub-epic would reside (but do we need sub epics?)
	- Option 2:  Create "dashboard repos"
		- Similar to what Legal team is doing with fec-eregs
		- Really only avoids label overload, but downfall of not having issues in the actual repo that is affected by it.
			- Lose "auto-issue-close" functionality when related PR is merged.
	- **Recommend Option 1**

## Long Term
- Leverage GH search and issue API to audit for issues that:
	- Do not have label
	- Aren't linked to Epics
	- Any other must haves for an issue

# Zenhub / Github Constraints and Tips
- When merging repos to view on a Zenhub board, the pipelines must be the same across repos.  During the initial merge, if two repos have different pipelines, a request to map columns is done.
- Labels are specific to repositories.  However, if the same label text/name is present in multiple repos; when Zenhub filters by label it will treat them as the same label.
- You can filter by selecting multiple labels (treated as AND)
- `Epic` is a label (that gets automatically attached to an Epic), so to view just epics in a repo, filter by that.