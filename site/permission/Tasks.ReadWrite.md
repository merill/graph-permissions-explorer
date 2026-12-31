# Tasks.ReadWrite

> Allows the app to create, read, update, and delete the signed-in user's tasks and task lists, including any shared with the user.

Source: https://graphpermissions.merill.net/permission/Tasks.ReadWrite.html
Last changed: 2026-12-05 (12 APIs added)
Data checked: 2026-12-31

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Create, read, update, and delete user’s tasks and task lists
- Description: Allows the app to create, read, update, and delete the signed-in user's tasks and task lists, including any shared with the user.
- ID: 2219042f-cab5-40cc-b0d2-16b1540b4c5f
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (339)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/admin/exchange/mailboxes/{id}/folders` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/administrativeUnits/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaAdministrativeUnitExtension |
| PATCH | `/administrativeUnits/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Update-MgBetaAdministrativeUnitExtension |
| DELETE | `/administrativeUnits/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaAdministrativeUnitExtension |
| GET | `/devices/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaDeviceExtension, Get-MgDeviceExtension |
| PATCH | `/devices/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgBetaDeviceExtension, Update-MgDeviceExtension |
| DELETE | `/devices/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgBetaDeviceExtension, Remove-MgDeviceExtension |
| POST | `/drive/items/{id}/children` | beta | Delegated | Delegated |  |  |
| GET | `/drive/items/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| PATCH | `/drive/items/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/drive/items/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/drive/root/createdByUser/planner/plans` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) |  |
| GET | `/drive/root/createdbyuser/planner/tasks` | beta | Delegated |  | Tasks.Read (Delegated) |  |
| POST | `/groups/{id}/conversations` | v1.0, beta | Delegated | Delegated |  | New-MgGroupConversation, New-MgBetaGroupConversation |
| POST | `/groups/{id}/conversations/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Delegated | Delegated |  | Invoke-MgReplyGroupConversationThreadPost, Invoke-MgBetaReplyGroupConversationThreadPost |
| POST | `/groups/{id}/conversations/{id}/threads/{id}/reply` | v1.0, beta | Delegated | Delegated |  | Invoke-MgReplyGroupConversationThread, Invoke-MgBetaReplyGroupConversationThread |
| POST | `/groups/{id}/events` | v1.0, beta | Delegated | Delegated |  | New-MgGroupEvent, New-MgBetaGroupEvent |
| GET | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaGroupEventExtension, Get-MgGroupEventExtension |
| PATCH | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgBetaGroupEventExtension, Update-MgGroupEventExtension |
| DELETE | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgBetaGroupEventExtension, Remove-MgGroupEventExtension |
| GET | `/groups/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaGroupExtension, Get-MgGroupExtension |
| PATCH | `/groups/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgBetaGroupExtension, Update-MgGroupExtension |
| DELETE | `/groups/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgBetaGroupExtension, Remove-MgGroupExtension |
| GET | `/groups/{id}/planner/plans` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgGroupPlannerPlan, Get-MgBetaGroupPlannerPlan |
| GET | `/groups/{id}/planner/plans_v2` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaGroupPlannerPlanV2 |
| POST | `/groups/{id}/threads` | v1.0, beta | Delegated | Delegated |  | New-MgGroupThread, New-MgBetaGroupThread |
| GET | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaGroupThreadPostExtension, Get-MgGroupThreadPostExtension |
| PATCH | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgBetaGroupThreadPostExtension, Update-MgGroupThreadPostExtension |
| DELETE | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgBetaGroupThreadPostExtension, Remove-MgGroupThreadPostExtension |
| POST | `/groups/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Delegated | Delegated |  | Invoke-MgReplyGroupThreadPost, Invoke-MgBetaReplyGroupThreadPost |
| POST | `/groups/{id}/threads/{id}/reply` | v1.0, beta | Delegated | Delegated |  | Invoke-MgReplyGroupThread, Invoke-MgBetaReplyGroupThread |
| DELETE | `/me/calendar/events/{id}/attachments/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/me/calendars` | v1.0, beta | Delegated | Delegated |  | New-MgUserCalendar, New-MgBetaUserCalendar |
| POST | `/me/contactFolders` | v1.0, beta | Delegated | Delegated |  | New-MgUserContactFolder, New-MgBetaUserContactFolder |
| POST | `/me/contacts` | v1.0, beta | Delegated | Delegated |  | New-MgUserContact, New-MgBetaUserContact |
| POST | `/me/events` | v1.0, beta | Delegated | Delegated |  | New-MgUserEvent, New-MgBetaUserEvent |
| DELETE | `/me/events/{id}/attachments/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserEventAttachment |
| DELETE | `/me/extensions/{id}` | v1.0 | Delegated | Delegated |  | Remove-MgUserExtension |
| POST | `/me/mailFolders` | v1.0, beta | Delegated | Delegated |  | New-MgUserMailFolder, New-MgBetaUserMailFolder |
| POST | `/me/mailFolders/{id}/messages` | v1.0, beta | Delegated | Delegated |  | New-MgUserMailFolderMessage, New-MgBetaUserMailFolderMessage |
| POST | `/me/messages` | v1.0, beta | Delegated | Delegated |  | New-MgUserMessage, New-MgBetaUserMessage |
| POST | `/me/notes` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/outlook/taskFolders` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTaskFolder |
| PATCH | `/me/outlook/taskFolders/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserOutlookTaskFolder |
| DELETE | `/me/outlook/taskFolders/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserOutlookTaskFolder |
| POST | `/me/outlook/taskfolders/{id}/permanentDelete` | beta | Delegated | Delegated |  | Remove-MgBetaUserOutlookTaskFolderPermanent |
| POST | `/me/outlook/taskFolders/{id}/tasks` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTaskFolderTask |
| POST | `/me/outlook/taskGroups` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTaskGroup |
| PATCH | `/me/outlook/taskGroups/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserOutlookTaskGroup |
| DELETE | `/me/outlook/taskGroups/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserOutlookTaskGroup |
| POST | `/me/outlook/taskGroups/{id}/taskFolders` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTaskGroupTaskFolder |
| PATCH | `/me/outlook/taskGroups/{id}/taskFolders/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserOutlookTaskGroupTaskFolder |
| DELETE | `/me/outlook/taskGroups/{id}/taskFolders/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserOutlookTaskGroupTaskFolder |
| POST | `/me/outlook/taskgroups/{id}/taskfolders/{id}/permanentDelete` | beta | Delegated | Delegated |  | Remove-MgBetaUserOutlookTaskGroupTaskFolderPermanent |
| POST | `/me/outlook/taskGroups/{id}/taskFolders/{id}/tasks` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTaskGroupTaskFolderTask |
| POST | `/me/outlook/taskgroups/{id}/taskfolders/{id}/tasks/{id}/permanentDelete` | beta | Delegated | Delegated |  | Remove-MgBetaUserOutlookTaskGroupTaskFolderTaskPermanent |
| POST | `/me/outlook/tasks` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTask |
| PATCH | `/me/outlook/tasks/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserOutlookTask |
| DELETE | `/me/outlook/tasks/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserOutlookTask |
| POST | `/me/outlook/tasks/{id}/attachments` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTaskAttachment |
| POST | `/me/outlook/tasks/{id}/complete` | beta | Delegated | Delegated |  | Complete-MgBetaUserOutlookTask |
| POST | `/me/outlook/tasks/{id}/permanentDelete` | beta | Delegated | Delegated |  | Remove-MgBetaUserOutlookTaskPermanent |
| GET | `/me/planner` | beta | Delegated | Delegated |  | Get-MgBetaUserPlanner |
| PATCH | `/me/planner` | beta | Delegated | Delegated |  | Update-MgBetaUserPlanner |
| GET | `/me/planner/all/delta` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaUserPlannerAllDelta |
| GET | `/me/planner/favoritePlans` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaUserPlannerFavoritePlan |
| GET | `/me/planner/myDayTasks` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaUserPlannerMyDayTask |
| GET | `/me/planner/plans` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgUserPlannerPlan, Get-MgBetaUserPlannerPlan |
| GET | `/me/planner/plans_v2` | beta | Delegated |  | Tasks.Read (Delegated) |  |
| GET | `/me/planner/recentPlans` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaUserPlannerRecentPlan |
| GET | `/me/planner/tasks` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgUserPlannerTask, Get-MgBetaUserPlannerTask |
| GET | `/me/planner/tasks_v2` | beta | Delegated |  | Tasks.Read (Delegated) |  |
| GET | `/me/tasks/alltasks/{id}` | beta | Delegated | Delegated |  |  |
| PATCH | `/me/tasks/alltasks/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/me/tasks/alltasks/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/me/tasks/alltasks/{id}/move` | beta | Delegated | Delegated |  |  |
| GET | `/me/tasks/lists` | beta | Delegated | Delegated |  |  |
| POST | `/me/tasks/lists` | beta | Delegated | Delegated |  |  |
| PATCH | `/me/tasks/lists/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/me/tasks/lists/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/me/tasks/lists/{id}/tasks` | beta | Delegated | Delegated |  |  |
| POST | `/me/tasks/lists/{id}/tasks` | beta | Delegated | Delegated |  |  |
| GET | `/me/tasks/lists/{id}/tasks/{id}` | beta | Delegated | Delegated |  |  |
| PATCH | `/me/tasks/lists/{id}/tasks/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/me/tasks/lists/{id}/tasks/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/me/tasks/lists/{id}/tasks/{id}/checklistItems` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/tasks/lists/{id}/tasks/{id}/checklistItems` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/tasks/lists/{id}/tasks/{id}/checklistitems/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/tasks/lists/{id}/tasks/{id}/checklistitems/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/tasks/lists/{id}/tasks/{id}/checklistitems/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/tasks/lists/{id}/tasks/{id}/linkedResources` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/tasks/lists/{id}/tasks/{id}/linkedResources` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/tasks/lists/{id}/tasks/{id}/linkedResources/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/me/tasks/lists/{id}/tasks/{id}/linkedResources/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/me/tasks/lists/{id}/tasks/{id}/linkedResources/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/tasks/lists/{id}/tasks/{id}/move` | beta | Delegated | Delegated |  |  |
| GET | `/me/tasks/lists/{id}/tasks/delta` | beta | Delegated |  | Tasks.Read (Delegated) |  |
| GET | `/me/tasks/lists/delta` | beta | Delegated |  | Tasks.Read (Delegated) |  |
| GET | `/me/todo/lists` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoList, Get-MgBetaUserTodoList |
| POST | `/me/todo/lists` | v1.0, beta | Delegated | Delegated |  | New-MgUserTodoList, New-MgBetaUserTodoList |
| POST | `/me/todo/lists?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Delegated | Delegated |  | New-MgBetaUserTodoList |
| GET | `/me/todo/lists/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoList, Get-MgBetaUserTodoList |
| PATCH | `/me/todo/lists/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserTodoList, Update-MgBetaUserTodoList |
| DELETE | `/me/todo/lists/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserTodoList, Remove-MgBetaUserTodoList |
| DELETE | `/me/todo/lists/{id}/extensions/{id}` | v1.0 | Delegated | Delegated |  | Remove-MgUserTodoListExtension |
| GET | `/me/todo/lists/{id}/tasks` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTask, Get-MgBetaUserTodoTask |
| POST | `/me/todo/lists/{id}/tasks` | v1.0, beta | Delegated | Delegated |  | New-MgUserTodoListTask, New-MgBetaUserTodoListTask |
| POST | `/me/todo/lists/{id}/tasks?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Delegated | Delegated |  | New-MgBetaUserTodoListTask |
| GET | `/me/todo/lists/{id}/tasks/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTask, Get-MgBetaUserTodoTask |
| PATCH | `/me/todo/lists/{id}/tasks/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserTodoListTask, Update-MgBetaUserTodoListTask |
| DELETE | `/me/todo/lists/{id}/tasks/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserTodoListTask, Remove-MgBetaUserTodoListTask |
| GET | `/me/todo/lists/{id}/tasks/{id}/attachments` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskAttachment, Get-MgBetaUserTodoTaskAttachment |
| POST | `/me/todo/lists/{id}/tasks/{id}/attachments` | v1.0, beta | Delegated | Delegated |  | New-MgUserTodoListTaskAttachment, New-MgBetaUserTodoListTaskAttachment |
| GET | `/me/todo/lists/{id}/tasks/{id}/attachments/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskAttachment, Get-MgBetaUserTodoTaskAttachment |
| DELETE | `/me/todo/lists/{id}/tasks/{id}/attachments/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserTodoListTaskAttachment, Remove-MgBetaUserTodoListTaskAttachment |
| POST | `/me/todo/lists/{id}/tasks/{id}/attachments/createUploadSession` | v1.0, beta | Delegated | Delegated |  | New-MgUserTodoListTaskAttachmentUploadSession, New-MgBetaUserTodoListTaskAttachmentUploadSession |
| GET | `/me/todo/lists/{id}/tasks/{id}/checklistItems` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskChecklistItem, Get-MgBetaUserTodoTaskChecklistItem |
| POST | `/me/todo/lists/{id}/tasks/{id}/checklistItems` | v1.0, beta | Delegated | Delegated |  | New-MgUserTodoListTaskChecklistItem, New-MgBetaUserTodoListTaskChecklistItem |
| GET | `/me/todo/lists/{id}/tasks/{id}/checklistItems/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskChecklistItem, Get-MgBetaUserTodoTaskChecklistItem |
| PATCH | `/me/todo/lists/{id}/tasks/{id}/checklistItems/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserTodoListTaskChecklistItem, Update-MgBetaUserTodoListTaskChecklistItem |
| DELETE | `/me/todo/lists/{id}/tasks/{id}/checklistItems/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserTodoListTaskChecklistItem, Remove-MgBetaUserTodoListTaskChecklistItem |
| DELETE | `/me/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0 | Delegated | Delegated |  | Remove-MgUserTodoListTaskExtension |
| GET | `/me/todo/lists/{id}/tasks/{id}/linkedResources` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskLinkedResource, Get-MgBetaUserTodoTaskLinkedResource |
| POST | `/me/todo/lists/{id}/tasks/{id}/linkedResources` | v1.0, beta | Delegated | Delegated |  | New-MgUserTodoListTaskLinkedResource |
| GET | `/me/todo/lists/{id}/tasks/{id}/linkedResources/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskLinkedResource, Get-MgBetaUserTodoTaskLinkedResource |
| PATCH | `/me/todo/lists/{id}/tasks/{id}/linkedResources/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserTodoListTaskLinkedResource, Update-MgBetaUserTodoListTaskLinkedResource |
| DELETE | `/me/todo/lists/{id}/tasks/{id}/linkedResources/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserTodoListTaskLinkedResource, Remove-MgBetaUserTodoListTaskLinkedResource |
| GET | `/me/todo/lists/{id}/tasks/delta` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskDelta, Get-MgBetaUserTodoTaskDelta |
| GET | `/me/todo/lists/delta` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoListDelta, Get-MgBetaUserTodoListDelta |
| GET | `/organization/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgOrganizationExtension, Get-MgBetaOrganizationExtension |
| PATCH | `/organization/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgOrganizationExtension, Update-MgBetaOrganizationExtension |
| DELETE | `/organization/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgOrganizationExtension, Remove-MgBetaOrganizationExtension |
| GET | `/planner/buckets` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerBucket, Get-MgBetaPlannerBucket |
| POST | `/planner/buckets` | v1.0, beta | Delegated | Delegated |  | New-MgPlannerBucket, New-MgBetaPlannerBucket |
| GET | `/planner/buckets/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerBucket, Get-MgBetaPlannerBucket |
| PATCH | `/planner/buckets/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgPlannerBucket, Update-MgBetaPlannerBucket |
| DELETE | `/planner/buckets/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgPlannerBucket, Remove-MgBetaPlannerBucket |
| GET | `/planner/buckets/{id}/tasks` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerBucketTask, Get-MgBetaPlannerBucketTask |
| POST | `/planner/copyPlanOperations` | beta | Delegated | Delegated |  |  |
| GET | `/planner/copyPlanOperations/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/planner/dependencies` | beta | Delegated | Delegated |  |  |
| GET | `/planner/dependencies/{id}` | beta | Delegated | Delegated |  |  |
| PATCH | `/planner/dependencies/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/planner/dependencies/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/planner/goals_v2` | beta | Delegated | Delegated |  |  |
| GET | `/planner/goals_v2/{id}` | beta | Delegated |  | Tasks.Read (Delegated) |  |
| PATCH | `/planner/goals_v2/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/planner/goals_v2/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/planner/goals/{id}` | beta | Delegated | Delegated |  | Get-MgBetaPlannerGoal |
| POST | `/planner/goals/{id}` | beta | Delegated | Delegated |  |  |
| PATCH | `/planner/goals/{id}` | beta | Delegated | Delegated |  | Update-MgBetaPlannerGoal |
| DELETE | `/planner/goals/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaPlannerGoal |
| GET | `/planner/plans` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerPlan, Get-MgBetaPlannerPlan |
| POST | `/planner/plans` | v1.0, beta | Delegated | Delegated |  | New-MgPlannerPlan, New-MgBetaPlannerPlan |
| GET | `/planner/plans_v2/{id}` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaPlannerPlanV2 |
| GET | `/planner/plans_v2/{id}?$expand=planView($expand=categories)` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaPlannerPlanV2 |
| GET | `/planner/plans_v2/{id}/buckets` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaPlannerPlanV2Bucket |
| GET | `/planner/plans_v2/{id}/dependencies` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaPlannerPlanV2Dependency |
| GET | `/planner/plans_v2/{id}/goals` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaPlannerPlanV2Goal |
| GET | `/planner/plans_v2/{id}/historyItems` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaPlannerPlanV2HistoryItem |
| GET | `/planner/plans_v2/{id}/tasks` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaPlannerPlanV2Task |
| GET | `/planner/plans/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerPlan, Get-MgBetaPlannerPlan |
| PATCH | `/planner/plans/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgPlannerPlan, Update-MgBetaPlannerPlan |
| DELETE | `/planner/plans/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgPlannerPlan, Remove-MgBetaPlannerPlan |
| POST | `/planner/plans/{id}/archive` | beta | Delegated | Delegated |  | Invoke-MgBetaArchivePlannerPlan |
| GET | `/planner/plans/{id}/buckets` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerPlanBucket, Get-MgBetaPlannerPlanBucket |
| GET | `/planner/plans/{id}/dependencies` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) |  |
| GET | `/planner/plans/{id}/details` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerPlanDetail, Get-MgBetaPlannerPlanDetail |
| PATCH | `/planner/plans/{id}/details` | v1.0, beta | Delegated | Delegated |  | Update-MgPlannerPlanDetail, Update-MgBetaPlannerPlanDetail |
| POST | `/planner/plans/{id}/extendExpiry` | beta | Delegated | Delegated |  | Invoke-MgBetaExtendPlannerPlanExpiry |
| GET | `/planner/plans/{id}/goals` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaPlannerPlanGoal |
| GET | `/planner/plans/{id}/historyItems` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaPlannerPlanHistoryItem |
| POST | `/planner/plans/{id}/moveToContainer` | beta | Delegated |  | Tasks.Read (Delegated) | Move-MgBetaPlannerPlanToContainer |
| GET | `/planner/plans/{id}/tasks` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerPlanTask, Get-MgBetaPlannerPlanTask |
| POST | `/planner/plans/{id}/unarchive` | beta | Delegated | Delegated |  | Invoke-MgBetaUnarchivePlannerPlan |
| POST | `/planner/rosters` | beta | Delegated | Delegated |  | New-MgBetaPlannerRoster |
| GET | `/planner/rosters/{id}` | beta | Delegated | Delegated |  | Get-MgBetaPlannerRoster |
| DELETE | `/planner/rosters/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaPlannerRoster |
| POST | `/planner/rosters/{id}/assignSensitivityLabel` | beta | Delegated | Delegated |  | Set-MgBetaPlannerRosterSensitivityLabel |
| GET | `/planner/rosters/{id}/members` | beta | Delegated | Delegated |  | Get-MgBetaPlannerRosterMember |
| POST | `/planner/rosters/{id}/members` | beta | Delegated | Delegated |  | New-MgBetaPlannerRosterMember |
| GET | `/planner/rosters/{id}/members/{id}` | beta | Delegated | Delegated |  | Get-MgBetaPlannerRosterMember |
| DELETE | `/planner/rosters/{id}/members/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaPlannerRosterMember |
| GET | `/planner/rosters/{id}/plans` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaPlannerRosterPlan |
| GET | `/planner/tasks` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerTask, Get-MgBetaPlannerTask |
| POST | `/planner/tasks` | v1.0, beta | Delegated | Delegated |  | New-MgPlannerTask, New-MgBetaPlannerTask |
| GET | `/planner/tasks_v2/{id}` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaPlannerTaskV2 |
| GET | `/planner/tasks/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerTask, Get-MgBetaPlannerTask |
| PATCH | `/planner/tasks/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgPlannerTask, Update-MgBetaPlannerTask |
| DELETE | `/planner/tasks/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgPlannerTask, Remove-MgBetaPlannerTask |
| GET | `/planner/tasks/{id}/assignedToTaskBoardFormat` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerTaskAssignedToTaskBoardFormat, Get-MgBetaPlannerTaskAssignedToTaskBoardFormat |
| PATCH | `/planner/tasks/{id}/assignedToTaskBoardFormat` | v1.0, beta | Delegated | Delegated |  | Update-MgPlannerTaskAssignedToTaskBoardFormat, Update-MgBetaPlannerTaskAssignedToTaskBoardFormat |
| GET | `/planner/tasks/{id}/bucketTaskBoardFormat` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerTaskBucketTaskBoardFormat, Get-MgBetaPlannerTaskBucketTaskBoardFormat |
| PATCH | `/planner/tasks/{id}/bucketTaskBoardFormat` | v1.0, beta | Delegated | Delegated |  | Update-MgPlannerTaskBucketTaskBoardFormat, Update-MgBetaPlannerTaskBucketTaskBoardFormat |
| GET | `/planner/tasks/{id}/details` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerTaskDetail, Get-MgBetaPlannerTaskDetail |
| PATCH | `/planner/tasks/{id}/details` | v1.0, beta | Delegated | Delegated |  | Update-MgPlannerTaskDetail, Update-MgBetaPlannerTaskDetail |
| POST | `/planner/tasks/{id}/messages` | beta | Delegated | Delegated |  | New-MgBetaPlannerTaskMessage |
| PATCH | `/planner/tasks/{id}/messages/{id}` | beta | Delegated | Delegated |  | Update-MgBetaPlannerTaskMessage |
| DELETE | `/planner/tasks/{id}/messages/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaPlannerTaskMessage |
| POST | `/planner/tasks/{id}/messages/{id}/setReaction` | beta | Delegated | Delegated |  | Set-MgBetaPlannerTaskMessageReaction |
| POST | `/planner/tasks/{id}/messages/{id}/unsetReaction` | beta | Delegated | Delegated |  | Clear-MgBetaPlannerTaskMessageReaction |
| GET | `/planner/tasks/{id}/progressTaskBoardFormat` | v1.0, beta | Delegated | Delegated |  | Get-MgPlannerTaskProgressTaskBoardFormat, Get-MgBetaPlannerTaskProgressTaskBoardFormat |
| PATCH | `/planner/tasks/{id}/progressTaskBoardFormat` | v1.0, beta | Delegated | Delegated |  | Update-MgPlannerTaskProgressTaskBoardFormat, Update-MgBetaPlannerTaskProgressTaskBoardFormat |
| POST | `/planner/undo` | beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| PATCH | `/sites/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/sites/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/subscriptions` | v1.0, beta | Delegated | Delegated |  | Get-MgSubscription, Get-MgBetaSubscription |
| POST | `/subscriptions` | v1.0, beta | Delegated | Delegated |  | New-MgSubscription, New-MgBetaSubscription |
| GET | `/subscriptions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgSubscription, Get-MgBetaSubscription |
| PATCH | `/subscriptions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgSubscription, Update-MgBetaSubscription |
| DELETE | `/subscriptions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgSubscription, Remove-MgBetaSubscription |
| POST | `/subscriptions/{id}/reauthorize` | v1.0, beta | Delegated | Delegated |  | Invoke-MgReauthorizeSubscription, Invoke-MgBetaReauthorizeSubscription |
| GET | `/subscriptions/getVapidPublicKey` | v1.0, beta | Delegated | Delegated |  | Get-MgSubscriptionVapidPublicKey, Get-MgBetaSubscriptionVapidPublicKey |
| GET | `/teams/{id}/channels/{id}/planner/plans` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaTeamChannelPlannerPlan |
| GET | `/teams/{id}/channels/{id}/planner/plans_v2` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaTeamChannelPlannerPlanV2 |
| DELETE | `/users/{id}/calendar/events/{id}/attachments/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/calendars` | v1.0, beta | Delegated | Delegated |  | New-MgUserCalendar, New-MgBetaUserCalendar |
| POST | `/users/{id}/contactFolders` | v1.0, beta | Delegated | Delegated |  | New-MgUserContactFolder, New-MgBetaUserContactFolder |
| POST | `/users/{id}/contacts` | v1.0, beta | Delegated | Delegated |  | New-MgUserContact, New-MgBetaUserContact |
| GET | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserContactExtension, Get-MgBetaUserContactExtension |
| PATCH | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserContactExtension, Update-MgBetaUserContactExtension |
| DELETE | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserContactExtension, Remove-MgBetaUserContactExtension |
| POST | `/users/{id}/events` | v1.0, beta | Delegated | Delegated |  | New-MgUserEvent, New-MgBetaUserEvent |
| DELETE | `/users/{id}/events/{id}/attachments/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserEventAttachment |
| GET | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaUserEventExtension, Get-MgUserEventExtension |
| PATCH | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserEventExtension, Update-MgBetaUserEventExtension |
| DELETE | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserEventExtension, Remove-MgBetaUserEventExtension |
| GET | `/users/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserExtension, Get-MgBetaUserExtension |
| PATCH | `/users/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserExtension, Update-MgBetaUserExtension |
| DELETE | `/users/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserExtension, Remove-MgBetaUserExtension |
| POST | `/users/{id}/mailFolders` | v1.0, beta | Delegated | Delegated |  | New-MgUserMailFolder, New-MgBetaUserMailFolder |
| POST | `/users/{id}/messages` | v1.0, beta | Delegated | Delegated |  | New-MgUserMessage, New-MgBetaUserMessage |
| GET | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMessageExtension, Get-MgBetaUserMessageExtension |
| PATCH | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserMessageExtension, Update-MgBetaUserMessageExtension |
| DELETE | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserMessageExtension, Remove-MgBetaUserMessageExtension |
| POST | `/users/{id}/notes` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/outlook/taskFolders` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTaskFolder |
| PATCH | `/users/{id}/outlook/taskFolders/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserOutlookTaskFolder |
| DELETE | `/users/{id}/outlook/taskFolders/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserOutlookTaskFolder |
| POST | `/users/{id}/outlook/taskFolders/{id}/permanentDelete` | beta | Delegated | Delegated |  | Remove-MgBetaUserOutlookTaskFolderPermanent |
| POST | `/users/{id}/outlook/taskFolders/{id}/tasks` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTaskFolderTask |
| POST | `/users/{id}/outlook/taskGroups` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTaskGroup |
| PATCH | `/users/{id}/outlook/taskGroups/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserOutlookTaskGroup |
| DELETE | `/users/{id}/outlook/taskGroups/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserOutlookTaskGroup |
| POST | `/users/{id}/outlook/taskGroups/{id}/taskFolders` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTaskGroupTaskFolder |
| PATCH | `/users/{id}/outlook/taskGroups/{id}/taskFolders/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserOutlookTaskGroupTaskFolder |
| DELETE | `/users/{id}/outlook/taskGroups/{id}/taskFolders/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserOutlookTaskGroupTaskFolder |
| POST | `/users/{id}/outlook/taskGroups/{id}/taskFolders/{id}/permanentDelete` | beta | Delegated | Delegated |  | Remove-MgBetaUserOutlookTaskGroupTaskFolderPermanent |
| POST | `/users/{id}/outlook/taskGroups/{id}/taskFolders/{id}/tasks` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTaskGroupTaskFolderTask |
| POST | `/users/{id}/outlook/taskGroups/{id}/taskFolders/{id}/tasks/{id}/permanentDelete` | beta | Delegated | Delegated |  | Remove-MgBetaUserOutlookTaskGroupTaskFolderTaskPermanent |
| POST | `/users/{id}/outlook/tasks` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTask |
| PATCH | `/users/{id}/outlook/tasks/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserOutlookTask |
| DELETE | `/users/{id}/outlook/tasks/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserOutlookTask |
| POST | `/users/{id}/outlook/tasks/{id}/attachments` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTaskAttachment |
| POST | `/users/{id}/outlook/tasks/{id}/complete` | beta | Delegated | Delegated |  | Complete-MgBetaUserOutlookTask |
| POST | `/users/{id}/outlook/tasks/{id}/permanentDelete` | beta | Delegated | Delegated |  | Remove-MgBetaUserOutlookTaskPermanent |
| GET | `/users/{id}/planner` | beta | Delegated | Delegated |  | Get-MgBetaUserPlanner |
| PATCH | `/users/{id}/planner` | v1.0, beta | Delegated | Delegated |  | Update-MgUserPlanner, Update-MgBetaUserPlanner |
| GET | `/users/{id}/planner/all/delta` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaUserPlannerAllDelta |
| GET | `/users/{id}/planner/favoritePlans` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaUserPlannerFavoritePlan |
| GET | `/users/{id}/planner/myDayTasks` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaUserPlannerMyDayTask |
| GET | `/users/{id}/planner/plans` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgUserPlannerPlan, Get-MgBetaUserPlannerPlan |
| GET | `/users/{id}/planner/plans_v2` | beta | Delegated |  | Tasks.Read (Delegated) |  |
| GET | `/users/{id}/planner/recentPlans` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaUserPlannerRecentPlan |
| GET | `/users/{id}/planner/rosterPlans` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaUserPlannerRosterPlan |
| GET | `/users/{id}/planner/tasks` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgUserPlannerTask, Get-MgBetaUserPlannerTask |
| GET | `/users/{id}/planner/tasks_v2` | beta | Delegated |  | Tasks.Read (Delegated) |  |
| GET | `/users/{id}/tasks/alltasks/{id}` | beta | Delegated | Delegated |  |  |
| PATCH | `/users/{id}/tasks/alltasks/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/tasks/alltasks/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/tasks/alltasks/{id}/move` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists` | beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/tasks/lists` | beta | Delegated | Delegated |  |  |
| PATCH | `/users/{id}/tasks/lists/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/tasks/lists/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| PATCH | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks` | beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/tasks/lists/{id}/tasks` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}` | beta | Delegated | Delegated |  |  |
| PATCH | `/users/{id}/tasks/lists/{id}/tasks/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/tasks/lists/{id}/tasks/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}/checklistItems` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/tasks/lists/{id}/tasks/{id}/checklistItems` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}/checklistitems/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/users/{id}/tasks/lists/{id}/tasks/{id}/checklistitems/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/tasks/lists/{id}/tasks/{id}/checklistitems/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| PATCH | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}/linkedResources` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/tasks/lists/{id}/tasks/{id}/linkedResources` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}/linkedResources/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/users/{id}/tasks/lists/{id}/tasks/{id}/linkedResources/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/users/{id}/tasks/lists/{id}/tasks/{id}/linkedResources/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/tasks/lists/{id}/tasks/{id}/move` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/delta` | beta | Delegated |  | Tasks.Read (Delegated) |  |
| GET | `/users/{id}/tasks/lists/delta` | beta | Delegated |  | Tasks.Read (Delegated) |  |
| GET | `/users/{id}/todo/lists` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoList, Get-MgBetaUserTodoList |
| POST | `/users/{id}/todo/lists` | v1.0, beta | Delegated | Delegated |  | New-MgUserTodoList, New-MgBetaUserTodoList |
| POST | `/users/{id}/todo/lists?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Delegated | Delegated |  | New-MgBetaUserTodoList |
| GET | `/users/{id}/todo/lists/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoList, Get-MgBetaUserTodoList |
| PATCH | `/users/{id}/todo/lists/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserTodoList, Update-MgBetaUserTodoList |
| DELETE | `/users/{id}/todo/lists/{id}` | v1.0 | Delegated | Delegated |  | Remove-MgUserTodoList |
| GET | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoListExtension, Get-MgBetaUserTodoListExtension |
| PATCH | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserTodoListExtension, Update-MgBetaUserTodoListExtension |
| DELETE | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserTodoListExtension, Remove-MgBetaUserTodoListExtension |
| GET | `/users/{id}/todo/lists/{id}/tasks` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTask, Get-MgBetaUserTodoTask |
| POST | `/users/{id}/todo/lists/{id}/tasks` | v1.0, beta | Delegated | Delegated |  | New-MgUserTodoListTask, New-MgBetaUserTodoListTask |
| PATCH | `/users/{id}/todo/lists/{id}/tasks` | v1.0 | Delegated | Delegated |  |  |
| POST | `/users/{id}/todo/lists/{id}/tasks?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Delegated | Delegated |  | New-MgBetaUserTodoListTask |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTask, Get-MgBetaUserTodoTask |
| PATCH | `/users/{id}/todo/lists/{id}/tasks/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserTodoListTask, Update-MgBetaUserTodoListTask |
| DELETE | `/users/{id}/todo/lists/{id}/tasks/{id}` | v1.0 | Delegated | Delegated |  | Remove-MgUserTodoListTask |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/attachments` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskAttachment, Get-MgBetaUserTodoTaskAttachment |
| POST | `/users/{id}/todo/lists/{id}/tasks/{id}/attachments` | v1.0, beta | Delegated | Delegated |  | New-MgUserTodoListTaskAttachment, New-MgBetaUserTodoListTaskAttachment |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/attachments/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskAttachment, Get-MgBetaUserTodoTaskAttachment |
| DELETE | `/users/{id}/todo/lists/{id}/tasks/{id}/attachments/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserTodoListTaskAttachment, Remove-MgBetaUserTodoListTaskAttachment |
| POST | `/users/{id}/todo/lists/{id}/tasks/{id}/attachments/createUploadSession` | v1.0, beta | Delegated | Delegated |  | New-MgUserTodoListTaskAttachmentUploadSession, New-MgBetaUserTodoListTaskAttachmentUploadSession |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/checklistItems` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskChecklistItem, Get-MgBetaUserTodoTaskChecklistItem |
| POST | `/users/{id}/todo/lists/{id}/tasks/{id}/checklistItems` | v1.0 | Delegated | Delegated |  | New-MgUserTodoListTaskChecklistItem |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/checklistItems/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskChecklistItem, Get-MgBetaUserTodoTaskChecklistItem |
| PATCH | `/users/{id}/todo/lists/{id}/tasks/{id}/checklistItems/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserTodoListTaskChecklistItem, Update-MgBetaUserTodoListTaskChecklistItem |
| DELETE | `/users/{id}/todo/lists/{id}/tasks/{id}/checklistItems/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserTodoListTaskChecklistItem, Remove-MgBetaUserTodoListTaskChecklistItem |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskExtension, Get-MgBetaUserTodoTaskExtension |
| PATCH | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserTodoListTaskExtension, Update-MgBetaUserTodoListTaskExtension |
| DELETE | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserTodoListTaskExtension, Remove-MgBetaUserTodoListTaskExtension |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/linkedResources` | v1.0 | Delegated | Delegated |  | Get-MgUserTodoTaskLinkedResource |
| POST | `/users/{id}/todo/lists/{id}/tasks/{id}/linkedResources` | v1.0 | Delegated | Delegated |  | New-MgUserTodoListTaskLinkedResource |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/linkedResources/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskLinkedResource, Get-MgBetaUserTodoTaskLinkedResource |
| PATCH | `/users/{id}/todo/lists/{id}/tasks/{id}/linkedResources/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserTodoListTaskLinkedResource, Update-MgBetaUserTodoListTaskLinkedResource |
| DELETE | `/users/{id}/todo/lists/{id}/tasks/{id}/linkedResources/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserTodoListTaskLinkedResource, Remove-MgBetaUserTodoListTaskLinkedResource |
| GET | `/users/{id}/todo/lists/{id}/tasks/delta` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskDelta, Get-MgBetaUserTodoTaskDelta |
| GET | `/users/{id}/todo/lists/delta` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoListDelta, Get-MgBetaUserTodoListDelta |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/alert?view=graph-rest-1.0)
- [approvalItem](https://learn.microsoft.com/graph/api/resources/approvalitem?view=graph-rest-1.0)
- [attachment](https://learn.microsoft.com/graph/api/resources/attachment?view=graph-rest-1.0)
- [attachmentInfo](https://learn.microsoft.com/graph/api/resources/attachmentinfo?view=graph-rest-1.0)
- [basetasklist](https://learn.microsoft.com/graph/api/resources/basetasklist?view=graph-rest-1.0)
- [bucket](https://learn.microsoft.com/graph/api/resources/bucket?view=graph-rest-1.0)
- [calendar](https://learn.microsoft.com/graph/api/resources/calendar?view=graph-rest-1.0)
- [calendarGroup](https://learn.microsoft.com/graph/api/resources/calendargroup?view=graph-rest-1.0)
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
- [conversationThread](https://learn.microsoft.com/graph/api/resources/conversationthread?view=graph-rest-1.0)
- [dateTimeTimeZone](https://learn.microsoft.com/graph/api/resources/datetimetimezone?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [entity](https://learn.microsoft.com/graph/api/resources/entity?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [extended-properties-overview](https://learn.microsoft.com/graph/api/resources/extended-properties-overview?view=graph-rest-1.0)
- [fileAttachment](https://learn.microsoft.com/graph/api/resources/fileattachment?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/healthmonitoring-alert?view=graph-rest-1.0)
- [itemAttachment](https://learn.microsoft.com/graph/api/resources/itemattachment?view=graph-rest-1.0)
- [itemBody](https://learn.microsoft.com/graph/api/resources/itembody?view=graph-rest-1.0)
- [linkedResource](https://learn.microsoft.com/graph/api/resources/linkedresource?view=graph-rest-1.0)
- [linkedresource_v2](https://learn.microsoft.com/graph/api/resources/linkedresource_v2?view=graph-rest-1.0)
- [List](https://learn.microsoft.com/graph/api/resources/list?view=graph-rest-1.0)
- [mailboxFolder](https://learn.microsoft.com/graph/api/resources/mailboxfolder?view=graph-rest-1.0)
- [mailFolder](https://learn.microsoft.com/graph/api/resources/mailfolder?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [multiValueLegacyExtendedProperty](https://learn.microsoft.com/graph/api/resources/multivaluelegacyextendedproperty?view=graph-rest-1.0)
- [note](https://learn.microsoft.com/graph/api/resources/note?view=graph-rest-1.0)
- [offerShiftRequest](https://learn.microsoft.com/graph/api/resources/offershiftrequest?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [openShiftChangeRequest](https://learn.microsoft.com/graph/api/resources/openshiftchangerequest?view=graph-rest-1.0)
- [opentypeextension](https://learn.microsoft.com/graph/api/resources/opentypeextension?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [outlookCategory](https://learn.microsoft.com/graph/api/resources/outlookcategory?view=graph-rest-1.0)
- [outlooktask](https://learn.microsoft.com/graph/api/resources/outlooktask?view=graph-rest-1.0)
- [outlooktaskfolder](https://learn.microsoft.com/graph/api/resources/outlooktaskfolder?view=graph-rest-1.0)
- [outlooktaskgroup](https://learn.microsoft.com/graph/api/resources/outlooktaskgroup?view=graph-rest-1.0)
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
- [plannerFavoritePlanReferenceCollection](https://learn.microsoft.com/graph/api/resources/plannerfavoriteplanreferencecollection?view=graph-rest-1.0)
- [plannerGoal](https://learn.microsoft.com/graph/api/resources/plannergoal?view=graph-rest-1.0)
- [plannerHistoryItem](https://learn.microsoft.com/graph/api/resources/plannerhistoryitem?view=graph-rest-1.0)
- [plannerOrderHintsByAssignee](https://learn.microsoft.com/graph/api/resources/plannerorderhintsbyassignee?view=graph-rest-1.0)
- [plannerPlan](https://learn.microsoft.com/graph/api/resources/plannerplan?view=graph-rest-1.0)
- [plannerPlanContainer](https://learn.microsoft.com/graph/api/resources/plannerplancontainer?view=graph-rest-1.0)
- [plannerPlanDetails](https://learn.microsoft.com/graph/api/resources/plannerplandetails?view=graph-rest-1.0)
- [plannerProgressTaskBoardTaskFormat](https://learn.microsoft.com/graph/api/resources/plannerprogresstaskboardtaskformat?view=graph-rest-1.0)
- [plannerRecentPlanReferenceCollection](https://learn.microsoft.com/graph/api/resources/plannerrecentplanreferencecollection?view=graph-rest-1.0)
- [plannerRoster](https://learn.microsoft.com/graph/api/resources/plannerroster?view=graph-rest-1.0)
- [plannerRosterMember](https://learn.microsoft.com/graph/api/resources/plannerrostermember?view=graph-rest-1.0)
- [plannerTask](https://learn.microsoft.com/graph/api/resources/plannertask?view=graph-rest-1.0)
- [plannerTaskChatMention](https://learn.microsoft.com/graph/api/resources/plannertaskchatmention?view=graph-rest-1.0)
- [plannerTaskChatMessage](https://learn.microsoft.com/graph/api/resources/plannertaskchatmessage?view=graph-rest-1.0)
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
- [taskFileAttachment](https://learn.microsoft.com/graph/api/resources/taskfileattachment?view=graph-rest-1.0)
- [tasklist](https://learn.microsoft.com/graph/api/resources/tasklist?view=graph-rest-1.0)
- [tasks-identifiers-disclaimer](https://learn.microsoft.com/graph/api/resources/tasks-identifiers-disclaimer?view=graph-rest-1.0)
- [taskViewpoint](https://learn.microsoft.com/graph/api/resources/taskviewpoint?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [timeOffRequest](https://learn.microsoft.com/graph/api/resources/timeoffrequest?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
- [uploadSession](https://learn.microsoft.com/graph/api/resources/uploadsession?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
