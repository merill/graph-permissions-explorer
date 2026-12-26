# Tasks.ReadWrite.All

> Allows the app to create, read, update and delete all users’ tasks and task lists in your organization, without a signed-in user

Source: https://graphpermissions.merill.net/permission/Tasks.ReadWrite.All.html
Last changed: 2026-12-05 (8 APIs added)
Data checked: 2026-12-26

## Permission types

### Application

- Display name: Read and write all users’ tasks and tasklists
- Description: Allows the app to create, read, update and delete all users’ tasks and task lists in your organization, without a signed-in user
- ID: 44e666d1-d276-445b-a5fc-8815eeb81d55
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)


## APIs (206)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/admin/exchange/mailboxes/{id}/folders` | v1.0, beta | Application |  | MailboxFolder.ReadWrite.All (Application) |  |
| DELETE | `/administrativeUnits/{id}/extensions/{id}` | beta | Application |  | Mail.ReadWrite (Application) | Remove-MgBetaAdministrativeUnitExtension |
| GET | `/devices/{id}/extensions/{id}` | v1.0 | Application |  | Mail.Read (Application) | Get-MgDeviceExtension |
| PATCH | `/devices/{id}/extensions/{id}` | v1.0 | Application |  | Mail.ReadWrite (Application) | Update-MgDeviceExtension |
| DELETE | `/devices/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Remove-MgBetaDeviceExtension, Remove-MgDeviceExtension |
| DELETE | `/drive/items/{id}/extensions/{id}` | beta | Application |  | Mail.ReadWrite (Application) |  |
| GET | `/drive/root/createdbyuser/planner/tasks` | beta | Application |  | Tasks.Read.All (Application) |  |
| POST | `/groups/{id}/conversations` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | New-MgGroupConversation, New-MgBetaGroupConversation |
| POST | `/groups/{id}/conversations/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Application |  | Group-Conversation.ReadWrite.All (Application) | Invoke-MgReplyGroupConversationThreadPost, Invoke-MgBetaReplyGroupConversationThreadPost |
| POST | `/groups/{id}/conversations/{id}/threads/{id}/reply` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Invoke-MgReplyGroupConversationThread, Invoke-MgBetaReplyGroupConversationThread |
| POST | `/groups/{id}/events` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | New-MgGroupEvent, New-MgBetaGroupEvent |
| GET | `/groups/{id}/events/{id}/extensions/{id}` | v1.0 | Application |  | Mail.Read (Application) | Get-MgGroupEventExtension |
| PATCH | `/groups/{id}/events/{id}/extensions/{id}` | v1.0 | Application |  | Mail.ReadWrite (Application) | Update-MgGroupEventExtension |
| DELETE | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Remove-MgBetaGroupEventExtension, Remove-MgGroupEventExtension |
| GET | `/groups/{id}/extensions/{id}` | v1.0 | Application |  | Mail.Read (Application) | Get-MgGroupExtension |
| PATCH | `/groups/{id}/extensions/{id}` | v1.0 | Application |  | Mail.ReadWrite (Application) | Update-MgGroupExtension |
| DELETE | `/groups/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Remove-MgBetaGroupExtension, Remove-MgGroupExtension |
| GET | `/groups/{id}/planner/plans` | v1.0, beta | Application |  | Tasks.Read.All (Application) | Get-MgGroupPlannerPlan, Get-MgBetaGroupPlannerPlan |
| GET | `/groups/{id}/planner/plans_v2` | beta | Application |  | Tasks.Read.All (Application) | Get-MgBetaGroupPlannerPlanV2 |
| POST | `/groups/{id}/threads` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | New-MgGroupThread, New-MgBetaGroupThread |
| GET | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0 | Application |  | Mail.Read (Application) | Get-MgGroupThreadPostExtension |
| PATCH | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0 | Application |  | Mail.ReadWrite (Application) | Update-MgGroupThreadPostExtension |
| DELETE | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Remove-MgBetaGroupThreadPostExtension, Remove-MgGroupThreadPostExtension |
| POST | `/groups/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Application |  | Group-Conversation.ReadWrite.All (Application) | Invoke-MgReplyGroupThreadPost, Invoke-MgBetaReplyGroupThreadPost |
| POST | `/groups/{id}/threads/{id}/reply` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Invoke-MgReplyGroupThread, Invoke-MgBetaReplyGroupThread |
| POST | `/me/calendars` | v1.0, beta | Application |  | Calendars.ReadWrite (Application) | New-MgUserCalendar, New-MgBetaUserCalendar |
| POST | `/me/contactFolders` | v1.0, beta | Application |  | Contacts.ReadWrite (Application) | New-MgUserContactFolder, New-MgBetaUserContactFolder |
| POST | `/me/contacts` | v1.0, beta | Application |  | Contacts.ReadWrite (Application) | New-MgUserContact, New-MgBetaUserContact |
| POST | `/me/events` | v1.0, beta | Application |  | Calendars.ReadWrite (Application) | New-MgUserEvent, New-MgBetaUserEvent |
| DELETE | `/me/extensions/{id}` | v1.0 | Application |  | Mail.ReadWrite (Application) | Remove-MgUserExtension |
| POST | `/me/mailFolders` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | New-MgUserMailFolder, New-MgBetaUserMailFolder |
| POST | `/me/mailFolders/{id}/messages` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | New-MgUserMailFolderMessage, New-MgBetaUserMailFolderMessage |
| POST | `/me/messages` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | New-MgUserMessage, New-MgBetaUserMessage |
| POST | `/me/notes` | v1.0, beta | Application |  | Mail.ReadWrite (Application) |  |
| POST | `/me/outlook/taskFolders` | beta | Application |  | Mail.ReadWrite (Application) | New-MgBetaUserOutlookTaskFolder |
| POST | `/me/outlook/taskFolders/{id}/tasks` | beta | Application |  | Mail.ReadWrite (Application) | New-MgBetaUserOutlookTaskFolderTask |
| POST | `/me/outlook/taskGroups/{id}/taskFolders` | beta | Application |  | Mail.ReadWrite (Application) | New-MgBetaUserOutlookTaskGroupTaskFolder |
| POST | `/me/outlook/taskGroups/{id}/taskFolders/{id}/tasks` | beta | Application |  | Mail.ReadWrite (Application) | New-MgBetaUserOutlookTaskGroupTaskFolderTask |
| POST | `/me/outlook/tasks` | beta | Application |  | Mail.ReadWrite (Application) | New-MgBetaUserOutlookTask |
| GET | `/me/planner` | beta | Application |  | Tasks.Read.All (Application) | Get-MgBetaUserPlanner |
| GET | `/me/planner/myDayTasks` | beta | Application |  | Tasks.Read.All (Application) | Get-MgBetaUserPlannerMyDayTask |
| GET | `/me/planner/tasks` | v1.0, beta | Application |  | Tasks.Read.All (Application) | Get-MgUserPlannerTask, Get-MgBetaUserPlannerTask |
| GET | `/me/planner/tasks_v2` | beta | Application |  | Tasks.Read.All (Application) |  |
| POST | `/me/todo/lists` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | New-MgUserTodoList, New-MgBetaUserTodoList |
| POST | `/me/todo/lists?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Application |  | Mail.ReadWrite (Application) | New-MgBetaUserTodoList |
| PATCH | `/me/todo/lists/{id}` | beta | Application | Application |  | Update-MgBetaUserTodoList |
| DELETE | `/me/todo/lists/{id}` | beta | Application | Application |  | Remove-MgBetaUserTodoList |
| DELETE | `/me/todo/lists/{id}/extensions/{id}` | v1.0 | Application |  | Mail.ReadWrite (Application) | Remove-MgUserTodoListExtension |
| POST | `/me/todo/lists/{id}/tasks` | v1.0, beta | Application | Application |  | New-MgUserTodoListTask, New-MgBetaUserTodoListTask |
| POST | `/me/todo/lists/{id}/tasks?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Application |  | Mail.ReadWrite (Application) | New-MgBetaUserTodoListTask |
| PATCH | `/me/todo/lists/{id}/tasks/{id}` | v1.0, beta | Application | Application |  | Update-MgUserTodoListTask, Update-MgBetaUserTodoListTask |
| DELETE | `/me/todo/lists/{id}/tasks/{id}` | beta | Application | Application |  | Remove-MgBetaUserTodoListTask |
| POST | `/me/todo/lists/{id}/tasks/{id}/checklistItems` | beta | Application | Application |  | New-MgBetaUserTodoListTaskChecklistItem |
| DELETE | `/me/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0 | Application |  | Mail.ReadWrite (Application) | Remove-MgUserTodoListTaskExtension |
| GET | `/me/todo/lists/{id}/tasks/{id}/linkedResources` | beta | Application |  | Tasks.Read.All (Application) | Get-MgBetaUserTodoTaskLinkedResource |
| POST | `/me/todo/lists/{id}/tasks/{id}/linkedResources` | beta | Application | Application |  |  |
| GET | `/me/todo/lists/{id}/tasks/delta` | v1.0, beta | Application | Application |  | Get-MgUserTodoTaskDelta, Get-MgBetaUserTodoTaskDelta |
| GET | `/me/todo/lists/delta` | v1.0, beta | Application |  | Tasks.Read.All (Application) | Get-MgUserTodoListDelta, Get-MgBetaUserTodoListDelta |
| GET | `/organization/{id}/extensions/{id}` | v1.0 | Application |  | Mail.Read (Application) | Get-MgOrganizationExtension |
| PATCH | `/organization/{id}/extensions/{id}` | v1.0 | Application |  | Mail.ReadWrite (Application) | Update-MgOrganizationExtension |
| DELETE | `/organization/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Remove-MgOrganizationExtension, Remove-MgBetaOrganizationExtension |
| GET | `/planner/buckets` | v1.0, beta | Application | Application |  | Get-MgPlannerBucket, Get-MgBetaPlannerBucket |
| POST | `/planner/buckets` | v1.0, beta | Application | Application |  | New-MgPlannerBucket, New-MgBetaPlannerBucket |
| GET | `/planner/buckets/{id}` | v1.0, beta | Application | Application |  | Get-MgPlannerBucket, Get-MgBetaPlannerBucket |
| PATCH | `/planner/buckets/{id}` | v1.0, beta | Application | Application |  | Update-MgPlannerBucket, Update-MgBetaPlannerBucket |
| DELETE | `/planner/buckets/{id}` | v1.0, beta | Application | Application |  | Remove-MgPlannerBucket, Remove-MgBetaPlannerBucket |
| GET | `/planner/buckets/{id}/tasks` | v1.0, beta | Application |  | Tasks.Read.All (Application) | Get-MgPlannerBucketTask, Get-MgBetaPlannerBucketTask |
| GET | `/planner/dependencies` | beta | Application | Application |  |  |
| POST | `/planner/dependencies` | beta | Application | Application |  |  |
| GET | `/planner/dependencies/{id}` | beta | Application | Application |  |  |
| PATCH | `/planner/dependencies/{id}` | beta | Application | Application |  |  |
| DELETE | `/planner/dependencies/{id}` | beta | Application | Application |  |  |
| GET | `/planner/goals` | beta | Application | Application |  | Get-MgBetaPlannerGoal |
| POST | `/planner/goals` | beta | Application | Application |  | New-MgBetaPlannerGoal |
| POST | `/planner/goals_v2` | beta | Application | Application |  |  |
| GET | `/planner/goals_v2/{id}` | beta | Application |  | Tasks.Read.All (Application) |  |
| PATCH | `/planner/goals_v2/{id}` | beta | Application | Application |  |  |
| DELETE | `/planner/goals_v2/{id}` | beta | Application | Application |  |  |
| GET | `/planner/goals/{id}` | beta | Application | Application |  | Get-MgBetaPlannerGoal |
| PATCH | `/planner/goals/{id}` | beta | Application | Application |  | Update-MgBetaPlannerGoal |
| DELETE | `/planner/goals/{id}` | beta | Application | Application |  | Remove-MgBetaPlannerGoal |
| GET | `/planner/plans` | v1.0, beta | Application | Application |  | Get-MgPlannerPlan, Get-MgBetaPlannerPlan |
| POST | `/planner/plans` | v1.0, beta | Application | Application |  | New-MgPlannerPlan, New-MgBetaPlannerPlan |
| GET | `/planner/plans_v2/{id}` | beta | Application |  | Tasks.Read.All (Application) | Get-MgBetaPlannerPlanV2 |
| GET | `/planner/plans_v2/{id}?$expand=planView($expand=categories)` | beta | Application |  | Tasks.Read.All (Application) | Get-MgBetaPlannerPlanV2 |
| GET | `/planner/plans_v2/{id}/buckets` | beta | Application |  | Tasks.Read.All (Application) | Get-MgBetaPlannerPlanV2Bucket |
| GET | `/planner/plans_v2/{id}/dependencies` | beta | Application |  | Tasks.Read.All (Application) | Get-MgBetaPlannerPlanV2Dependency |
| GET | `/planner/plans_v2/{id}/goals` | beta | Application |  | Tasks.Read.All (Application) | Get-MgBetaPlannerPlanV2Goal |
| GET | `/planner/plans_v2/{id}/historyItems` | beta | Application |  | Tasks.Read.All (Application) | Get-MgBetaPlannerPlanV2HistoryItem |
| GET | `/planner/plans_v2/{id}/tasks` | beta | Application |  | Tasks.Read.All (Application) | Get-MgBetaPlannerPlanV2Task |
| GET | `/planner/plans/{id}` | v1.0, beta | Application | Application |  | Get-MgPlannerPlan, Get-MgBetaPlannerPlan |
| PATCH | `/planner/plans/{id}` | v1.0, beta | Application | Application |  | Update-MgPlannerPlan, Update-MgBetaPlannerPlan |
| DELETE | `/planner/plans/{id}` | v1.0, beta | Application | Application |  | Remove-MgPlannerPlan, Remove-MgBetaPlannerPlan |
| POST | `/planner/plans/{id}/archive` | beta | Application | Application |  | Invoke-MgBetaArchivePlannerPlan |
| GET | `/planner/plans/{id}/buckets` | v1.0, beta | Application |  | Tasks.Read.All (Application) | Get-MgPlannerPlanBucket, Get-MgBetaPlannerPlanBucket |
| GET | `/planner/plans/{id}/dependencies` | v1.0, beta | Application |  | Tasks.Read.All (Application) |  |
| GET | `/planner/plans/{id}/details` | v1.0, beta | Application | Application |  | Get-MgPlannerPlanDetail, Get-MgBetaPlannerPlanDetail |
| PATCH | `/planner/plans/{id}/details` | v1.0, beta | Application | Application |  | Update-MgPlannerPlanDetail, Update-MgBetaPlannerPlanDetail |
| POST | `/planner/plans/{id}/extendExpiry` | beta | Application | Application |  | Invoke-MgBetaExtendPlannerPlanExpiry |
| GET | `/planner/plans/{id}/goals` | beta | Application |  | Tasks.Read.All (Application) | Get-MgBetaPlannerPlanGoal |
| GET | `/planner/plans/{id}/historyItems` | beta | Application |  | Tasks.Read.All (Application) | Get-MgBetaPlannerPlanHistoryItem |
| POST | `/planner/plans/{id}/moveToContainer` | beta | Application |  | Tasks.Read.All (Application) | Move-MgBetaPlannerPlanToContainer |
| GET | `/planner/plans/{id}/tasks` | v1.0, beta | Application |  | Tasks.Read.All (Application) | Get-MgPlannerPlanTask, Get-MgBetaPlannerPlanTask |
| POST | `/planner/plans/{id}/unarchive` | beta | Application | Application |  | Invoke-MgBetaUnarchivePlannerPlan |
| POST | `/planner/rosters` | beta | Application | Application |  | New-MgBetaPlannerRoster |
| GET | `/planner/rosters/{id}` | beta | Application | Application |  | Get-MgBetaPlannerRoster |
| DELETE | `/planner/rosters/{id}` | beta | Application | Application |  | Remove-MgBetaPlannerRoster |
| POST | `/planner/rosters/{id}/assignSensitivityLabel` | beta | Application | Application |  | Set-MgBetaPlannerRosterSensitivityLabel |
| GET | `/planner/rosters/{id}/members` | beta | Application | Application |  | Get-MgBetaPlannerRosterMember |
| POST | `/planner/rosters/{id}/members` | beta | Application | Application |  | New-MgBetaPlannerRosterMember |
| GET | `/planner/rosters/{id}/members/{id}` | beta | Application | Application |  | Get-MgBetaPlannerRosterMember |
| DELETE | `/planner/rosters/{id}/members/{id}` | beta | Application | Application |  | Remove-MgBetaPlannerRosterMember |
| GET | `/planner/rosters/{id}/plans` | beta | Application |  | Tasks.Read.All (Application) | Get-MgBetaPlannerRosterPlan |
| GET | `/planner/tasks` | v1.0, beta | Application | Application |  | Get-MgPlannerTask, Get-MgBetaPlannerTask |
| POST | `/planner/tasks` | v1.0, beta | Application | Application |  | New-MgPlannerTask, New-MgBetaPlannerTask |
| GET | `/planner/tasks_v2/{id}` | beta | Application |  | Tasks.Read.All (Application) | Get-MgBetaPlannerTaskV2 |
| GET | `/planner/tasks/{id}` | v1.0, beta | Application | Application |  | Get-MgPlannerTask, Get-MgBetaPlannerTask |
| PATCH | `/planner/tasks/{id}` | v1.0, beta | Application | Application |  | Update-MgPlannerTask, Update-MgBetaPlannerTask |
| DELETE | `/planner/tasks/{id}` | v1.0, beta | Application | Application |  | Remove-MgPlannerTask, Remove-MgBetaPlannerTask |
| GET | `/planner/tasks/{id}/assignedToTaskBoardFormat` | v1.0, beta | Application | Application |  | Get-MgPlannerTaskAssignedToTaskBoardFormat, Get-MgBetaPlannerTaskAssignedToTaskBoardFormat |
| PATCH | `/planner/tasks/{id}/assignedToTaskBoardFormat` | v1.0, beta | Application | Application |  | Update-MgPlannerTaskAssignedToTaskBoardFormat, Update-MgBetaPlannerTaskAssignedToTaskBoardFormat |
| GET | `/planner/tasks/{id}/bucketTaskBoardFormat` | v1.0, beta | Application | Application |  | Get-MgPlannerTaskBucketTaskBoardFormat, Get-MgBetaPlannerTaskBucketTaskBoardFormat |
| PATCH | `/planner/tasks/{id}/bucketTaskBoardFormat` | v1.0, beta | Application | Application |  | Update-MgPlannerTaskBucketTaskBoardFormat, Update-MgBetaPlannerTaskBucketTaskBoardFormat |
| GET | `/planner/tasks/{id}/details` | v1.0, beta | Application | Application |  | Get-MgPlannerTaskDetail, Get-MgBetaPlannerTaskDetail |
| PATCH | `/planner/tasks/{id}/details` | v1.0, beta | Application | Application |  | Update-MgPlannerTaskDetail, Update-MgBetaPlannerTaskDetail |
| GET | `/planner/tasks/{id}/progressTaskBoardFormat` | v1.0, beta | Application | Application |  | Get-MgPlannerTaskProgressTaskBoardFormat, Get-MgBetaPlannerTaskProgressTaskBoardFormat |
| PATCH | `/planner/tasks/{id}/progressTaskBoardFormat` | v1.0, beta | Application | Application |  | Update-MgPlannerTaskProgressTaskBoardFormat, Update-MgBetaPlannerTaskProgressTaskBoardFormat |
| POST | `/planner/undo` | beta | Application | Application |  |  |
| DELETE | `/sites/{id}/extensions/{id}` | beta | Application |  | Files.ReadWrite.All (Application) |  |
| POST | `/subscriptions` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | New-MgSubscription, New-MgBetaSubscription |
| GET | `/subscriptions/getVapidPublicKey` | v1.0 | Application |  | ChatMember.Read.Chat (Application) | Get-MgSubscriptionVapidPublicKey |
| GET | `/teams/{id}/channels/{id}/planner/plans` | beta | Application |  | Tasks.Read.All (Application) | Get-MgBetaTeamChannelPlannerPlan |
| GET | `/teams/{id}/channels/{id}/planner/plans_v2` | beta | Application |  | Tasks.Read.All (Application) | Get-MgBetaTeamChannelPlannerPlanV2 |
| POST | `/users/{id}/calendars` | v1.0, beta | Application |  | Calendars.ReadWrite (Application) | New-MgUserCalendar, New-MgBetaUserCalendar |
| POST | `/users/{id}/contactFolders` | v1.0, beta | Application |  | Contacts.ReadWrite (Application) | New-MgUserContactFolder, New-MgBetaUserContactFolder |
| POST | `/users/{id}/contacts` | v1.0, beta | Application |  | Contacts.ReadWrite (Application) | New-MgUserContact, New-MgBetaUserContact |
| GET | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0 | Application |  | Mail.Read (Application) | Get-MgUserContactExtension |
| PATCH | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0 | Application |  | Mail.ReadWrite (Application) | Update-MgUserContactExtension |
| DELETE | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Remove-MgUserContactExtension, Remove-MgBetaUserContactExtension |
| POST | `/users/{id}/events` | v1.0, beta | Application |  | Calendars.ReadWrite (Application) | New-MgUserEvent, New-MgBetaUserEvent |
| GET | `/users/{id}/events/{id}/extensions/{id}` | v1.0 | Application |  | Mail.Read (Application) | Get-MgUserEventExtension |
| PATCH | `/users/{id}/events/{id}/extensions/{id}` | v1.0 | Application |  | Mail.ReadWrite (Application) | Update-MgUserEventExtension |
| DELETE | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Remove-MgUserEventExtension, Remove-MgBetaUserEventExtension |
| GET | `/users/{id}/extensions/{id}` | v1.0 | Application |  | Mail.Read (Application) | Get-MgUserExtension |
| PATCH | `/users/{id}/extensions/{id}` | v1.0 | Application |  | Mail.ReadWrite (Application) | Update-MgUserExtension |
| DELETE | `/users/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Remove-MgUserExtension, Remove-MgBetaUserExtension |
| POST | `/users/{id}/mailFolders` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | New-MgUserMailFolder, New-MgBetaUserMailFolder |
| POST | `/users/{id}/messages` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | New-MgUserMessage, New-MgBetaUserMessage |
| GET | `/users/{id}/messages/{id}/extensions/{id}` | v1.0 | Application |  | Mail.Read (Application) | Get-MgUserMessageExtension |
| PATCH | `/users/{id}/messages/{id}/extensions/{id}` | v1.0 | Application |  | Mail.ReadWrite (Application) | Update-MgUserMessageExtension |
| DELETE | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Remove-MgUserMessageExtension, Remove-MgBetaUserMessageExtension |
| POST | `/users/{id}/notes` | v1.0, beta | Application |  | ShortNotes.ReadWrite.All (Application) |  |
| GET | `/users/{id}/notes/{id}/extensions/{id}` | v1.0 | Application |  | Mail.Read (Application) |  |
| PATCH | `/users/{id}/notes/{id}/extensions/{id}` | v1.0 | Application |  | Mail.ReadWrite (Application) |  |
| DELETE | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) |  |
| POST | `/users/{id}/outlook/taskFolders` | beta | Application |  | Mail.ReadWrite (Application) | New-MgBetaUserOutlookTaskFolder |
| POST | `/users/{id}/outlook/taskFolders/{id}/tasks` | beta | Application |  | Mail.ReadWrite (Application) | New-MgBetaUserOutlookTaskFolderTask |
| POST | `/users/{id}/outlook/taskGroups/{id}/taskFolders` | beta | Application |  | Mail.ReadWrite (Application) | New-MgBetaUserOutlookTaskGroupTaskFolder |
| POST | `/users/{id}/outlook/taskGroups/{id}/taskFolders/{id}/tasks` | beta | Application |  | Mail.ReadWrite (Application) | New-MgBetaUserOutlookTaskGroupTaskFolderTask |
| POST | `/users/{id}/outlook/tasks` | beta | Application |  | Mail.ReadWrite (Application) | New-MgBetaUserOutlookTask |
| GET | `/users/{id}/planner` | beta | Application |  | Tasks.Read.All (Application) | Get-MgBetaUserPlanner |
| GET | `/users/{id}/planner/myDayTasks` | beta | Application |  | Tasks.Read.All (Application) | Get-MgBetaUserPlannerMyDayTask |
| GET | `/users/{id}/planner/rosterPlans` | beta | Application |  | Tasks.Read.All (Application) | Get-MgBetaUserPlannerRosterPlan |
| GET | `/users/{id}/planner/tasks` | v1.0, beta | Application |  | Tasks.Read.All (Application) | Get-MgUserPlannerTask, Get-MgBetaUserPlannerTask |
| GET | `/users/{id}/planner/tasks_v2` | beta | Application |  | Tasks.Read.All (Application) |  |
| DELETE | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Application |  | Mail.ReadWrite (Application) |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}/checklistitems/{id}` | v1.0, beta | Application | Application |  |  |
| PATCH | `/users/{id}/tasks/lists/{id}/tasks/{id}/checklistitems/{id}` | v1.0, beta | Application | Application |  |  |
| DELETE | `/users/{id}/tasks/lists/{id}/tasks/{id}/checklistitems/{id}` | v1.0, beta | Application | Application |  |  |
| DELETE | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Application |  | Mail.ReadWrite (Application) |  |
| GET | `/users/{id}/todo/lists` | v1.0, beta | Application | Application |  | Get-MgUserTodoList, Get-MgBetaUserTodoList |
| POST | `/users/{id}/todo/lists` | v1.0, beta | Application | Application |  | New-MgUserTodoList, New-MgBetaUserTodoList |
| POST | `/users/{id}/todo/lists?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Application |  | Mail.ReadWrite (Application) | New-MgBetaUserTodoList |
| GET | `/users/{id}/todo/lists/{id}` | v1.0, beta | Application | Application |  | Get-MgUserTodoList, Get-MgBetaUserTodoList |
| PATCH | `/users/{id}/todo/lists/{id}` | v1.0, beta | Application | Application |  | Update-MgUserTodoList, Update-MgBetaUserTodoList |
| DELETE | `/users/{id}/todo/lists/{id}` | v1.0, beta | Application | Application |  | Remove-MgUserTodoList, Remove-MgBetaUserTodoList |
| GET | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0 | Application |  | Mail.Read (Application) | Get-MgUserTodoListExtension |
| PATCH | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0 | Application |  | Mail.ReadWrite (Application) | Update-MgUserTodoListExtension |
| DELETE | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Remove-MgUserTodoListExtension, Remove-MgBetaUserTodoListExtension |
| GET | `/users/{id}/todo/lists/{id}/tasks` | v1.0, beta | Application | Application |  | Get-MgUserTodoTask, Get-MgBetaUserTodoTask |
| POST | `/users/{id}/todo/lists/{id}/tasks` | v1.0 | Application | Application |  | New-MgUserTodoListTask |
| PATCH | `/users/{id}/todo/lists/{id}/tasks` | v1.0, beta | Application | Application |  |  |
| POST | `/users/{id}/todo/lists/{id}/tasks?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Application |  | Mail.ReadWrite (Application) | New-MgBetaUserTodoListTask |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}` | v1.0, beta | Application | Application |  | Get-MgUserTodoTask, Get-MgBetaUserTodoTask |
| PATCH | `/users/{id}/todo/lists/{id}/tasks/{id}` | v1.0, beta | Application | Application |  | Update-MgUserTodoListTask, Update-MgBetaUserTodoListTask |
| DELETE | `/users/{id}/todo/lists/{id}/tasks/{id}` | v1.0, beta | Application | Application |  | Remove-MgUserTodoListTask, Remove-MgBetaUserTodoListTask |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/attachments` | v1.0, beta | Application | Application |  | Get-MgUserTodoTaskAttachment, Get-MgBetaUserTodoTaskAttachment |
| POST | `/users/{id}/todo/lists/{id}/tasks/{id}/attachments` | v1.0, beta | Application | Application |  | New-MgUserTodoListTaskAttachment, New-MgBetaUserTodoListTaskAttachment |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/attachments/{id}` | v1.0, beta | Application | Application |  | Get-MgUserTodoTaskAttachment, Get-MgBetaUserTodoTaskAttachment |
| DELETE | `/users/{id}/todo/lists/{id}/tasks/{id}/attachments/{id}` | v1.0, beta | Application | Application |  | Remove-MgUserTodoListTaskAttachment, Remove-MgBetaUserTodoListTaskAttachment |
| POST | `/users/{id}/todo/lists/{id}/tasks/{id}/attachments/createuploadsession` | v1.0, beta | Application | Application |  | New-MgUserTodoListTaskAttachmentUploadSession, New-MgBetaUserTodoListTaskAttachmentUploadSession |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/checklistitems` | v1.0, beta | Application | Application |  | Get-MgUserTodoTaskChecklistItem, Get-MgBetaUserTodoTaskChecklistItem |
| POST | `/users/{id}/todo/lists/{id}/tasks/{id}/checklistitems` | v1.0, beta | Application | Application |  | New-MgUserTodoListTaskChecklistItem, New-MgBetaUserTodoListTaskChecklistItem |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/checklistitems/{id}` | v1.0, beta | Application | Application |  | Get-MgUserTodoTaskChecklistItem, Get-MgBetaUserTodoTaskChecklistItem |
| PATCH | `/users/{id}/todo/lists/{id}/tasks/{id}/checklistitems/{id}` | v1.0, beta | Application | Application |  | Update-MgUserTodoListTaskChecklistItem, Update-MgBetaUserTodoListTaskChecklistItem |
| DELETE | `/users/{id}/todo/lists/{id}/tasks/{id}/checklistitems/{id}` | v1.0, beta | Application | Application |  | Remove-MgUserTodoListTaskChecklistItem, Remove-MgBetaUserTodoListTaskChecklistItem |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0 | Application |  | Mail.Read (Application) | Get-MgUserTodoTaskExtension |
| PATCH | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0 | Application |  | Mail.ReadWrite (Application) | Update-MgUserTodoListTaskExtension |
| DELETE | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Remove-MgUserTodoListTaskExtension, Remove-MgBetaUserTodoListTaskExtension |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/linkedresources` | v1.0, beta | Application | Application |  | Get-MgUserTodoTaskLinkedResource, Get-MgBetaUserTodoTaskLinkedResource |
| POST | `/users/{id}/todo/lists/{id}/tasks/{id}/linkedresources` | v1.0, beta | Application | Application |  | New-MgUserTodoListTaskLinkedResource |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/linkedresources/{id}` | v1.0, beta | Application | Application |  | Get-MgUserTodoTaskLinkedResource, Get-MgBetaUserTodoTaskLinkedResource |
| PATCH | `/users/{id}/todo/lists/{id}/tasks/{id}/linkedresources/{id}` | v1.0, beta | Application | Application |  | Update-MgUserTodoListTaskLinkedResource, Update-MgBetaUserTodoListTaskLinkedResource |
| DELETE | `/users/{id}/todo/lists/{id}/tasks/{id}/linkedresources/{id}` | v1.0, beta | Application | Application |  | Remove-MgUserTodoListTaskLinkedResource, Remove-MgBetaUserTodoListTaskLinkedResource |
| GET | `/users/{id}/todo/lists/{id}/tasks/delta` | v1.0, beta | Application | Application |  | Get-MgUserTodoTaskDelta, Get-MgBetaUserTodoTaskDelta |
| GET | `/users/{id}/todo/lists/delta` | v1.0, beta | Application |  | Tasks.Read.All (Application) | Get-MgUserTodoListDelta, Get-MgBetaUserTodoListDelta |

## Data it exposes

- [alert](https://learn.microsoft.com/graph/api/resources/alert?view=graph-rest-1.0)
- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [basetasklist](https://learn.microsoft.com/graph/api/resources/basetasklist?view=graph-rest-1.0)
- [bucket](https://learn.microsoft.com/graph/api/resources/bucket?view=graph-rest-1.0)
- [calendar](https://learn.microsoft.com/graph/api/resources/calendar?view=graph-rest-1.0)
- [callRecording](https://learn.microsoft.com/graph/api/resources/callrecording?view=graph-rest-1.0)
- [callRecord](https://learn.microsoft.com/graph/api/resources/callrecords-callrecord?view=graph-rest-1.0)
- [callTranscript](https://learn.microsoft.com/graph/api/resources/calltranscript?view=graph-rest-1.0)
- [categoryDefinition](https://learn.microsoft.com/graph/api/resources/categorydefinition?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [chatMessage](https://learn.microsoft.com/graph/api/resources/chatmessage?view=graph-rest-1.0)
- [checklistItem](https://learn.microsoft.com/graph/api/resources/checklistitem?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [contactFolder](https://learn.microsoft.com/graph/api/resources/contactfolder?view=graph-rest-1.0)
- [contentSensitivityLabelAssignment](https://learn.microsoft.com/graph/api/resources/contentsensitivitylabelassignment?view=graph-rest-1.0)
- [conversation](https://learn.microsoft.com/graph/api/resources/conversation?view=graph-rest-1.0)
- [conversationMember](https://learn.microsoft.com/graph/api/resources/conversationmember?view=graph-rest-1.0)
- [dateTimeTimeZone](https://learn.microsoft.com/graph/api/resources/datetimetimezone?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [entity](https://learn.microsoft.com/graph/api/resources/entity?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [extended-properties-overview](https://learn.microsoft.com/graph/api/resources/extended-properties-overview?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/healthmonitoring-alert?view=graph-rest-1.0)
- [itemBody](https://learn.microsoft.com/graph/api/resources/itembody?view=graph-rest-1.0)
- [linkedResource](https://learn.microsoft.com/graph/api/resources/linkedresource?view=graph-rest-1.0)
- [List](https://learn.microsoft.com/graph/api/resources/list?view=graph-rest-1.0)
- [mailboxFolder](https://learn.microsoft.com/graph/api/resources/mailboxfolder?view=graph-rest-1.0)
- [mailFolder](https://learn.microsoft.com/graph/api/resources/mailfolder?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [note](https://learn.microsoft.com/graph/api/resources/note?view=graph-rest-1.0)
- [offerShiftRequest](https://learn.microsoft.com/graph/api/resources/offershiftrequest?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [openShiftChangeRequest](https://learn.microsoft.com/graph/api/resources/openshiftchangerequest?view=graph-rest-1.0)
- [opentypeextension](https://learn.microsoft.com/graph/api/resources/opentypeextension?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [outlookCategory](https://learn.microsoft.com/graph/api/resources/outlookcategory?view=graph-rest-1.0)
- [outlooktask](https://learn.microsoft.com/graph/api/resources/outlooktask?view=graph-rest-1.0)
- [outlooktaskfolder](https://learn.microsoft.com/graph/api/resources/outlooktaskfolder?view=graph-rest-1.0)
- [patternedRecurrence](https://learn.microsoft.com/graph/api/resources/patternedrecurrence?view=graph-rest-1.0)
- [plan](https://learn.microsoft.com/graph/api/resources/plan?view=graph-rest-1.0)
- [planner-identifiers-disclaimer](https://learn.microsoft.com/graph/api/resources/planner-identifiers-disclaimer?view=graph-rest-1.0)
- [planner-order-hint-format](https://learn.microsoft.com/graph/api/resources/planner-order-hint-format?view=graph-rest-1.0)
- [planner-overview](https://learn.microsoft.com/graph/api/resources/planner-overview?view=graph-rest-1.0)
- [plannerAppliedCategories](https://learn.microsoft.com/graph/api/resources/plannerappliedcategories?view=graph-rest-1.0)
- [plannerAssignedToTaskBoardTaskFormat](https://learn.microsoft.com/graph/api/resources/plannerassignedtotaskboardtaskformat?view=graph-rest-1.0)
- [plannerAssignments](https://learn.microsoft.com/graph/api/resources/plannerassignments?view=graph-rest-1.0)
- [plannerBucket](https://learn.microsoft.com/graph/api/resources/plannerbucket?view=graph-rest-1.0)
- [plannerBucketTaskBoardTaskFormat](https://learn.microsoft.com/graph/api/resources/plannerbuckettaskboardtaskformat?view=graph-rest-1.0)
- [plannerCategoryDescriptions](https://learn.microsoft.com/graph/api/resources/plannercategorydescriptions?view=graph-rest-1.0)
- [plannerChecklistItems](https://learn.microsoft.com/graph/api/resources/plannerchecklistitems?view=graph-rest-1.0)
- [plannerExternalReferences](https://learn.microsoft.com/graph/api/resources/plannerexternalreferences?view=graph-rest-1.0)
- [plannerGoal](https://learn.microsoft.com/graph/api/resources/plannergoal?view=graph-rest-1.0)
- [plannerHistoryItem](https://learn.microsoft.com/graph/api/resources/plannerhistoryitem?view=graph-rest-1.0)
- [plannerOrderHintsByAssignee](https://learn.microsoft.com/graph/api/resources/plannerorderhintsbyassignee?view=graph-rest-1.0)
- [plannerPlan](https://learn.microsoft.com/graph/api/resources/plannerplan?view=graph-rest-1.0)
- [plannerPlanContainer](https://learn.microsoft.com/graph/api/resources/plannerplancontainer?view=graph-rest-1.0)
- [plannerPlanDetails](https://learn.microsoft.com/graph/api/resources/plannerplandetails?view=graph-rest-1.0)
- [plannerProgressTaskBoardTaskFormat](https://learn.microsoft.com/graph/api/resources/plannerprogresstaskboardtaskformat?view=graph-rest-1.0)
- [plannerRoster](https://learn.microsoft.com/graph/api/resources/plannerroster?view=graph-rest-1.0)
- [plannerRosterMember](https://learn.microsoft.com/graph/api/resources/plannerrostermember?view=graph-rest-1.0)
- [plannerTask](https://learn.microsoft.com/graph/api/resources/plannertask?view=graph-rest-1.0)
- [plannerTaskDetails](https://learn.microsoft.com/graph/api/resources/plannertaskdetails?view=graph-rest-1.0)
- [plannerTaskRecurrence](https://learn.microsoft.com/graph/api/resources/plannertaskrecurrence?view=graph-rest-1.0)
- [plannerUser](https://learn.microsoft.com/graph/api/resources/planneruser?view=graph-rest-1.0)
- [plannerUserIds](https://learn.microsoft.com/graph/api/resources/planneruserids?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [presence](https://learn.microsoft.com/graph/api/resources/presence?view=graph-rest-1.0)
- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printTaskDefinition](https://learn.microsoft.com/graph/api/resources/printtaskdefinition?view=graph-rest-1.0)
- [pullPrintPrinter](https://learn.microsoft.com/graph/api/resources/pullprintprinter?view=graph-rest-1.0)
- [sensitivityLabelAssignment](https://learn.microsoft.com/graph/api/resources/sensitivitylabelassignment?view=graph-rest-1.0)
- [shift](https://learn.microsoft.com/graph/api/resources/shift?view=graph-rest-1.0)
- [singleValueLegacyExtendedProperty](https://learn.microsoft.com/graph/api/resources/singlevaluelegacyextendedproperty?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [subscription](https://learn.microsoft.com/graph/api/resources/subscription?view=graph-rest-1.0)
- [swapShiftsChangeRequest](https://learn.microsoft.com/graph/api/resources/swapshiftschangerequest?view=graph-rest-1.0)
- [task](https://learn.microsoft.com/graph/api/resources/task?view=graph-rest-1.0)
- [tasks-identifiers-disclaimer](https://learn.microsoft.com/graph/api/resources/tasks-identifiers-disclaimer?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [timeOffRequest](https://learn.microsoft.com/graph/api/resources/timeoffrequest?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
