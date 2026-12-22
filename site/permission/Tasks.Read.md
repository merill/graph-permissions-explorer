# Tasks.Read

> Allows the app to read the signed-in user’s tasks and task lists, including any shared with the user. Doesn't include permission to create, delete, or update anything.

Source: https://graphpermissions.merill.net/permission/Tasks.Read.html
Last changed: 2026-12-05 (4 APIs added)
Data checked: 2026-12-22

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read user's tasks and task lists
- Description: Allows the app to read the signed-in user’s tasks and task lists, including any shared with the user. Doesn't include permission to create, delete, or update anything.
- ID: f45671fb-e0fe-4b4b-be20-3d3ce43f1bcb
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (151)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/drive/root/createdByUser/planner/plans` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drive/root/createdbyuser/planner/tasks` | beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/planner/plans` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupPlannerPlan, Get-MgBetaGroupPlannerPlan |
| GET | `/groups/{id}/planner/plans_v2` | beta | Delegated | Delegated |  | Get-MgBetaGroupPlannerPlanV2 |
| GET | `/groups/{id}/planner/plans/delta` | beta | Delegated | Delegated |  | Get-MgBetaGroupPlannerPlanDelta |
| GET | `/me/events/{id}/attachments/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserEventAttachment |
| GET | `/me/events/{id}/attachments/{id}/$value` | beta | Delegated | Delegated |  |  |
| GET | `/me/mailFolders/{id}/messages/{id}?$expand=multiValueExtendedProperties($filter=ideq'{id}')` | beta | Delegated | Delegated |  | Get-MgBetaUserMailFolderMessage |
| GET | `/me/mailFolders/{id}/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/me/messages/{id}?$expand=multiValueExtendedProperties($filter=ideq'{id}')` | beta | Delegated | Delegated |  | Get-MgBetaUserMessage |
| GET | `/me/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/me/outlook/taskFolders` | beta | Delegated | Delegated |  | Get-MgBetaUserOutlookTaskFolder |
| GET | `/me/outlook/taskFolders/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserOutlookTaskFolder |
| GET | `/me/outlook/taskFolders/{id}/tasks` | beta | Delegated | Delegated |  | Get-MgBetaUserOutlookTaskFolderTask |
| GET | `/me/outlook/taskGroups` | beta | Delegated | Delegated |  | Get-MgBetaUserOutlookTaskGroup |
| GET | `/me/outlook/taskGroups/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserOutlookTaskGroup |
| GET | `/me/outlook/taskGroups/{id}/taskFolders` | beta | Delegated | Delegated |  | Get-MgBetaUserOutlookTaskGroupTaskFolder |
| GET | `/me/outlook/taskGroups/{id}/taskFolders/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserOutlookTaskGroupTaskFolder |
| GET | `/me/outlook/taskGroups/{id}/taskFolders/{id}/tasks` | beta | Delegated | Delegated |  | Get-MgBetaUserOutlookTaskGroupTaskFolderTask |
| GET | `/me/outlook/tasks` | beta | Delegated | Delegated |  | Get-MgBetaUserOutlookTask |
| GET | `/me/outlook/tasks/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserOutlookTask |
| GET | `/me/outlook/tasks/{id}/attachments` | beta | Delegated | Delegated |  | Get-MgBetaUserOutlookTaskAttachment |
| GET | `/me/planner` | beta | Delegated | Delegated |  | Get-MgBetaUserPlanner |
| GET | `/me/planner/all/delta` | beta | Delegated | Delegated |  | Get-MgBetaUserPlannerAllDelta |
| GET | `/me/planner/favoritePlans` | beta | Delegated | Delegated |  | Get-MgBetaUserPlannerFavoritePlan |
| GET | `/me/planner/myDayTasks` | beta | Delegated | Delegated |  | Get-MgBetaUserPlannerMyDayTask |
| GET | `/me/planner/plans` | v1.0, beta | Delegated | Delegated |  | Get-MgUserPlannerPlan, Get-MgBetaUserPlannerPlan |
| GET | `/me/planner/plans_v2` | beta | Delegated | Delegated |  |  |
| GET | `/me/planner/recentPlans` | beta | Delegated | Delegated |  | Get-MgBetaUserPlannerRecentPlan |
| GET | `/me/planner/tasks` | v1.0, beta | Delegated | Delegated |  | Get-MgUserPlannerTask, Get-MgBetaUserPlannerTask |
| GET | `/me/planner/tasks_v2` | beta | Delegated | Delegated |  |  |
| GET | `/me/planner/tasks/delta` | beta | Delegated | Delegated |  | Get-MgBetaUserPlannerTaskDelta |
| GET | `/me/tasks/alltasks/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/me/tasks/lists` | beta | Delegated | Delegated |  |  |
| GET | `/me/tasks/lists/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/me/tasks/lists/{id}/tasks` | beta | Delegated | Delegated |  |  |
| GET | `/me/tasks/lists/{id}/tasks/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/me/tasks/lists/{id}/tasks/{id}/checklistItems` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/tasks/lists/{id}/tasks/{id}/checklistitems/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/tasks/lists/{id}/tasks/{id}/linkedResources` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/tasks/lists/{id}/tasks/{id}/linkedResources/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/tasks/lists/{id}/tasks/delta` | beta | Delegated | Delegated |  |  |
| GET | `/me/tasks/lists/delta` | beta | Delegated | Delegated |  |  |
| GET | `/me/todo/lists` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoList, Get-MgBetaUserTodoList |
| GET | `/me/todo/lists/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoList, Get-MgBetaUserTodoList |
| DELETE | `/me/todo/lists/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserTodoList, Remove-MgBetaUserTodoList |
| GET | `/me/todo/lists/{id}/tasks` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTask, Get-MgBetaUserTodoTask |
| GET | `/me/todo/lists/{id}/tasks/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTask, Get-MgBetaUserTodoTask |
| GET | `/me/todo/lists/{id}/tasks/{id}/attachments` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskAttachment, Get-MgBetaUserTodoTaskAttachment |
| GET | `/me/todo/lists/{id}/tasks/{id}/attachments/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskAttachment, Get-MgBetaUserTodoTaskAttachment |
| GET | `/me/todo/lists/{id}/tasks/{id}/checklistItems` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskChecklistItem, Get-MgBetaUserTodoTaskChecklistItem |
| GET | `/me/todo/lists/{id}/tasks/{id}/checklistItems/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskChecklistItem, Get-MgBetaUserTodoTaskChecklistItem |
| GET | `/me/todo/lists/{id}/tasks/{id}/linkedResources` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskLinkedResource, Get-MgBetaUserTodoTaskLinkedResource |
| GET | `/me/todo/lists/{id}/tasks/{id}/linkedResources/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskLinkedResource, Get-MgBetaUserTodoTaskLinkedResource |
| GET | `/me/todo/lists/{id}/tasks/delta` | v1.0, beta | Delegated |  | Tasks.ReadWrite (Delegated) | Get-MgUserTodoTaskDelta, Get-MgBetaUserTodoTaskDelta |
| GET | `/planner/buckets` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerBucket, Get-MgBetaPlannerBucket |
| GET | `/planner/buckets/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerBucket, Get-MgBetaPlannerBucket |
| GET | `/planner/buckets/{id}/tasks` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerBucketTask, Get-MgBetaPlannerBucketTask |
| GET | `/planner/dependencies/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/planner/goals_v2/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/planner/goals/{id}` | beta | Delegated | Delegated |  | Get-MgBetaPlannerGoal |
| GET | `/planner/plans` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerPlan, Get-MgBetaPlannerPlan |
| GET | `/planner/plans_v2?$filter=container/containerTypeeq'{id}'andcontainer/containerIdeq'{id}'` | beta | Delegated | Delegated |  | Get-MgBetaPlannerPlanV2 |
| GET | `/planner/plans_v2/{id}` | beta | Delegated | Delegated |  | Get-MgBetaPlannerPlanV2 |
| GET | `/planner/plans_v2/{id}?$expand=planView($expand=categories)` | beta | Delegated | Delegated |  | Get-MgBetaPlannerPlanV2 |
| GET | `/planner/plans_v2/{id}/buckets` | beta | Delegated | Delegated |  | Get-MgBetaPlannerPlanV2Bucket |
| GET | `/planner/plans_v2/{id}/contexts` | beta | Delegated | Delegated |  | Get-MgBetaPlannerPlanV2Context |
| GET | `/planner/plans_v2/{id}/customFieldDefinitions` | beta | Delegated | Delegated |  | Get-MgBetaPlannerPlanV2CustomFieldDefinition |
| GET | `/planner/plans_v2/{id}/dependencies` | beta | Delegated | Delegated |  | Get-MgBetaPlannerPlanV2Dependency |
| GET | `/planner/plans_v2/{id}/goals` | beta | Delegated | Delegated |  | Get-MgBetaPlannerPlanV2Goal |
| GET | `/planner/plans_v2/{id}/historyItems` | beta | Delegated | Delegated |  | Get-MgBetaPlannerPlanV2HistoryItem |
| GET | `/planner/plans_v2/{id}/tasks` | beta | Delegated | Delegated |  | Get-MgBetaPlannerPlanV2Task |
| GET | `/planner/plans/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerPlan, Get-MgBetaPlannerPlan |
| GET | `/planner/plans/{id}/buckets` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerPlanBucket, Get-MgBetaPlannerPlanBucket |
| GET | `/planner/plans/{id}/buckets/delta` | beta | Delegated | Delegated |  |  |
| GET | `/planner/plans/{id}/dependencies` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/planner/plans/{id}/details` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerPlanDetail, Get-MgBetaPlannerPlanDetail |
| GET | `/planner/plans/{id}/getUsageRights` | beta | Delegated | Delegated |  | Get-MgBetaPlannerPlanUsageRights |
| GET | `/planner/plans/{id}/goals` | beta | Delegated | Delegated |  | Get-MgBetaPlannerPlanGoal |
| GET | `/planner/plans/{id}/historyItems` | beta | Delegated | Delegated |  | Get-MgBetaPlannerPlanHistoryItem |
| POST | `/planner/plans/{id}/moveToContainer` | beta | Delegated | Delegated |  | Move-MgBetaPlannerPlanToContainer |
| GET | `/planner/plans/{id}/tasks` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerPlanTask, Get-MgBetaPlannerPlanTask |
| GET | `/planner/rosters/{id}` | beta | Delegated | Delegated |  | Get-MgBetaPlannerRoster |
| GET | `/planner/rosters/{id}/members` | beta | Delegated | Delegated |  | Get-MgBetaPlannerRosterMember |
| GET | `/planner/rosters/{id}/members/{id}` | beta | Delegated | Delegated |  | Get-MgBetaPlannerRosterMember |
| GET | `/planner/rosters/{id}/plans` | beta | Delegated | Delegated |  | Get-MgBetaPlannerRosterPlan |
| GET | `/planner/rosters/{id}/plans/delta` | beta | Delegated | Delegated |  |  |
| GET | `/planner/tasks` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerTask, Get-MgBetaPlannerTask |
| GET | `/planner/tasks_v2` | beta | Delegated | Delegated |  | Get-MgBetaPlannerTaskV2 |
| GET | `/planner/tasks_v2/{id}` | beta | Delegated | Delegated |  | Get-MgBetaPlannerTaskV2 |
| GET | `/planner/tasks_v2/{id}/checklist` | beta | Delegated | Delegated |  | Get-MgBetaPlannerTaskV2Checklist |
| GET | `/planner/tasks_v2/{id}/links` | beta | Delegated | Delegated |  | Get-MgBetaPlannerTaskV2Link |
| GET | `/planner/tasks_v2/{id}/userAssignments` | beta | Delegated | Delegated |  | Get-MgBetaPlannerTaskV2UserAssignment |
| GET | `/planner/tasks/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerTask, Get-MgBetaPlannerTask |
| GET | `/planner/tasks/{id}/assignedToTaskBoardFormat` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerTaskAssignedToTaskBoardFormat, Get-MgBetaPlannerTaskAssignedToTaskBoardFormat |
| GET | `/planner/tasks/{id}/bucketTaskBoardFormat` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerTaskBucketTaskBoardFormat, Get-MgBetaPlannerTaskBucketTaskBoardFormat |
| GET | `/planner/tasks/{id}/details` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerTaskDetail, Get-MgBetaPlannerTaskDetail |
| GET | `/planner/tasks/{id}/messages` | beta | Delegated | Delegated |  | Get-MgBetaPlannerTaskMessage |
| GET | `/planner/tasks/{id}/progressTaskBoardFormat` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerTaskProgressTaskBoardFormat, Get-MgBetaPlannerTaskProgressTaskBoardFormat |
| GET | `/planner/tasks/delta` | beta | Delegated | Delegated |  | Get-MgBetaPlannerTaskDelta |
| GET | `/teams/{id}/channels/{id}/planner/plans` | beta | Delegated | Delegated |  | Get-MgBetaTeamChannelPlannerPlan |
| GET | `/teams/{id}/channels/{id}/planner/plans_v2` | beta | Delegated | Delegated |  | Get-MgBetaTeamChannelPlannerPlanV2 |
| GET | `/users/{id}/events/{id}/attachments/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserEventAttachment |
| GET | `/users/{id}/events/{id}/attachments/{id}/$value` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/messages/{id}?$expand=multiValueExtendedProperties($filter=ideq'{id}')` | beta | Delegated | Delegated |  | Get-MgBetaUserMessage |
| GET | `/users/{id}/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/users/{id}/outlook/taskFolders` | beta | Delegated | Delegated |  | Get-MgBetaUserOutlookTaskFolder |
| GET | `/users/{id}/outlook/taskFolders/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserOutlookTaskFolder |
| GET | `/users/{id}/outlook/taskFolders/{id}/tasks` | beta | Delegated | Delegated |  | Get-MgBetaUserOutlookTaskFolderTask |
| GET | `/users/{id}/outlook/taskGroups` | beta | Delegated | Delegated |  | Get-MgBetaUserOutlookTaskGroup |
| GET | `/users/{id}/outlook/taskGroups/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserOutlookTaskGroup |
| GET | `/users/{id}/outlook/taskGroups/{id}/taskFolders` | beta | Delegated | Delegated |  | Get-MgBetaUserOutlookTaskGroupTaskFolder |
| GET | `/users/{id}/outlook/taskGroups/{id}/taskFolders/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserOutlookTaskGroupTaskFolder |
| GET | `/users/{id}/outlook/taskGroups/{id}/taskFolders/{id}/tasks` | beta | Delegated | Delegated |  | Get-MgBetaUserOutlookTaskGroupTaskFolderTask |
| GET | `/users/{id}/outlook/tasks` | beta | Delegated | Delegated |  | Get-MgBetaUserOutlookTask |
| GET | `/users/{id}/outlook/tasks/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserOutlookTask |
| GET | `/users/{id}/outlook/tasks/{id}/attachments` | beta | Delegated | Delegated |  | Get-MgBetaUserOutlookTaskAttachment |
| GET | `/users/{id}/planner` | beta | Delegated | Delegated |  | Get-MgBetaUserPlanner |
| GET | `/users/{id}/planner/all/delta` | beta | Delegated | Delegated |  | Get-MgBetaUserPlannerAllDelta |
| GET | `/users/{id}/planner/favoritePlans` | beta | Delegated | Delegated |  | Get-MgBetaUserPlannerFavoritePlan |
| GET | `/users/{id}/planner/myDayTasks` | beta | Delegated | Delegated |  | Get-MgBetaUserPlannerMyDayTask |
| GET | `/users/{id}/planner/plans` | v1.0, beta | Delegated | Delegated |  | Get-MgUserPlannerPlan, Get-MgBetaUserPlannerPlan |
| GET | `/users/{id}/planner/plans_v2` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/planner/recentPlans` | beta | Delegated | Delegated |  | Get-MgBetaUserPlannerRecentPlan |
| GET | `/users/{id}/planner/rosterPlans` | beta | Delegated | Delegated |  | Get-MgBetaUserPlannerRosterPlan |
| GET | `/users/{id}/planner/tasks` | v1.0, beta | Delegated | Delegated |  | Get-MgUserPlannerTask, Get-MgBetaUserPlannerTask |
| GET | `/users/{id}/planner/tasks_v2` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/planner/tasks/delta` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaUserPlannerTaskDelta |
| GET | `/users/{id}/tasks/alltasks/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}/checklistItems` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}/checklistitems/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}/linkedResources` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}/linkedResources/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/delta` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists/delta` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/todo/lists` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoList, Get-MgBetaUserTodoList |
| GET | `/users/{id}/todo/lists/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoList, Get-MgBetaUserTodoList |
| DELETE | `/users/{id}/todo/lists/{id}` | v1.0 | Delegated | Delegated |  | Remove-MgUserTodoList |
| GET | `/users/{id}/todo/lists/{id}/tasks` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTask, Get-MgBetaUserTodoTask |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTask, Get-MgBetaUserTodoTask |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/attachments` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskAttachment, Get-MgBetaUserTodoTaskAttachment |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/attachments/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskAttachment, Get-MgBetaUserTodoTaskAttachment |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/checklistItems` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskChecklistItem, Get-MgBetaUserTodoTaskChecklistItem |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/checklistItems/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskChecklistItem, Get-MgBetaUserTodoTaskChecklistItem |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/linkedResources` | v1.0 | Delegated | Delegated |  | Get-MgUserTodoTaskLinkedResource |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/linkedResources/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskLinkedResource, Get-MgBetaUserTodoTaskLinkedResource |
| GET | `/users/{id}/todo/lists/{id}/tasks/delta` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskDelta, Get-MgBetaUserTodoTaskDelta |

