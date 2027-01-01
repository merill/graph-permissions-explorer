# Tasks.Read.All

> Allows the app to read all users’ tasks and task lists in your organization, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/Tasks.Read.All.html
Last changed: 2026-12-05 (3 APIs added)
Data checked: 2027-01-01

## Permission types

### Application

- Display name: Read all users’ tasks and tasklist
- Description: Allows the app to read all users’ tasks and task lists in your organization, without a signed-in user.
- ID: f10e1f91-74ed-437f-a6fd-d6ae88e26c1f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (89)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/drive/root/createdbyuser/planner/tasks` | beta | Application | Application |  |  |
| GET | `/groups/{id}/planner/plans` | v1.0, beta | Application | Application |  | Get-MgGroupPlannerPlan, Get-MgBetaGroupPlannerPlan |
| GET | `/groups/{id}/planner/plans_v2` | beta | Application | Application |  | Get-MgBetaGroupPlannerPlanV2 |
| GET | `/groups/{id}/planner/plans/delta` | beta | Application | Application |  | Get-MgBetaGroupPlannerPlanDelta |
| GET | `/me/mailFolders/{id}/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/me/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/me/planner` | beta | Application | Application |  | Get-MgBetaUserPlanner |
| GET | `/me/planner/myDayTasks` | beta | Application | Application |  | Get-MgBetaUserPlannerMyDayTask |
| GET | `/me/planner/tasks` | v1.0, beta | Application | Application |  | Get-MgUserPlannerTask, Get-MgBetaUserPlannerTask |
| GET | `/me/planner/tasks_v2` | beta | Application | Application |  |  |
| GET | `/me/planner/tasks/delta` | beta | Application | Application |  | Get-MgBetaUserPlannerTaskDelta |
| GET | `/me/tasks/lists/{id}/tasks/{id}/checklistitems/{id}` | v1.0, beta | Application | Application |  |  |
| GET | `/me/todo/lists` | v1.0, beta | Application | Application |  | Get-MgUserTodoList, Get-MgBetaUserTodoList |
| GET | `/me/todo/lists/{id}` | v1.0, beta | Application | Application |  | Get-MgUserTodoList, Get-MgBetaUserTodoList |
| GET | `/me/todo/lists/{id}/tasks` | v1.0, beta | Application | Application |  | Get-MgUserTodoTask, Get-MgBetaUserTodoTask |
| GET | `/me/todo/lists/{id}/tasks/{id}` | v1.0, beta | Application | Application |  | Get-MgUserTodoTask, Get-MgBetaUserTodoTask |
| GET | `/me/todo/lists/{id}/tasks/{id}/attachments` | v1.0, beta | Application | Application |  | Get-MgUserTodoTaskAttachment, Get-MgBetaUserTodoTaskAttachment |
| GET | `/me/todo/lists/{id}/tasks/{id}/attachments/{id}` | v1.0, beta | Application | Application |  | Get-MgUserTodoTaskAttachment, Get-MgBetaUserTodoTaskAttachment |
| GET | `/me/todo/lists/{id}/tasks/{id}/checklistItems` | v1.0, beta | Application | Application |  | Get-MgUserTodoTaskChecklistItem, Get-MgBetaUserTodoTaskChecklistItem |
| GET | `/me/todo/lists/{id}/tasks/{id}/checklistItems/{id}` | v1.0, beta | Application | Application |  | Get-MgUserTodoTaskChecklistItem, Get-MgBetaUserTodoTaskChecklistItem |
| GET | `/me/todo/lists/{id}/tasks/{id}/linkedResources` | v1.0, beta | Application | Application |  | Get-MgUserTodoTaskLinkedResource, Get-MgBetaUserTodoTaskLinkedResource |
| GET | `/me/todo/lists/{id}/tasks/{id}/linkedResources/{id}` | v1.0, beta | Application | Application |  | Get-MgUserTodoTaskLinkedResource, Get-MgBetaUserTodoTaskLinkedResource |
| GET | `/me/todo/lists/{id}/tasks/delta` | v1.0, beta | Application |  |  | Get-MgUserTodoTaskDelta, Get-MgBetaUserTodoTaskDelta |
| GET | `/me/todo/lists/delta` | v1.0, beta | Application | Application |  | Get-MgUserTodoListDelta, Get-MgBetaUserTodoListDelta |
| GET | `/planner/buckets` | v1.0, beta | Application | Application |  | Get-MgPlannerBucket, Get-MgBetaPlannerBucket |
| GET | `/planner/buckets/{id}` | v1.0, beta | Application | Application |  | Get-MgPlannerBucket, Get-MgBetaPlannerBucket |
| GET | `/planner/buckets/{id}/tasks` | v1.0, beta | Application | Application |  | Get-MgPlannerBucketTask, Get-MgBetaPlannerBucketTask |
| GET | `/planner/dependencies/{id}` | beta | Application | Application |  |  |
| GET | `/planner/goals_v2/{id}` | beta | Application | Application |  |  |
| GET | `/planner/goals/{id}` | beta | Application | Application |  | Get-MgBetaPlannerGoal |
| GET | `/planner/plans` | v1.0, beta | Application | Application |  | Get-MgPlannerPlan, Get-MgBetaPlannerPlan |
| GET | `/planner/plans_v2?$filter=container/containerTypeeq'{id}'andcontainer/containerIdeq'{id}'` | beta | Application | Application |  | Get-MgBetaPlannerPlanV2 |
| GET | `/planner/plans_v2/{id}` | beta | Application | Application |  | Get-MgBetaPlannerPlanV2 |
| GET | `/planner/plans_v2/{id}?$expand=planView($expand=categories)` | beta | Application | Application |  | Get-MgBetaPlannerPlanV2 |
| GET | `/planner/plans_v2/{id}/buckets` | beta | Application | Application |  | Get-MgBetaPlannerPlanV2Bucket |
| GET | `/planner/plans_v2/{id}/contexts` | beta | Application | Application |  | Get-MgBetaPlannerPlanV2Context |
| GET | `/planner/plans_v2/{id}/customFieldDefinitions` | beta | Application | Application |  | Get-MgBetaPlannerPlanV2CustomFieldDefinition |
| GET | `/planner/plans_v2/{id}/dependencies` | beta | Application | Application |  | Get-MgBetaPlannerPlanV2Dependency |
| GET | `/planner/plans_v2/{id}/goals` | beta | Application | Application |  | Get-MgBetaPlannerPlanV2Goal |
| GET | `/planner/plans_v2/{id}/historyItems` | beta | Application | Application |  | Get-MgBetaPlannerPlanV2HistoryItem |
| GET | `/planner/plans_v2/{id}/tasks` | beta | Application | Application |  | Get-MgBetaPlannerPlanV2Task |
| GET | `/planner/plans/{id}` | v1.0, beta | Application | Application |  | Get-MgPlannerPlan, Get-MgBetaPlannerPlan |
| GET | `/planner/plans/{id}/buckets` | v1.0, beta | Application | Application |  | Get-MgPlannerPlanBucket, Get-MgBetaPlannerPlanBucket |
| GET | `/planner/plans/{id}/buckets/delta` | beta | Application | Application |  |  |
| GET | `/planner/plans/{id}/dependencies` | v1.0, beta | Application | Application |  |  |
| GET | `/planner/plans/{id}/details` | v1.0, beta | Application | Application |  | Get-MgPlannerPlanDetail, Get-MgBetaPlannerPlanDetail |
| GET | `/planner/plans/{id}/goals` | beta | Application | Application |  | Get-MgBetaPlannerPlanGoal |
| GET | `/planner/plans/{id}/historyItems` | beta | Application | Application |  | Get-MgBetaPlannerPlanHistoryItem |
| POST | `/planner/plans/{id}/moveToContainer` | beta | Application | Application |  | Move-MgBetaPlannerPlanToContainer |
| GET | `/planner/plans/{id}/tasks` | v1.0, beta | Application | Application |  | Get-MgPlannerPlanTask, Get-MgBetaPlannerPlanTask |
| GET | `/planner/rosters/{id}` | beta | Application | Application |  | Get-MgBetaPlannerRoster |
| GET | `/planner/rosters/{id}/members` | beta | Application | Application |  | Get-MgBetaPlannerRosterMember |
| GET | `/planner/rosters/{id}/members/{id}` | beta | Application | Application |  | Get-MgBetaPlannerRosterMember |
| GET | `/planner/rosters/{id}/plans` | beta | Application | Application |  | Get-MgBetaPlannerRosterPlan |
| GET | `/planner/rosters/{id}/plans/delta` | beta | Application | Application |  |  |
| GET | `/planner/tasks` | v1.0, beta | Application | Application |  | Get-MgPlannerTask, Get-MgBetaPlannerTask |
| GET | `/planner/tasks_v2` | beta | Application | Application |  | Get-MgBetaPlannerTaskV2 |
| GET | `/planner/tasks_v2/{id}` | beta | Application | Application |  | Get-MgBetaPlannerTaskV2 |
| GET | `/planner/tasks_v2/{id}/checklist` | beta | Application | Application |  | Get-MgBetaPlannerTaskV2Checklist |
| GET | `/planner/tasks_v2/{id}/links` | beta | Application | Application |  | Get-MgBetaPlannerTaskV2Link |
| GET | `/planner/tasks_v2/{id}/userAssignments` | beta | Application | Application |  | Get-MgBetaPlannerTaskV2UserAssignment |
| GET | `/planner/tasks/{id}` | v1.0, beta | Application | Application |  | Get-MgPlannerTask, Get-MgBetaPlannerTask |
| GET | `/planner/tasks/{id}/assignedToTaskBoardFormat` | v1.0, beta | Application | Application |  | Get-MgPlannerTaskAssignedToTaskBoardFormat, Get-MgBetaPlannerTaskAssignedToTaskBoardFormat |
| GET | `/planner/tasks/{id}/bucketTaskBoardFormat` | v1.0, beta | Application | Application |  | Get-MgPlannerTaskBucketTaskBoardFormat, Get-MgBetaPlannerTaskBucketTaskBoardFormat |
| GET | `/planner/tasks/{id}/details` | v1.0, beta | Application | Application |  | Get-MgPlannerTaskDetail, Get-MgBetaPlannerTaskDetail |
| GET | `/planner/tasks/{id}/progressTaskBoardFormat` | v1.0, beta | Application | Application |  | Get-MgPlannerTaskProgressTaskBoardFormat, Get-MgBetaPlannerTaskProgressTaskBoardFormat |
| GET | `/planner/tasks/delta` | beta | Application | Application |  | Get-MgBetaPlannerTaskDelta |
| GET | `/teams/{id}/channels/{id}/planner/plans` | beta | Application | Application |  | Get-MgBetaTeamChannelPlannerPlan |
| GET | `/teams/{id}/channels/{id}/planner/plans_v2` | beta | Application | Application |  | Get-MgBetaTeamChannelPlannerPlanV2 |
| GET | `/users/{id}/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/users/{id}/planner` | beta | Application | Application |  | Get-MgBetaUserPlanner |
| GET | `/users/{id}/planner/myDayTasks` | beta | Application | Application |  | Get-MgBetaUserPlannerMyDayTask |
| GET | `/users/{id}/planner/rosterPlans` | beta | Application | Application |  | Get-MgBetaUserPlannerRosterPlan |
| GET | `/users/{id}/planner/tasks` | v1.0, beta | Application | Application |  | Get-MgUserPlannerTask, Get-MgBetaUserPlannerTask |
| GET | `/users/{id}/planner/tasks_v2` | beta | Application | Application |  |  |
| GET | `/users/{id}/planner/tasks/delta` | v1.0, beta | Application | Application |  | Get-MgBetaUserPlannerTaskDelta |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}/checklistitems/{id}` | v1.0, beta | Application | Application |  |  |
| GET | `/users/{id}/todo/lists` | v1.0, beta | Application | Application |  | Get-MgUserTodoList, Get-MgBetaUserTodoList |
| GET | `/users/{id}/todo/lists/{id}` | v1.0, beta | Application | Application |  | Get-MgUserTodoList, Get-MgBetaUserTodoList |
| GET | `/users/{id}/todo/lists/{id}/tasks` | v1.0, beta | Application | Application |  | Get-MgUserTodoTask, Get-MgBetaUserTodoTask |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}` | v1.0, beta | Application | Application |  | Get-MgUserTodoTask, Get-MgBetaUserTodoTask |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/attachments` | v1.0, beta | Application | Application |  | Get-MgUserTodoTaskAttachment, Get-MgBetaUserTodoTaskAttachment |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/attachments/{id}` | v1.0, beta | Application | Application |  | Get-MgUserTodoTaskAttachment, Get-MgBetaUserTodoTaskAttachment |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/checklistItems` | v1.0, beta | Application | Application |  | Get-MgUserTodoTaskChecklistItem, Get-MgBetaUserTodoTaskChecklistItem |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/checklistItems/{id}` | v1.0, beta | Application | Application |  | Get-MgUserTodoTaskChecklistItem, Get-MgBetaUserTodoTaskChecklistItem |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/linkedResources` | v1.0 | Application | Application |  | Get-MgUserTodoTaskLinkedResource |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/linkedResources/{id}` | v1.0, beta | Application | Application |  | Get-MgUserTodoTaskLinkedResource, Get-MgBetaUserTodoTaskLinkedResource |
| GET | `/users/{id}/todo/lists/{id}/tasks/delta` | v1.0, beta | Application | Application |  | Get-MgUserTodoTaskDelta, Get-MgBetaUserTodoTaskDelta |
| GET | `/users/{id}/todo/lists/delta` | v1.0, beta | Application | Application |  | Get-MgUserTodoListDelta, Get-MgBetaUserTodoListDelta |

## Data it exposes

- [bucket](https://learn.microsoft.com/graph/api/resources/bucket?view=graph-rest-1.0)
- [calendar](https://learn.microsoft.com/graph/api/resources/calendar?view=graph-rest-1.0)
- [categoryDefinition](https://learn.microsoft.com/graph/api/resources/categorydefinition?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [checklistItem](https://learn.microsoft.com/graph/api/resources/checklistitem?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [contactFolder](https://learn.microsoft.com/graph/api/resources/contactfolder?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [extended-properties-overview](https://learn.microsoft.com/graph/api/resources/extended-properties-overview?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [linkedResource](https://learn.microsoft.com/graph/api/resources/linkedresource?view=graph-rest-1.0)
- [mailboxFolder](https://learn.microsoft.com/graph/api/resources/mailboxfolder?view=graph-rest-1.0)
- [mailboxItem](https://learn.microsoft.com/graph/api/resources/mailboxitem?view=graph-rest-1.0)
- [mailFolder](https://learn.microsoft.com/graph/api/resources/mailfolder?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [note](https://learn.microsoft.com/graph/api/resources/note?view=graph-rest-1.0)
- [outlooktask](https://learn.microsoft.com/graph/api/resources/outlooktask?view=graph-rest-1.0)
- [outlooktaskfolder](https://learn.microsoft.com/graph/api/resources/outlooktaskfolder?view=graph-rest-1.0)
- [plan](https://learn.microsoft.com/graph/api/resources/plan?view=graph-rest-1.0)
- [planner-overview](https://learn.microsoft.com/graph/api/resources/planner-overview?view=graph-rest-1.0)
- [plannerAssignedToTaskBoardTaskFormat](https://learn.microsoft.com/graph/api/resources/plannerassignedtotaskboardtaskformat?view=graph-rest-1.0)
- [plannerBucket](https://learn.microsoft.com/graph/api/resources/plannerbucket?view=graph-rest-1.0)
- [plannerBucketTaskBoardTaskFormat](https://learn.microsoft.com/graph/api/resources/plannerbuckettaskboardtaskformat?view=graph-rest-1.0)
- [plannerGoal](https://learn.microsoft.com/graph/api/resources/plannergoal?view=graph-rest-1.0)
- [plannerHistoryItem](https://learn.microsoft.com/graph/api/resources/plannerhistoryitem?view=graph-rest-1.0)
- [plannerPlan](https://learn.microsoft.com/graph/api/resources/plannerplan?view=graph-rest-1.0)
- [plannerPlanContainer](https://learn.microsoft.com/graph/api/resources/plannerplancontainer?view=graph-rest-1.0)
- [plannerPlanDetails](https://learn.microsoft.com/graph/api/resources/plannerplandetails?view=graph-rest-1.0)
- [plannerProgressTaskBoardTaskFormat](https://learn.microsoft.com/graph/api/resources/plannerprogresstaskboardtaskformat?view=graph-rest-1.0)
- [plannerRoster](https://learn.microsoft.com/graph/api/resources/plannerroster?view=graph-rest-1.0)
- [plannerRosterMember](https://learn.microsoft.com/graph/api/resources/plannerrostermember?view=graph-rest-1.0)
- [plannerTask](https://learn.microsoft.com/graph/api/resources/plannertask?view=graph-rest-1.0)
- [plannerTaskDetails](https://learn.microsoft.com/graph/api/resources/plannertaskdetails?view=graph-rest-1.0)
- [plannerUser](https://learn.microsoft.com/graph/api/resources/planneruser?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [singleValueLegacyExtendedProperty](https://learn.microsoft.com/graph/api/resources/singlevaluelegacyextendedproperty?view=graph-rest-1.0)
- [task](https://learn.microsoft.com/graph/api/resources/task?view=graph-rest-1.0)
- [taskFileAttachment](https://learn.microsoft.com/graph/api/resources/taskfileattachment?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
