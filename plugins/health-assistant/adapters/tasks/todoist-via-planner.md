# Todoist via 8Hats Planner — Tasks Adapter

## Access

Health Assistant does NOT call Todoist directly. Tasks route through 8Hats Planner.

## Flow

1. GP formulates task recommendation in report
2. GP asks user: "Create task in Todoist?"
3. User confirms
4. GP outputs with Todoist-triggering keywords:
   "Create a Todoist task: [description]. Deadline: [date]."
5. 8Hats Planner detects keywords and routes to Todoist REST API

## Task Tracking

GP maintains `data/tasks-log.json` for follow-up:
- Recommended task → added with `status: open`
- Briefings check for tasks >7 days old
- User reports completion → GP marks `done`

## Conventions

- Always include deadline
- Link to problem list via `source_problem`
- Russian for task text
- Follow-up: 7d routine, 3d important, 1d urgent