## Data it exposes

- [attachment](https://learn.microsoft.com/graph/api/resources/attachment?view=graph-rest-1.0)
- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [basetasklist](https://learn.microsoft.com/graph/api/resources/basetasklist?view=graph-rest-1.0)
- [bucket](https://learn.microsoft.com/graph/api/resources/bucket?view=graph-rest-1.0)
- [calendar](https://learn.microsoft.com/graph/api/resources/calendar?view=graph-rest-1.0)
- [categoryDefinition](https://learn.microsoft.com/graph/api/resources/categorydefinition?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [checklistItem](https://learn.microsoft.com/graph/api/resources/checklistitem?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [contactFolder](https://learn.microsoft.com/graph/api/resources/contactfolder?view=graph-rest-1.0)
- [conversation](https://learn.microsoft.com/graph/api/resources/conversation?view=graph-rest-1.0)
- [conversationThread](https://learn.microsoft.com/graph/api/resources/conversationthread?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [eventMessage](https://learn.microsoft.com/graph/api/resources/eventmessage?view=graph-rest-1.0)
- [extended-properties-overview](https://learn.microsoft.com/graph/api/resources/extended-properties-overview?view=graph-rest-1.0)
- [fileAttachment](https://learn.microsoft.com/graph/api/resources/fileattachment?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [itemAttachment](https://learn.microsoft.com/graph/api/resources/itemattachment?view=graph-rest-1.0)
- [linkedResource](https://learn.microsoft.com/graph/api/resources/linkedresource?view=graph-rest-1.0)
- [linkedresource_v2](https://learn.microsoft.com/graph/api/resources/linkedresource_v2?view=graph-rest-1.0)
- [mailboxFolder](https://learn.microsoft.com/graph/api/resources/mailboxfolder?view=graph-rest-1.0)
- [mailboxItem](https://learn.microsoft.com/graph/api/resources/mailboxitem?view=graph-rest-1.0)
- [mailFolder](https://learn.microsoft.com/graph/api/resources/mailfolder?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [multiValueLegacyExtendedProperty](https://learn.microsoft.com/graph/api/resources/multivaluelegacyextendedproperty?view=graph-rest-1.0)
- [note](https://learn.microsoft.com/graph/api/resources/note?view=graph-rest-1.0)
- [outlooktask](https://learn.microsoft.com/graph/api/resources/outlooktask?view=graph-rest-1.0)
- [outlooktaskfolder](https://learn.microsoft.com/graph/api/resources/outlooktaskfolder?view=graph-rest-1.0)
- [outlooktaskgroup](https://learn.microsoft.com/graph/api/resources/outlooktaskgroup?view=graph-rest-1.0)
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
- [plannerTaskChatMessage](https://learn.microsoft.com/graph/api/resources/plannertaskchatmessage?view=graph-rest-1.0)
- [plannerTaskDetails](https://learn.microsoft.com/graph/api/resources/plannertaskdetails?view=graph-rest-1.0)
- [plannerUser](https://learn.microsoft.com/graph/api/resources/planneruser?view=graph-rest-1.0)
- [planUsageRight](https://learn.microsoft.com/graph/api/resources/planusageright?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [referenceAttachment](https://learn.microsoft.com/graph/api/resources/referenceattachment?view=graph-rest-1.0)
- [singleValueLegacyExtendedProperty](https://learn.microsoft.com/graph/api/resources/singlevaluelegacyextendedproperty?view=graph-rest-1.0)
- [task](https://learn.microsoft.com/graph/api/resources/task?view=graph-rest-1.0)
- [taskFileAttachment](https://learn.microsoft.com/graph/api/resources/taskfileattachment?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
