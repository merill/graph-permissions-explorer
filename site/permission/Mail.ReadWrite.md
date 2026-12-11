# Mail.ReadWrite

> Allows the app to create, read, update, and delete email in user mailboxes. Does not include permission to send mail.

Source: https://graphpermissions.merill.net/permission/Mail.ReadWrite.html
Last changed: 2026-12-05 (6 APIs added)
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write mail in all mailboxes
- Description: Allows the app to create, read, update, and delete mail in all mailboxes without a signed-in user. Does not include permission to send mail.
- ID: e2a3a72e-5f79-4c64-b1b1-878b674786c9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write access to user mail 
- Description: Allows the app to create, read, update, and delete email in user mailboxes. Does not include permission to send mail.
- ID: 024d486e-b451-40bb-833d-3e66d98c5c73
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## Notes

Administrators can configure [application access policy](https://docs.microsoft.com/graph/auth-limit-mailbox-access) to limit app access to *specific* mailboxes and not to all the mailboxes in the organization, even if the app has been granted the *Mail.ReadWrite* application permission.

## APIs (182)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/admin/exchange/mailboxes/{id}/folders` | v1.0, beta | Application, Delegated | Delegated | MailboxFolder.ReadWrite.All (Application) |  |
| PATCH | `/administrativeUnits/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  | Update-MgBetaAdministrativeUnitExtension |
| DELETE | `/administrativeUnits/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  | Remove-MgBetaAdministrativeUnitExtension |
| PATCH | `/devices/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgBetaDeviceExtension, Update-MgDeviceExtension |
| DELETE | `/devices/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgBetaDeviceExtension, Remove-MgDeviceExtension |
| POST | `/drive/items/{id}/children` | beta | Application, Delegated | Delegated |  |  |
| PATCH | `/drive/items/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| DELETE | `/drive/items/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| POST | `/groups/{id}/conversations` | v1.0, beta | Application, Delegated | Delegated |  | New-MgGroupConversation, New-MgBetaGroupConversation |
| POST | `/groups/{id}/conversations/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Application, Delegated | Delegated |  | Invoke-MgReplyGroupConversationThreadPost, Invoke-MgBetaReplyGroupConversationThreadPost |
| POST | `/groups/{id}/conversations/{id}/threads/{id}/reply` | v1.0, beta | Application, Delegated | Delegated |  | Invoke-MgReplyGroupConversationThread, Invoke-MgBetaReplyGroupConversationThread |
| POST | `/groups/{id}/events` | v1.0, beta | Application, Delegated | Delegated |  | New-MgGroupEvent, New-MgBetaGroupEvent |
| PATCH | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgBetaGroupEventExtension, Update-MgGroupEventExtension |
| DELETE | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgBetaGroupEventExtension, Remove-MgGroupEventExtension |
| PATCH | `/groups/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgBetaGroupExtension, Update-MgGroupExtension |
| DELETE | `/groups/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgBetaGroupExtension, Remove-MgGroupExtension |
| POST | `/groups/{id}/threads` | v1.0, beta | Application, Delegated | Delegated |  | New-MgGroupThread, New-MgBetaGroupThread |
| PATCH | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgBetaGroupThreadPostExtension, Update-MgGroupThreadPostExtension |
| DELETE | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgBetaGroupThreadPostExtension, Remove-MgGroupThreadPostExtension |
| POST | `/groups/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Application, Delegated | Delegated |  | Invoke-MgReplyGroupThreadPost, Invoke-MgBetaReplyGroupThreadPost |
| POST | `/groups/{id}/threads/{id}/reply` | v1.0, beta | Application, Delegated | Delegated |  | Invoke-MgReplyGroupThread, Invoke-MgBetaReplyGroupThread |
| DELETE | `/me/calendar/events/{id}/attachments/{id}` | v1.0, beta | Application, Delegated | Delegated |  |  |
| POST | `/me/calendars` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | New-MgUserCalendar, New-MgBetaUserCalendar |
| POST | `/me/contactFolders` | v1.0, beta | Application, Delegated | Delegated | Contacts.ReadWrite (Application) | New-MgUserContactFolder, New-MgBetaUserContactFolder |
| POST | `/me/contacts` | v1.0, beta | Application, Delegated | Delegated | Contacts.ReadWrite (Application) | New-MgUserContact, New-MgBetaUserContact |
| POST | `/me/events` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | New-MgUserEvent, New-MgBetaUserEvent |
| DELETE | `/me/events/{id}/attachments/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgUserEventAttachment, Remove-MgBetaUserEventAttachment |
| POST | `/me/events/{id}/attachments/createUploadSession` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application) | New-MgUserEventAttachmentUploadSession, New-MgBetaUserEventAttachmentUploadSession |
| DELETE | `/me/extensions/{id}` | v1.0 | Application, Delegated | Delegated |  | Remove-MgUserExtension |
| POST | `/me/inferenceClassification/overrides` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserInferenceClassificationOverride, New-MgBetaUserInferenceClassificationOverride |
| PATCH | `/me/inferenceClassification/overrides/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserInferenceClassificationOverride, Update-MgBetaUserInferenceClassificationOverride |
| DELETE | `/me/inferenceClassification/overrides/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserInferenceClassificationOverride, Remove-MgBetaUserInferenceClassificationOverride |
| GET | `/me/mailFolders` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMailFolder, Get-MgBetaUserMailFolder |
| POST | `/me/mailFolders` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMailFolder, New-MgBetaUserMailFolder |
| GET | `/me/mailFolders/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMailFolder, Get-MgBetaUserMailFolder |
| PATCH | `/me/mailFolders/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserMailFolder, Update-MgBetaUserMailFolder |
| DELETE | `/me/mailFolders/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserMailFolder, Remove-MgBetaUserMailFolder |
| GET | `/me/mailFolders/{id}/childFolders` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMailFolderChildFolder, Get-MgBetaUserMailFolderChildFolder |
| POST | `/me/mailFolders/{id}/childFolders` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMailFolderChildFolder, New-MgBetaUserMailFolderChildFolder |
| POST | `/me/mailfolders/{id}/childfolders/{id}/.../messages/{id}/attachments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/mailFolders/{id}/copy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Copy-MgUserMailFolder, Copy-MgBetaUserMailFolder |
| GET | `/me/mailFolders/{id}/messages` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| POST | `/me/mailFolders/{id}/messages` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMailFolderMessage, New-MgBetaUserMailFolderMessage |
| PATCH | `/me/mailFolders/{id}/messages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserMailFolderMessage, Update-MgBetaUserMailFolderMessage |
| DELETE | `/me/mailFolders/{id}/messages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserMailFolderMessage, Remove-MgBetaUserMailFolderMessage |
| POST | `/me/mailfolders/{id}/messages/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMailFolderMessageAttachment, New-MgBetaUserMailFolderMessageAttachment |
| POST | `/me/mailFolders/{id}/messages/{id}/copy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Copy-MgUserMailFolderMessage, Copy-MgBetaUserMailFolderMessage |
| POST | `/me/mailFolders/{id}/messages/{id}/createForward` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMailFolderMessageForward, New-MgBetaUserMailFolderMessageForward |
| POST | `/me/mailFolders/{id}/messages/{id}/createReply` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMailFolderMessageReply, New-MgBetaUserMailFolderMessageReply |
| POST | `/me/mailFolders/{id}/messages/{id}/createReplyAll` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMailFolderMessageReplyAll, New-MgBetaUserMailFolderMessageReplyAll |
| POST | `/me/mailFolders/{id}/messages/{id}/markAsJunk` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaMarkUserMailFolderMessageAsJunk |
| POST | `/me/mailFolders/{id}/messages/{id}/markAsNotJunk` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaMarkUserMailFolderMessageAsNotJunk |
| DELETE | `/me/mailfolders/{id}/messages/{id}/mentions/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaUserMailFolderMessageMention |
| POST | `/me/mailFolders/{id}/messages/{id}/move` | v1.0, beta | Application, Delegated | Application, Delegated |  | Move-MgUserMailFolderMessage, Move-MgBetaUserMailFolderMessage |
| POST | `/me/mailFolders/{id}/messages/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserMailFolderMessagePermanent, Remove-MgBetaUserMailFolderMessagePermanent |
| GET | `/me/mailFolders/{id}/messages/delta` | v1.0, beta | Application, Delegated |  | Mail.ReadBasic.All (Application), Mail.ReadBasic (Delegated) | Get-MgUserMailFolderMessageDelta, Get-MgBetaUserMailFolderMessageDelta |
| POST | `/me/mailFolders/{id}/move` | v1.0, beta | Application, Delegated | Application, Delegated |  | Move-MgUserMailFolder, Move-MgBetaUserMailFolder |
| POST | `/me/mailFolders/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserMailFolderPermanent, Remove-MgBetaUserMailFolderPermanent |
| POST | `/me/mailfolders/{id}/reportMessage` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/mailFolders/{id}/updateAllMessagesReadState` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaUserMailFolderMessageReadState |
| GET | `/me/mailFolders/delta` | v1.0, beta | Application, Delegated |  | Mail.ReadBasic.All (Application), Mail.ReadBasic (Delegated) | Get-MgUserMailFolderDelta, Get-MgBetaUserMailFolderDelta |
| POST | `/me/mailFolders/sentitems/messages/{id}/recall` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/messages` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMessage, Get-MgBetaUserMessage |
| POST | `/me/messages` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMessage, New-MgBetaUserMessage |
| PATCH | `/me/messages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserMessage, Update-MgBetaUserMessage |
| DELETE | `/me/messages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserMessage, Remove-MgBetaUserMessage |
| POST | `/me/messages/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMessageAttachment, New-MgBetaUserMessageAttachment |
| POST | `/me/messages/{id}/attachments/createuploadsession` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application) | New-MgUserMessageAttachmentUploadSession, New-MgBetaUserMessageAttachmentUploadSession |
| POST | `/me/messages/{id}/copy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Copy-MgUserMessage, Copy-MgBetaUserMessage |
| POST | `/me/messages/{id}/createForward` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMessageForward, New-MgBetaUserMessageForward |
| POST | `/me/messages/{id}/createReply` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMessageReply, New-MgBetaUserMessageReply |
| POST | `/me/messages/{id}/createReplyAll` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMessageReplyAll, New-MgBetaUserMessageReplyAll |
| POST | `/me/messages/{id}/markAsJunk` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaMarkUserMessageAsJunk |
| POST | `/me/messages/{id}/markAsNotJunk` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaMarkUserMessageAsNotJunk |
| DELETE | `/me/messages/{id}/mentions/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaUserMessageMention |
| POST | `/me/messages/{id}/move` | v1.0, beta | Application, Delegated | Application, Delegated |  | Move-MgUserMessage, Move-MgBetaUserMessage |
| POST | `/me/messages/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserMessagePermanent, Remove-MgBetaUserMessagePermanent |
| POST | `/me/messages/{id}/reportMessage` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/notes` | v1.0, beta | Application, Delegated | Delegated |  |  |
| POST | `/me/outlook/taskFolders` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTaskFolder |
| POST | `/me/outlook/taskFolders/{id}/tasks` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTaskFolderTask |
| POST | `/me/outlook/taskGroups/{id}/taskFolders` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTaskGroupTaskFolder |
| POST | `/me/outlook/taskGroups/{id}/taskFolders/{id}/tasks` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTaskGroupTaskFolderTask |
| POST | `/me/outlook/tasks` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTask |
| POST | `/me/todo/lists` | v1.0 | Application, Delegated | Delegated |  | New-MgUserTodoList |
| POST | `/me/todo/lists?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Application, Delegated | Delegated |  | New-MgBetaUserTodoList |
| DELETE | `/me/todo/lists/{id}/extensions/{id}` | v1.0 | Application, Delegated | Delegated |  | Remove-MgUserTodoListExtension |
| POST | `/me/todo/lists/{id}/tasks` | v1.0 | Application, Delegated | Delegated |  | New-MgUserTodoListTask |
| POST | `/me/todo/lists/{id}/tasks?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Application, Delegated | Delegated |  | New-MgBetaUserTodoListTask |
| DELETE | `/me/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0 | Application, Delegated | Delegated |  | Remove-MgUserTodoListTaskExtension |
| PATCH | `/organization/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgOrganizationExtension, Update-MgBetaOrganizationExtension |
| DELETE | `/organization/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgOrganizationExtension, Remove-MgBetaOrganizationExtension |
| PATCH | `/sites/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| DELETE | `/sites/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| DELETE | `/users/{id}/calendar/events/{id}/attachments/{id}` | v1.0, beta | Application, Delegated | Delegated |  |  |
| POST | `/users/{id}/calendars` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | New-MgUserCalendar, New-MgBetaUserCalendar |
| POST | `/users/{id}/contactFolders` | v1.0, beta | Application, Delegated | Delegated | Contacts.ReadWrite (Application) | New-MgUserContactFolder, New-MgBetaUserContactFolder |
| POST | `/users/{id}/contacts` | v1.0, beta | Application, Delegated | Delegated | Contacts.ReadWrite (Application) | New-MgUserContact, New-MgBetaUserContact |
| PATCH | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgUserContactExtension, Update-MgBetaUserContactExtension |
| DELETE | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgUserContactExtension, Remove-MgBetaUserContactExtension |
| POST | `/users/{id}/events` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | New-MgUserEvent, New-MgBetaUserEvent |
| DELETE | `/users/{id}/events/{id}/attachments/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgUserEventAttachment, Remove-MgBetaUserEventAttachment |
| POST | `/users/{id}/events/{id}/attachments/createUploadSession` | v1.0 | Application, Delegated |  | Calendars.ReadWrite (Application) | New-MgUserEventAttachmentUploadSession |
| PATCH | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgUserEventExtension, Update-MgBetaUserEventExtension |
| DELETE | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgUserEventExtension, Remove-MgBetaUserEventExtension |
| PATCH | `/users/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgUserExtension, Update-MgBetaUserExtension |
| DELETE | `/users/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgUserExtension, Remove-MgBetaUserExtension |
| POST | `/users/{id}/inferenceClassification/overrides` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserInferenceClassificationOverride, New-MgBetaUserInferenceClassificationOverride |
| PATCH | `/users/{id}/inferenceClassification/overrides/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserInferenceClassificationOverride, Update-MgBetaUserInferenceClassificationOverride |
| DELETE | `/users/{id}/inferenceClassification/overrides/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserInferenceClassificationOverride, Remove-MgBetaUserInferenceClassificationOverride |
| GET | `/users/{id}/mailFolders` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMailFolder, Get-MgBetaUserMailFolder |
| POST | `/users/{id}/mailFolders` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMailFolder, New-MgBetaUserMailFolder |
| GET | `/users/{id}/mailFolders/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMailFolder, Get-MgBetaUserMailFolder |
| PATCH | `/users/{id}/mailFolders/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserMailFolder, Update-MgBetaUserMailFolder |
| DELETE | `/users/{id}/mailFolders/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserMailFolder, Remove-MgBetaUserMailFolder |
| GET | `/users/{id}/mailFolders/{id}/childFolders` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMailFolderChildFolder, Get-MgBetaUserMailFolderChildFolder |
| POST | `/users/{id}/mailFolders/{id}/childFolders` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMailFolderChildFolder, New-MgBetaUserMailFolderChildFolder |
| POST | `/users/{id}/mailfolders/{id}/childfolders/{id}/.../messages/{id}/attachments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/mailfolders/{id}/childfolders/{id}/messages/{id}/attachments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/mailFolders/{id}/childFolders/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserMailFolderChildFolderPermanent, Remove-MgBetaUserMailFolderChildFolderPermanent |
| POST | `/users/{id}/mailFolders/{id}/copy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Copy-MgUserMailFolder, Copy-MgBetaUserMailFolder |
| GET | `/users/{id}/mailFolders/{id}/messages` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| POST | `/users/{id}/mailFolders/{id}/messages` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMailFolderMessage, New-MgBetaUserMailFolderMessage |
| PATCH | `/users/{id}/mailFolders/{id}/messages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserMailFolderMessage, Update-MgBetaUserMailFolderMessage |
| DELETE | `/users/{id}/mailFolders/{id}/messages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserMailFolderMessage, Remove-MgBetaUserMailFolderMessage |
| POST | `/users/{id}/mailfolders/{id}/messages/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMailFolderMessageAttachment, New-MgBetaUserMailFolderMessageAttachment |
| POST | `/users/{id}/mailFolders/{id}/messages/{id}/copy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Copy-MgUserMailFolderMessage, Copy-MgBetaUserMailFolderMessage |
| POST | `/users/{id}/mailFolders/{id}/messages/{id}/createForward` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMailFolderMessageForward, New-MgBetaUserMailFolderMessageForward |
| POST | `/users/{id}/mailFolders/{id}/messages/{id}/createReply` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMailFolderMessageReply, New-MgBetaUserMailFolderMessageReply |
| POST | `/users/{id}/mailFolders/{id}/messages/{id}/createReplyAll` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMailFolderMessageReplyAll, New-MgBetaUserMailFolderMessageReplyAll |
| POST | `/users/{id}/mailFolders/{id}/messages/{id}/markAsJunk` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaMarkUserMailFolderMessageAsJunk |
| POST | `/users/{id}/mailFolders/{id}/messages/{id}/markAsNotJunk` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaMarkUserMailFolderMessageAsNotJunk |
| DELETE | `/users/{id}/mailfolders/{id}/messages/{id}/mentions/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaUserMailFolderMessageMention |
| POST | `/users/{id}/mailFolders/{id}/messages/{id}/move` | v1.0, beta | Application, Delegated | Application, Delegated |  | Move-MgUserMailFolderMessage, Move-MgBetaUserMailFolderMessage |
| POST | `/users/{id}/mailFolders/{id}/messages/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserMailFolderMessagePermanent, Remove-MgBetaUserMailFolderMessagePermanent |
| GET | `/users/{id}/mailFolders/{id}/messages/delta` | v1.0, beta | Application, Delegated |  | Mail.ReadBasic.All (Application), Mail.ReadBasic (Delegated) | Get-MgUserMailFolderMessageDelta, Get-MgBetaUserMailFolderMessageDelta |
| POST | `/users/{id}/mailFolders/{id}/move` | v1.0, beta | Application, Delegated | Application, Delegated |  | Move-MgUserMailFolder, Move-MgBetaUserMailFolder |
| POST | `/users/{id}/mailFolders/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserMailFolderPermanent, Remove-MgBetaUserMailFolderPermanent |
| POST | `/users/{id}/mailfolders/{id}/reportMessage` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/mailFolders/{id}/updateAllMessagesReadState` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaUserMailFolderMessageReadState |
| GET | `/users/{id}/mailFolders/delta` | v1.0, beta | Application, Delegated |  | Mail.ReadBasic.All (Application), Mail.ReadBasic (Delegated) | Get-MgUserMailFolderDelta, Get-MgBetaUserMailFolderDelta |
| POST | `/users/{id}/mailFolders/sentitems/messages/{id}/recall` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/messages` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMessage, Get-MgBetaUserMessage |
| POST | `/users/{id}/messages` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMessage, New-MgBetaUserMessage |
| PATCH | `/users/{id}/messages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserMessage, Update-MgBetaUserMessage |
| DELETE | `/users/{id}/messages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserMessage, Remove-MgBetaUserMessage |
| POST | `/users/{id}/messages/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMessageAttachment, New-MgBetaUserMessageAttachment |
| POST | `/users/{id}/messages/{id}/attachments/createuploadsession` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application) | New-MgUserMessageAttachmentUploadSession, New-MgBetaUserMessageAttachmentUploadSession |
| POST | `/users/{id}/messages/{id}/copy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Copy-MgUserMessage, Copy-MgBetaUserMessage |
| POST | `/users/{id}/messages/{id}/createForward` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMessageForward, New-MgBetaUserMessageForward |
| POST | `/users/{id}/messages/{id}/createReply` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMessageReply, New-MgBetaUserMessageReply |
| POST | `/users/{id}/messages/{id}/createReplyAll` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMessageReplyAll, New-MgBetaUserMessageReplyAll |
| PATCH | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgUserMessageExtension, Update-MgBetaUserMessageExtension |
| DELETE | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgUserMessageExtension, Remove-MgBetaUserMessageExtension |
| POST | `/users/{id}/messages/{id}/markAsJunk` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaMarkUserMessageAsJunk |
| POST | `/users/{id}/messages/{id}/markAsNotJunk` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaMarkUserMessageAsNotJunk |
| DELETE | `/users/{id}/messages/{id}/mentions/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaUserMessageMention |
| POST | `/users/{id}/messages/{id}/move` | v1.0, beta | Application, Delegated | Application, Delegated |  | Move-MgUserMessage, Move-MgBetaUserMessage |
| POST | `/users/{id}/messages/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserMessagePermanent, Remove-MgBetaUserMessagePermanent |
| POST | `/users/{id}/messages/{id}/reportMessage` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/notes` | v1.0, beta | Application, Delegated | Delegated | ShortNotes.ReadWrite.All (Application) |  |
| PATCH | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  |  |
| DELETE | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  |  |
| POST | `/users/{id}/outlook/taskFolders` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTaskFolder |
| POST | `/users/{id}/outlook/taskFolders/{id}/tasks` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTaskFolderTask |
| POST | `/users/{id}/outlook/taskGroups/{id}/taskFolders` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTaskGroupTaskFolder |
| POST | `/users/{id}/outlook/taskGroups/{id}/taskFolders/{id}/tasks` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTaskGroupTaskFolderTask |
| POST | `/users/{id}/outlook/tasks` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTask |
| POST | `/users/{id}/tasks/lists` | beta | Application, Delegated | Delegated |  |  |
| PATCH | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| DELETE | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| POST | `/users/{id}/tasks/lists/{id}/tasks` | beta | Application, Delegated | Delegated |  |  |
| PATCH | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| DELETE | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| POST | `/users/{id}/todo/lists` | v1.0, beta | Application, Delegated | Delegated |  | New-MgUserTodoList, New-MgBetaUserTodoList |
| POST | `/users/{id}/todo/lists?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Application, Delegated | Delegated |  | New-MgBetaUserTodoList |
| PATCH | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgUserTodoListExtension, Update-MgBetaUserTodoListExtension |
| DELETE | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgUserTodoListExtension, Remove-MgBetaUserTodoListExtension |
| POST | `/users/{id}/todo/lists/{id}/tasks` | v1.0, beta | Application, Delegated | Delegated |  | New-MgUserTodoListTask, New-MgBetaUserTodoListTask |
| POST | `/users/{id}/todo/lists/{id}/tasks?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Application, Delegated | Delegated |  | New-MgBetaUserTodoListTask |
| PATCH | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgUserTodoListTaskExtension, Update-MgBetaUserTodoListTaskExtension |
| DELETE | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgUserTodoListTaskExtension, Remove-MgBetaUserTodoListTaskExtension |

## Data it exposes

- [attachment](https://learn.microsoft.com/graph/api/resources/attachment?view=graph-rest-1.0)
- [attachmentItem](https://learn.microsoft.com/graph/api/resources/attachmentitem?view=graph-rest-1.0)
- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [basetasklist](https://learn.microsoft.com/graph/api/resources/basetasklist?view=graph-rest-1.0)
- [calendar](https://learn.microsoft.com/graph/api/resources/calendar?view=graph-rest-1.0)
- [calendarGroup](https://learn.microsoft.com/graph/api/resources/calendargroup?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [contactFolder](https://learn.microsoft.com/graph/api/resources/contactfolder?view=graph-rest-1.0)
- [conversation](https://learn.microsoft.com/graph/api/resources/conversation?view=graph-rest-1.0)
- [conversationThread](https://learn.microsoft.com/graph/api/resources/conversationthread?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [eventMessage](https://learn.microsoft.com/graph/api/resources/eventmessage?view=graph-rest-1.0)
- [extended-properties-overview](https://learn.microsoft.com/graph/api/resources/extended-properties-overview?view=graph-rest-1.0)
- [fileAttachment](https://learn.microsoft.com/graph/api/resources/fileattachment?view=graph-rest-1.0)
- [followupFlag](https://learn.microsoft.com/graph/api/resources/followupflag?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [inferenceClassificationOverride](https://learn.microsoft.com/graph/api/resources/inferenceclassificationoverride?view=graph-rest-1.0)
- [itemAttachment](https://learn.microsoft.com/graph/api/resources/itemattachment?view=graph-rest-1.0)
- [mailboxFolder](https://learn.microsoft.com/graph/api/resources/mailboxfolder?view=graph-rest-1.0)
- [mailFolder](https://learn.microsoft.com/graph/api/resources/mailfolder?view=graph-rest-1.0)
- [mailSearchFolder](https://learn.microsoft.com/graph/api/resources/mailsearchfolder?view=graph-rest-1.0)
- [manage-focused-inbox](https://learn.microsoft.com/graph/api/resources/manage-focused-inbox?view=graph-rest-1.0)
- [mention](https://learn.microsoft.com/graph/api/resources/mention?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [multiValueLegacyExtendedProperty](https://learn.microsoft.com/graph/api/resources/multivaluelegacyextendedproperty?view=graph-rest-1.0)
- [note](https://learn.microsoft.com/graph/api/resources/note?view=graph-rest-1.0)
- [opentypeextension](https://learn.microsoft.com/graph/api/resources/opentypeextension?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [outlooktask](https://learn.microsoft.com/graph/api/resources/outlooktask?view=graph-rest-1.0)
- [outlooktaskfolder](https://learn.microsoft.com/graph/api/resources/outlooktaskfolder?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [recipient](https://learn.microsoft.com/graph/api/resources/recipient?view=graph-rest-1.0)
- [referenceAttachment](https://learn.microsoft.com/graph/api/resources/referenceattachment?view=graph-rest-1.0)
- [singleValueLegacyExtendedProperty](https://learn.microsoft.com/graph/api/resources/singlevaluelegacyextendedproperty?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
- [uploadSession](https://learn.microsoft.com/graph/api/resources/uploadsession?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
