# Group.ReadWrite.All

> Allows the app to create groups and read all group properties and memberships on behalf of the signed-in user.  Additionally allows group owners to manage their groups and allows group members to update group content.

Source: https://graphpermissions.merill.net/permission/Group.ReadWrite.All.html
Last changed: 2026-12-11 (8 APIs added)
Data checked: 2026-12-31

## Permission types

### Application

- Display name: Read and write all groups
- Description: Allows the app to create groups, read all group properties and memberships, update group properties and memberships, and delete groups. Also allows the app to read and write conversations. All of these operations can be performed by the app without a signed-in user.
- ID: 62a82d76-70ea-41e2-9197-370581804d09
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write all groups
- Description: Allows the app to create groups and read all group properties and memberships on behalf of the signed-in user.  Additionally allows group owners to manage their groups and allows group members to update group content.
- ID: 4e46008b-f24c-477d-8fff-7bb4ec7aafe0
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

## Notes

For Microsoft 365 groups, *Group.** permissions grant the app access to the contents of the group; for example, conversations, files, notes, and so on.

In some cases, an app may need extra properties to update some group properties and relationships like `member` and `memberOf`. For example, to add a [servicePrincipal](https://docs.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-beta&preserve-view=true) object as a member, the app also needs permissions to write the service principal, otherwise Microsoft Graph returns an error. For more information, see [Limited information returned for inaccessible member objects](https://docs.microsoft.com/graph/permissions-overview#limited-information-returned-for-inaccessible-member-objects).

*Group.** permissions are used to control access to [Microsoft Teams](https://docs.microsoft.com/graph/api/resources/teams-api-overview) resources and APIs. Personal Microsoft accounts are not supported.

*Group.** permissions are also used to control access to [Microsoft Planner](https://docs.microsoft.com/graph/api/resources/planner-overview) resources and APIs. Only delegated permissions are supported for Microsoft Planner APIs; application permissions are not supported. Personal Microsoft accounts are not supported.

## APIs (430)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/cloudLicensing/allotments/{id}` | beta | Application, Delegated |  | User.Read.All (Application) |  |
| GET | `/admin/cloudLicensing/allotments/{id}/assignments` | beta | Application, Delegated |  | User.Read.All (Application) |  |
| POST | `/admin/cloudLicensing/allotments/{id}/assignments` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/allotments/{id}/assignments/{id}` | beta | Application, Delegated |  | User.Read.All (Application) |  |
| PATCH | `/admin/cloudLicensing/allotments/{id}/assignments/{id}` | beta | Application, Delegated |  | AgentIdUser.ReadWrite.All (Application) |  |
| DELETE | `/admin/cloudLicensing/allotments/{id}/assignments/{id}` | beta | Application, Delegated |  | AgentIdUser.ReadWrite.All (Application) |  |
| GET | `/admin/cloudLicensing/assignments` | beta | Application, Delegated |  | User.Read.All (Application) |  |
| POST | `/admin/cloudLicensing/assignments` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/assignments/{id}` | beta | Application, Delegated |  | User.Read.All (Application) |  |
| PATCH | `/admin/cloudLicensing/assignments/{id}` | beta | Application, Delegated |  | AgentIdUser.ReadWrite.All (Application) |  |
| DELETE | `/admin/cloudLicensing/assignments/{id}` | beta | Application, Delegated |  | AgentIdUser.ReadWrite.All (Application) |  |
| GET | `/admin/cloudLicensing/assignments/{id}/allotment` | beta | Application, Delegated |  | User.Read.All (Application) |  |
| POST | `/admin/exchange/mailboxes/{id}/folders` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/administrativeUnits/{id}/extensions/{id}` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Update-MgBetaAdministrativeUnitExtension |
| DELETE | `/administrativeUnits/{id}/extensions/{id}` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgBetaAdministrativeUnitExtension |
| POST | `/administrativeUnits/{id}/members/$ref` | beta | Application, Delegated |  | Group.Create (Application), AdministrativeUnit.Read.All (Delegated) | New-MgBetaAdministrativeUnitMemberByRef |
| POST | `/chats/{id}/messages` | v1.0, beta | Delegated |  | ChatMessage.Send (Delegated) | New-MgChatMessage, New-MgBetaChatMessage |
| GET | `/chats/{id}/messages/{id}` | v1.0, beta | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgChatMessage, Get-MgBetaChatMessage |
| PATCH | `/chats/{id}/messages/{id}` | v1.0, beta | Application, Delegated |  | Chat.UpdatePolicyViolation.All (Application), Chat.ReadWrite (Delegated) | Update-MgChatMessage, Update-MgBetaChatMessage |
| GET | `/chats/{id}/messages/{id}/hostedcontents` | v1.0, beta | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgChatMessageHostedContent, Get-MgBetaChatMessageHostedContent |
| GET | `/chats/{id}/messages/{id}/hostedcontents/{id}` | v1.0, beta | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgChatMessageHostedContent, Get-MgBetaChatMessageHostedContent |
| POST | `/contacts/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgContactMemberGroup, Confirm-MgBetaContactMemberGroup |
| POST | `/contacts/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgContactMemberObject, Confirm-MgBetaContactMemberObject |
| POST | `/contacts/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgContactMemberGroup, Get-MgBetaContactMemberGroup |
| POST | `/contacts/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgContactMemberObject, Get-MgBetaContactMemberObject |
| POST | `/devices/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgDeviceMemberGroup, Confirm-MgBetaDeviceMemberGroup |
| POST | `/devices/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgDeviceMemberObject, Confirm-MgBetaDeviceMemberObject |
| PATCH | `/devices/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Update-MgBetaDeviceExtension, Update-MgDeviceExtension |
| DELETE | `/devices/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgBetaDeviceExtension, Remove-MgDeviceExtension |
| POST | `/devices/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDeviceMemberGroup, Get-MgBetaDeviceMemberGroup |
| POST | `/devices/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDeviceMemberObject, Get-MgBetaDeviceMemberObject |
| POST | `/directory/administrativeunits/{id}/members` | v1.0, beta | Application, Delegated |  | Group.Create (Application), AdministrativeUnit.ReadWrite.All (Delegated) | New-MgDirectoryAdministrativeUnitMember, New-MgBetaDirectoryAdministrativeUnitMember |
| POST | `/directory/administrativeUnits/{id}/members/$ref` | v1.0 | Application, Delegated |  | Group.Create (Application), AdministrativeUnit.Read.All (Delegated) | New-MgDirectoryAdministrativeUnitMemberByRef |
| DELETE | `/directory/deletedItems/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgDirectoryDeletedItem, Remove-MgBetaDirectoryDeletedItem |
| POST | `/directory/deletedItems/{id}/restore` | v1.0, beta | Application, Delegated | Delegated | User.DeleteRestore.All (Application) | Restore-MgDirectoryDeletedItem, Restore-MgBetaDirectoryDeletedItem |
| POST | `/directory/deletedItems/getUserOwnedObjects` | v1.0, beta | Application, Delegated |  | Group.Read.All (Application) |  |
| DELETE | `/directoryObjects/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgDirectoryObject, Remove-MgBetaDirectoryObject |
| POST | `/directoryObjects/{id}/checkMemberGroups` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application), User.Read (Delegated) | Confirm-MgDirectoryObjectMemberGroup, Confirm-MgBetaDirectoryObjectMemberGroup |
| POST | `/directoryObjects/{id}/checkMemberObjects` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application), User.Read (Delegated) | Confirm-MgDirectoryObjectMemberObject, Confirm-MgBetaDirectoryObjectMemberObject |
| POST | `/directoryObjects/{id}/getMemberGroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDirectoryObjectMemberGroup, Get-MgBetaDirectoryObjectMemberGroup |
| POST | `/directoryObjects/{id}/getMemberObjects` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application), User.Read (Delegated) | Get-MgDirectoryObjectMemberObject, Get-MgBetaDirectoryObjectMemberObject |
| POST | `/directoryObjects/validateProperties` | v1.0, beta | Application |  | Group.Read.All (Application) | Test-MgDirectoryObjectProperty, Test-MgBetaDirectoryObjectProperty |
| POST | `/drive/items/{id}/children` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) |  |
| PATCH | `/drive/items/{id}/extensions/{id}` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) |  |
| DELETE | `/drive/items/{id}/extensions/{id}` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) |  |
| GET | `/drive/root/createdByUser/planner/plans` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) |  |
| GET | `/drive/root/createdbyuser/planner/tasks` | beta | Delegated |  | Tasks.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveItem, Get-MgBetaDriveItem |
| GET | `/drives/{id}/root:/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/groupLifecyclePolicies/renewGroup` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaRenewGroupLifecyclePolicy |
| GET | `/groups` | v1.0, beta | Application, Delegated |  | Group.ReadBasic.All (Application) | Get-MgGroup, Get-MgBetaGroup |
| POST | `/groups` | v1.0, beta | Application, Delegated | Delegated | Group.Create (Application) | New-MgGroup, New-MgBetaGroup |
| PATCH | `/groups(uniqueName='uniqueName')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgGroupByUniqueName, Update-MgBetaGroupByUniqueName |
| GET | `/groups/{id}` | v1.0, beta | Application, Delegated |  | Group-NestingSupport.ReadWrite.All (Application) | Get-MgGroup, Get-MgBetaGroup |
| PATCH | `/groups/{id}` | v1.0, beta | Application, Delegated |  | Group-NestingSupport.ReadWrite.All (Application), Device.Read.All (Delegated) | Update-MgGroup, Update-MgBetaGroup |
| DELETE | `/groups/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgGroup, Remove-MgBetaGroup |
| POST | `/groups/{id}/acceptedsenders` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/groups/{id}/acceptedsenders` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/acceptedSenders` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupAcceptedSender, Get-MgBetaGroupAcceptedSender |
| POST | `/groups/{id}/acceptedSenders/$ref` | v1.0, beta | Delegated | Delegated |  | New-MgGroupAcceptedSenderByRef, New-MgBetaGroupAcceptedSenderByRef |
| DELETE | `/groups/{id}/acceptedSenders/$ref?$id={id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/groups/{id}/acceptedSenders/$ref?$id=https://graph.microsoft.com/v1.0/groups/{id}` | v1.0 | Delegated | Delegated |  |  |
| DELETE | `/groups/{id}/acceptedSenders/$ref?$id=https://graph.microsoft.com/v1.0/users/{id}` | v1.0 | Delegated | Delegated |  |  |
| POST | `/groups/{id}/addFavorite` | v1.0, beta | Delegated | Delegated |  | Add-MgGroupFavorite, Add-MgBetaGroupFavorite |
| POST | `/groups/{id}/assignLicense` | v1.0, beta | Application, Delegated |  | LicenseAssignment.ReadWrite.All (Application) | Set-MgGroupLicense, Set-MgBetaGroupLicense |
| GET | `/groups/{id}/calendar` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupCalendar, Get-MgBetaGroupCalendar |
| PATCH | `/groups/{id}/calendar` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/calendar/events` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupCalendarEvent, Get-MgBetaGroupCalendarEvent |
| POST | `/groups/{id}/calendar/events` | v1.0, beta | Delegated | Delegated |  | New-MgGroupCalendarEvent, New-MgBetaGroupCalendarEvent |
| GET | `/groups/{id}/calendar/events/{id}` | v1.0, beta | Delegated |  | Calendars.ReadBasic (Delegated) | Get-MgGroupCalendarEvent, Get-MgBetaGroupCalendarEvent |
| PATCH | `/groups/{id}/calendar/events/{id}` | v1.0, beta | Delegated |  | Calendars.ReadWrite (Delegated) | Update-MgGroupCalendarEvent, Update-MgBetaGroupCalendarEvent |
| DELETE | `/groups/{id}/calendar/events/{id}` | v1.0, beta | Delegated |  | Calendars.ReadWrite (Delegated) | Remove-MgGroupCalendarEvent, Remove-MgBetaGroupCalendarEvent |
| GET | `/groups/{id}/calendarView?startDateTime={id}&endDateTime={id}` | v1.0, beta | Delegated |  | Group.Read.All (Delegated) |  |
| POST | `/groups/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Confirm-MgGroupMemberGroup, Confirm-MgBetaGroupMemberGroup |
| POST | `/groups/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Confirm-MgGroupMemberObject, Confirm-MgBetaGroupMemberObject |
| GET | `/groups/{id}/cloudLicensing/assignments` | v1.0, beta | Delegated |  | User.Read.All (Delegated) |  |
| POST | `/groups/{id}/cloudLicensing/assignments` | beta | Application, Delegated |  | AgentIdUser.ReadWrite.All (Application) |  |
| GET | `/groups/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application, Delegated |  | User.Read.All (Application) |  |
| PATCH | `/groups/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application, Delegated |  | AgentIdUser.ReadWrite.All (Application) |  |
| DELETE | `/groups/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application, Delegated |  | AgentIdUser.ReadWrite.All (Application) |  |
| GET | `/groups/{id}/cloudLicensing/assignments/{id}/allotment` | v1.0, beta | Application, Delegated |  | User.Read.All (Application) |  |
| PUT | `/groups/{id}/cloudLicensing/assignments/{id}/allotment/$ref` | v1.0, beta | Application, Delegated |  | AgentIdUser.ReadWrite.All (Application) |  |
| PUT | `/groups/{id}/cloudLicensing/assignments/{id}/assignedTo/$ref` | v1.0, beta | Application, Delegated |  | AgentIdUser.ReadWrite.All (Application) |  |
| POST | `/groups/{id}/cloudLicensing/assignments/reprocessAssignments` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/groups/{id}/cloudLicensing/usageRights` | beta | Application, Delegated |  | User.Read.All (Application) |  |
| GET | `/groups/{id}/cloudLicensing/usageRights/{id}` | v1.0, beta | Application, Delegated |  | User.Read.All (Application) |  |
| GET | `/groups/{id}/cloudLicensing/usageRights/{id}/assignments` | v1.0, beta | Application, Delegated |  | User.Read.All (Application) |  |
| GET | `/groups/{id}/conversations` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Application) | Get-MgGroupConversation, Get-MgBetaGroupConversation |
| POST | `/groups/{id}/conversations` | v1.0, beta | Delegated | Delegated |  | New-MgGroupConversation, New-MgBetaGroupConversation |
| GET | `/groups/{id}/conversations/{id}` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Application) | Get-MgGroupConversation, Get-MgBetaGroupConversation |
| DELETE | `/groups/{id}/conversations/{id}` | v1.0, beta | Application, Delegated |  | Group-Conversation.ReadWrite.All (Application) | Remove-MgGroupConversation, Remove-MgBetaGroupConversation |
| GET | `/groups/{id}/conversations/{id}/threads` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Application) | Get-MgGroupConversationThread, Get-MgBetaGroupConversationThread |
| POST | `/groups/{id}/conversations/{id}/threads` | v1.0, beta | Delegated |  | Group-Conversation.ReadWrite.All (Delegated) | New-MgGroupConversationThread, New-MgBetaGroupConversationThread |
| GET | `/groups/{id}/conversations/{id}/threads/{id}` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Application) | Get-MgGroupConversationThread, Get-MgBetaGroupConversationThread |
| PATCH | `/groups/{id}/conversations/{id}/threads/{id}` | v1.0, beta | Application, Delegated |  | Group-Conversation.ReadWrite.All (Application) | Update-MgGroupConversationThread, Update-MgBetaGroupConversationThread |
| DELETE | `/groups/{id}/conversations/{id}/threads/{id}` | v1.0, beta | Application, Delegated |  | Group-Conversation.ReadWrite.All (Application) | Remove-MgGroupConversationThread, Remove-MgBetaGroupConversationThread |
| GET | `/groups/{id}/conversations/{id}/threads/{id}/posts` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Application) | Get-MgGroupConversationThreadPost, Get-MgBetaGroupConversationThreadPost |
| GET | `/groups/{id}/conversations/{id}/threads/{id}/posts/{id}` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Application) | Get-MgGroupConversationThreadPost, Get-MgBetaGroupConversationThreadPost |
| GET | `/groups/{id}/conversations/{id}/threads/{id}/posts/{id}/attachments` | v1.0, beta | Delegated |  | Group-Conversation.Read.All (Delegated) | Get-MgGroupConversationThreadPostAttachment, Get-MgBetaGroupConversationThreadPostAttachment |
| POST | `/groups/{id}/conversations/{id}/threads/{id}/posts/{id}/forward` | v1.0, beta | Application, Delegated |  | Group-Conversation.ReadWrite.All (Application) | Invoke-MgForwardGroupConversationThreadPost, Invoke-MgBetaForwardGroupConversationThreadPost |
| POST | `/groups/{id}/conversations/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Application, Delegated | Delegated | Group-Conversation.ReadWrite.All (Application) | Invoke-MgReplyGroupConversationThreadPost, Invoke-MgBetaReplyGroupConversationThreadPost |
| POST | `/groups/{id}/conversations/{id}/threads/{id}/reply` | v1.0, beta | Delegated | Delegated |  | Invoke-MgReplyGroupConversationThread, Invoke-MgBetaReplyGroupConversationThread |
| GET | `/groups/{id}/drive/items/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/root:/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/endpoints` | beta | Application, Delegated |  | Group.Read.All (Application) | Get-MgBetaGroupEndpoint |
| GET | `/groups/{id}/endpoints/{id}` | beta | Application, Delegated |  | Group.Read.All (Application) | Get-MgBetaGroupEndpoint |
| GET | `/groups/{id}/events` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupEvent, Get-MgBetaGroupEvent |
| POST | `/groups/{id}/events` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgGroupEvent, New-MgBetaGroupEvent |
| GET | `/groups/{id}/events/{id}` | v1.0, beta | Delegated |  | Calendars.ReadBasic (Delegated) | Get-MgGroupEvent, Get-MgBetaGroupEvent |
| PATCH | `/groups/{id}/events/{id}` | v1.0, beta | Delegated |  | Calendars.ReadWrite (Delegated) | Update-MgGroupEvent, Update-MgBetaGroupEvent |
| DELETE | `/groups/{id}/events/{id}` | v1.0, beta | Delegated |  | Calendars.ReadWrite (Delegated) | Remove-MgGroupEvent, Remove-MgBetaGroupEvent |
| PATCH | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Update-MgBetaGroupEventExtension, Update-MgGroupEventExtension |
| DELETE | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgBetaGroupEventExtension, Remove-MgGroupEventExtension |
| PATCH | `/groups/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Update-MgBetaGroupExtension, Update-MgGroupExtension |
| DELETE | `/groups/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgBetaGroupExtension, Remove-MgGroupExtension |
| POST | `/groups/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberGroup, Get-MgBetaGroupMemberGroup |
| POST | `/groups/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberObject, Get-MgBetaGroupMemberObject |
| GET | `/groups/{id}/members` | v1.0, beta | Application, Delegated |  | Member.Read.Hidden (Application) | Get-MgGroupMember, Get-MgBetaGroupMember |
| DELETE | `/groups/{id}/members/{id}` | v1.0, beta | Application, Delegated |  | GroupMember.ReadWrite.All (Application) |  |
| DELETE | `/groups/{id}/members/{id}/$ref` | v1.0, beta | Application, Delegated |  | GroupMember.ReadWrite.All (Application) | Remove-MgGroupMemberDirectoryObjectByRef, Remove-MgBetaGroupMemberDirectoryObjectByRef |
| GET | `/groups/{id}/owners` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupOwner, Get-MgBetaGroupOwner |
| POST | `/groups/{id}/owners` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/groups/{id}/owners/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/groups/{id}/owners/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgGroupOwnerDirectoryObjectByRef, Remove-MgBetaGroupOwnerDirectoryObjectByRef |
| POST | `/groups/{id}/owners/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgGroupOwnerByRef, New-MgBetaGroupOwnerByRef |
| GET | `/groups/{id}/permissionGrants` | v1.0, beta | Application, Delegated |  | GroupMember.Read.All (Application) | Get-MgGroupPermissionGrant, Get-MgBetaGroupPermissionGrant |
| PUT | `/groups/{id}/photo` | v1.0, beta | Application, Delegated |  | ProfilePhoto.ReadWrite.All (Application) |  |
| PATCH | `/groups/{id}/photo` | v1.0, beta | Application, Delegated |  | ProfilePhoto.ReadWrite.All (Application) |  |
| DELETE | `/groups/{id}/photo` | v1.0, beta | Application, Delegated |  | ProfilePhoto.ReadWrite.All (Application) | Remove-MgGroupPhoto, Remove-MgBetaGroupPhoto |
| GET | `/groups/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgGroupPhotoContent, Get-MgBetaGroupPhotoContent |
| GET | `/groups/{id}/planner/plans` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgGroupPlannerPlan, Get-MgBetaGroupPlannerPlan |
| POST | `/groups/{id}/rejectedsenders` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/groups/{id}/rejectedsenders` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/rejectedSenders` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupRejectedSender, Get-MgBetaGroupRejectedSender |
| POST | `/groups/{id}/rejectedSenders/$ref` | v1.0, beta | Delegated | Delegated |  | New-MgGroupRejectedSenderByRef, New-MgBetaGroupRejectedSenderByRef |
| DELETE | `/groups/{id}/rejectedSenders/$ref?$id={id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/groups/{id}/rejectedSenders/$ref?$id=https://graph.microsoft.com/v1.0/groups/{id}` | v1.0 | Delegated | Delegated |  |  |
| DELETE | `/groups/{id}/rejectedSenders/$ref?$id=https://graph.microsoft.com/v1.0/users/{id}` | v1.0 | Delegated | Delegated |  |  |
| POST | `/groups/{id}/removeFavorite` | v1.0, beta | Delegated | Delegated |  | Remove-MgGroupFavorite, Remove-MgBetaGroupFavorite |
| POST | `/groups/{id}/renew` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgRenewGroup, Invoke-MgBetaRenewGroup |
| POST | `/groups/{id}/resetUnseenCount` | v1.0, beta | Delegated | Delegated |  | Reset-MgGroupUnseenCount, Reset-MgBetaGroupUnseenCount |
| POST | `/groups/{id}/retryServiceProvisioning` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgRetryGroupServiceProvisioning, Invoke-MgBetaRetryGroupServiceProvisioning |
| GET | `/groups/{id}/settings` | v1.0, beta | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgGroupSetting, Get-MgBetaGroupSetting |
| GET | `/groups/{id}/settings/{id}` | v1.0, beta | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgGroupSetting, Get-MgBetaGroupSetting |
| GET | `/groups/{id}/sponsorOf` | beta | Application, Delegated |  | Group.Read.All (Application) |  |
| GET | `/groups/{id}/sponsorOf/$count` | beta | Application, Delegated |  | Group.Read.All (Application) |  |
| GET | `/groups/{id}/sponsorOf/microsoft.graph.agentIdentity` | beta | Application, Delegated |  | Group.Read.All (Application) |  |
| GET | `/groups/{id}/sponsorOf/microsoft.graph.agentIdentityBlueprint` | beta | Application, Delegated |  | Group.Read.All (Application) |  |
| GET | `/groups/{id}/sponsorOf/microsoft.graph.agentIdentityBlueprintPrincipal` | beta | Application, Delegated |  | Group.Read.All (Application) |  |
| GET | `/groups/{id}/sponsorOf/microsoft.graph.agentUser` | beta | Application, Delegated |  | Group.Read.All (Application) |  |
| GET | `/groups/{id}/sponsorOf/microsoft.graph.application` | beta | Application, Delegated |  | Group.Read.All (Application) |  |
| GET | `/groups/{id}/sponsorOf/microsoft.graph.servicePrincipal` | beta | Application, Delegated |  | Group.Read.All (Application) |  |
| GET | `/groups/{id}/sponsorOf/microsoft.graph.user` | beta | Application, Delegated |  | Group.Read.All (Application) |  |
| POST | `/groups/{id}/subscribeByMail` | v1.0, beta | Delegated | Delegated |  | Invoke-MgSubscribeGroupByMail, Invoke-MgBetaSubscribeGroupByMail |
| PUT | `/groups/{id}/team` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgGroupTeam, Set-MgBetaGroupTeam |
| GET | `/groups/{id}/threads` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Application) | Get-MgGroupThread, Get-MgBetaGroupThread |
| POST | `/groups/{id}/threads` | v1.0, beta | Delegated | Delegated |  | New-MgGroupThread, New-MgBetaGroupThread |
| GET | `/groups/{id}/threads/{id}` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Application) | Get-MgGroupThread, Get-MgBetaGroupThread |
| PATCH | `/groups/{id}/threads/{id}` | v1.0, beta | Application, Delegated |  | Group-Conversation.ReadWrite.All (Application) | Update-MgGroupThread, Update-MgBetaGroupThread |
| DELETE | `/groups/{id}/threads/{id}` | v1.0, beta | Application, Delegated |  | Group-Conversation.ReadWrite.All (Application) | Remove-MgGroupThread, Remove-MgBetaGroupThread |
| GET | `/groups/{id}/threads/{id}/posts` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Application) | Get-MgGroupThreadPost, Get-MgBetaGroupThreadPost |
| GET | `/groups/{id}/threads/{id}/posts/{id}` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Application) | Get-MgGroupThreadPost, Get-MgBetaGroupThreadPost |
| GET | `/groups/{id}/threads/{id}/posts/{id}/attachments` | v1.0, beta | Delegated |  | Group-Conversation.Read.All (Delegated) | Get-MgGroupThreadPostAttachment, Get-MgBetaGroupThreadPostAttachment |
| PATCH | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Update-MgBetaGroupThreadPostExtension, Update-MgGroupThreadPostExtension |
| DELETE | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgBetaGroupThreadPostExtension, Remove-MgGroupThreadPostExtension |
| POST | `/groups/{id}/threads/{id}/posts/{id}/forward` | v1.0, beta | Application, Delegated |  | Group-Conversation.ReadWrite.All (Application) | Invoke-MgForwardGroupThreadPost, Invoke-MgBetaForwardGroupThreadPost |
| POST | `/groups/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Application, Delegated | Delegated | Group-Conversation.ReadWrite.All (Application) | Invoke-MgReplyGroupThreadPost, Invoke-MgBetaReplyGroupThreadPost |
| POST | `/groups/{id}/threads/{id}/reply` | v1.0, beta | Delegated | Delegated |  | Invoke-MgReplyGroupThread, Invoke-MgBetaReplyGroupThread |
| GET | `/groups/{id}/transitiveMembers` | v1.0, beta | Application, Delegated |  | Member.Read.Hidden (Application) | Get-MgGroupTransitiveMember, Get-MgBetaGroupTransitiveMember |
| POST | `/groups/{id}/unsubscribeByMail` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgGraphGroup, Invoke-MgBetaGraphGroup |
| POST | `/groups/{id}/validateProperties` | v1.0, beta | Application, Delegated |  | Group.Read.All (Application) | Test-MgGroupProperty, Test-MgBetaGroupProperty |
| GET | `/groups/delta` | v1.0, beta | Application, Delegated |  | Group.ReadBasic.All (Application) | Get-MgGroupDelta, Get-MgBetaGroupDelta |
| GET | `/groups/dynamicMembershipProcessingStatus(state={id},dynamicMembershipPriority={id})` | beta | Application, Delegated |  | GroupMember.Read.All (Application) |  |
| GET | `/groupSettings` | v1.0 | Application, Delegated |  | GroupSettings.Read.All (Application) |  |
| GET | `/groupSettings/{id}` | v1.0 | Application, Delegated |  | GroupSettings.Read.All (Application) |  |
| GET | `/me/calendar` | v1.0, beta | Delegated | Delegated |  | Get-MgUserDefaultCalendar, Get-MgBetaUserDefaultCalendar |
| PATCH | `/me/calendar` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/calendar/events` | v1.0, beta | Delegated | Delegated |  | Get-MgUserDefaultCalendarEvent, Get-MgBetaUserDefaultCalendarEvent |
| POST | `/me/calendar/events` | v1.0, beta | Delegated | Delegated |  | New-MgUserDefaultCalendarEvent, New-MgBetaUserDefaultCalendarEvent |
| DELETE | `/me/calendar/events/{id}/attachments/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/calendars` | v1.0, beta | Delegated | Delegated |  | New-MgUserCalendar, New-MgBetaUserCalendar |
| GET | `/me/chats/{id}/messages/{id}` | v1.0, beta | Delegated |  | Chat.Read (Delegated) | Get-MgAllUserChatMessage, Get-MgBetaAllUserChatMessage |
| POST | `/me/checkmembergroups` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Confirm-MgUserMemberGroup, Confirm-MgBetaUserMemberGroup |
| POST | `/me/checkmemberobjects` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Confirm-MgUserMemberObject, Confirm-MgBetaUserMemberObject |
| GET | `/me/cloudLicensing/usageRights/{id}` | beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/usageRights/{id}/assignments` | beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) |  |
| POST | `/me/contactFolders` | v1.0, beta | Delegated | Delegated |  | New-MgUserContactFolder, New-MgBetaUserContactFolder |
| GET | `/me/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactFolderContactPhotoContent, Get-MgBetaUserContactFolderContactPhotoContent |
| PUT | `/me/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.ReadWrite (Application) | Set-MgUserContactFolderContactPhotoContent, Set-MgBetaUserContactFolderContactPhotoContent |
| PATCH | `/me/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.ReadWrite (Application) |  |
| POST | `/me/contacts` | v1.0, beta | Delegated | Delegated |  | New-MgUserContact, New-MgBetaUserContact |
| GET | `/me/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactPhotoContent, Get-MgBetaUserContactPhotoContent |
| PUT | `/me/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.ReadWrite (Application) | Set-MgUserContactPhotoContent, Set-MgBetaUserContactPhotoContent |
| PATCH | `/me/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.ReadWrite (Application) |  |
| GET | `/me/drive/items/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/root` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/root:/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/me/events` | v1.0, beta | Delegated | Delegated |  | New-MgUserEvent, New-MgBetaUserEvent |
| DELETE | `/me/events/{id}/attachments/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserEventAttachment, Remove-MgBetaUserEventAttachment |
| DELETE | `/me/extensions/{id}` | v1.0 | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgUserExtension |
| POST | `/me/getmembergroups` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Get-MgUserMemberGroup, Get-MgBetaUserMemberGroup |
| POST | `/me/getmemberobjects` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |
| POST | `/me/mailFolders` | v1.0, beta | Delegated | Delegated |  | New-MgUserMailFolder, New-MgBetaUserMailFolder |
| POST | `/me/mailFolders/{id}/messages` | v1.0, beta | Delegated | Delegated |  | New-MgUserMailFolderMessage, New-MgBetaUserMailFolderMessage |
| POST | `/me/messages` | v1.0, beta | Delegated | Delegated |  | New-MgUserMessage, New-MgBetaUserMessage |
| POST | `/me/notes` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/outlook/taskFolders` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTaskFolder |
| POST | `/me/outlook/taskFolders/{id}/tasks` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTaskFolderTask |
| POST | `/me/outlook/taskGroups/{id}/taskFolders` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTaskGroupTaskFolder |
| POST | `/me/outlook/taskGroups/{id}/taskFolders/{id}/tasks` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTaskGroupTaskFolderTask |
| POST | `/me/outlook/tasks` | beta | Delegated | Delegated |  | New-MgBetaUserOutlookTask |
| GET | `/me/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserPhotoContent, Get-MgBetaUserPhotoContent |
| DELETE | `/me/photo/$value` | v1.0, beta | Application, Delegated |  | ProfilePhoto.ReadWrite.All (Application) | Remove-MgUserPhotoContent, Remove-MgBetaUserPhotoContent |
| PATCH | `/me/planner` | beta | Delegated |  | Tasks.ReadWrite (Delegated) | Update-MgBetaUserPlanner |
| GET | `/me/planner/all/delta` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaUserPlannerAllDelta |
| GET | `/me/planner/plans` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgUserPlannerPlan, Get-MgBetaUserPlannerPlan |
| GET | `/me/planner/tasks` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgUserPlannerTask, Get-MgBetaUserPlannerTask |
| POST | `/me/todo/lists` | v1.0 | Delegated | Delegated |  | New-MgUserTodoList |
| POST | `/me/todo/lists?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Delegated | Delegated |  | New-MgBetaUserTodoList |
| DELETE | `/me/todo/lists/{id}/extensions/{id}` | v1.0 | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgUserTodoListExtension |
| POST | `/me/todo/lists/{id}/tasks` | v1.0 | Delegated | Delegated |  | New-MgUserTodoListTask |
| POST | `/me/todo/lists/{id}/tasks?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Delegated | Delegated |  | New-MgBetaUserTodoListTask |
| DELETE | `/me/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0 | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgUserTodoListTaskExtension |
| PATCH | `/organization/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Update-MgOrganizationExtension, Update-MgBetaOrganizationExtension |
| DELETE | `/organization/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgOrganizationExtension, Remove-MgBetaOrganizationExtension |
| GET | `/planner/buckets` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerBucket, Get-MgBetaPlannerBucket |
| POST | `/planner/buckets` | v1.0, beta | Delegated |  | Tasks.ReadWrite (Delegated) | New-MgPlannerBucket, New-MgBetaPlannerBucket |
| GET | `/planner/buckets/{id}` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerBucket, Get-MgBetaPlannerBucket |
| PATCH | `/planner/buckets/{id}` | v1.0, beta | Delegated |  | Tasks.ReadWrite (Delegated) | Update-MgPlannerBucket, Update-MgBetaPlannerBucket |
| DELETE | `/planner/buckets/{id}` | v1.0, beta | Delegated |  | Tasks.ReadWrite (Delegated) | Remove-MgPlannerBucket, Remove-MgBetaPlannerBucket |
| GET | `/planner/buckets/{id}/tasks` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerBucketTask, Get-MgBetaPlannerBucketTask |
| GET | `/planner/plans` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerPlan, Get-MgBetaPlannerPlan |
| POST | `/planner/plans` | v1.0, beta | Delegated |  | Tasks.ReadWrite (Delegated) | New-MgPlannerPlan, New-MgBetaPlannerPlan |
| GET | `/planner/plans/{id}` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerPlan, Get-MgBetaPlannerPlan |
| PATCH | `/planner/plans/{id}` | v1.0, beta | Delegated |  | Tasks.ReadWrite (Delegated) | Update-MgPlannerPlan, Update-MgBetaPlannerPlan |
| DELETE | `/planner/plans/{id}` | v1.0, beta | Delegated |  | Tasks.ReadWrite (Delegated) | Remove-MgPlannerPlan, Remove-MgBetaPlannerPlan |
| GET | `/planner/plans/{id}/buckets` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerPlanBucket, Get-MgBetaPlannerPlanBucket |
| GET | `/planner/plans/{id}/details` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerPlanDetail, Get-MgBetaPlannerPlanDetail |
| PATCH | `/planner/plans/{id}/details` | v1.0, beta | Delegated |  | Tasks.ReadWrite (Delegated) | Update-MgPlannerPlanDetail, Update-MgBetaPlannerPlanDetail |
| GET | `/planner/plans/{id}/tasks` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerPlanTask, Get-MgBetaPlannerPlanTask |
| GET | `/planner/tasks` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerTask, Get-MgBetaPlannerTask |
| POST | `/planner/tasks` | v1.0, beta | Delegated |  | Tasks.ReadWrite (Delegated) | New-MgPlannerTask, New-MgBetaPlannerTask |
| GET | `/planner/tasks/{id}` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerTask, Get-MgBetaPlannerTask |
| PATCH | `/planner/tasks/{id}` | v1.0, beta | Delegated |  | Tasks.ReadWrite (Delegated) | Update-MgPlannerTask, Update-MgBetaPlannerTask |
| DELETE | `/planner/tasks/{id}` | v1.0, beta | Delegated |  | Tasks.ReadWrite (Delegated) | Remove-MgPlannerTask, Remove-MgBetaPlannerTask |
| GET | `/planner/tasks/{id}/assignedToTaskBoardFormat` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerTaskAssignedToTaskBoardFormat, Get-MgBetaPlannerTaskAssignedToTaskBoardFormat |
| PATCH | `/planner/tasks/{id}/assignedToTaskBoardFormat` | v1.0, beta | Delegated |  | Tasks.ReadWrite (Delegated) | Update-MgPlannerTaskAssignedToTaskBoardFormat, Update-MgBetaPlannerTaskAssignedToTaskBoardFormat |
| GET | `/planner/tasks/{id}/bucketTaskBoardFormat` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerTaskBucketTaskBoardFormat, Get-MgBetaPlannerTaskBucketTaskBoardFormat |
| PATCH | `/planner/tasks/{id}/bucketTaskBoardFormat` | v1.0, beta | Delegated |  | Tasks.ReadWrite (Delegated) | Update-MgPlannerTaskBucketTaskBoardFormat, Update-MgBetaPlannerTaskBucketTaskBoardFormat |
| GET | `/planner/tasks/{id}/details` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerTaskDetail, Get-MgBetaPlannerTaskDetail |
| PATCH | `/planner/tasks/{id}/details` | v1.0, beta | Delegated |  | Tasks.ReadWrite (Delegated) | Update-MgPlannerTaskDetail, Update-MgBetaPlannerTaskDetail |
| GET | `/planner/tasks/{id}/progressTaskBoardFormat` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerTaskProgressTaskBoardFormat, Get-MgBetaPlannerTaskProgressTaskBoardFormat |
| PATCH | `/planner/tasks/{id}/progressTaskBoardFormat` | v1.0, beta | Delegated |  | Tasks.ReadWrite (Delegated) | Update-MgPlannerTaskProgressTaskBoardFormat, Update-MgBetaPlannerTaskProgressTaskBoardFormat |
| GET | `/policies/ownerlessGroupPolicy` | v1.0, beta | Delegated |  | Group.Read.All (Delegated) | Get-MgPolicyOwnerlessGroupPolicy, Get-MgBetaPolicyOwnerlessGroupPolicy |
| PATCH | `/policies/ownerlessGroupPolicy` | v1.0, beta | Delegated | Delegated |  | Update-MgPolicyOwnerlessGroupPolicy, Update-MgBetaPolicyOwnerlessGroupPolicy |
| POST | `/serviceprincipals/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgServicePrincipalMemberGroup, Confirm-MgBetaServicePrincipalMemberGroup |
| POST | `/serviceprincipals/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgServicePrincipalMemberObject, Confirm-MgBetaServicePrincipalMemberObject |
| POST | `/serviceprincipals/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberGroup, Get-MgBetaServicePrincipalMemberGroup |
| POST | `/serviceprincipals/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberObject, Get-MgBetaServicePrincipalMemberObject |
| GET | `/settings` | beta | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgBetaDirectorySetting |
| GET | `/settings/{id}` | beta | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgBetaDirectorySetting |
| GET | `/sites/{id}/drive/items/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/root:/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| PATCH | `/sites/{id}/extensions/{id}` | beta | Application, Delegated | Delegated | Files.ReadWrite.All (Application) |  |
| DELETE | `/sites/{id}/extensions/{id}` | beta | Application, Delegated | Delegated | Files.ReadWrite.All (Application) |  |
| GET | `/sites/{id}/lists/{id}/items/{id}/driveItem` | v1.0 | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgSiteListItemDriveItem |
| GET | `/subscriptions` | v1.0, beta | Delegated | Delegated |  | Get-MgSubscription, Get-MgBetaSubscription |
| POST | `/subscriptions` | beta | Delegated | Delegated |  | New-MgBetaSubscription |
| GET | `/subscriptions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaSubscription |
| PATCH | `/subscriptions/{id}` | beta | Delegated | Delegated |  | Update-MgBetaSubscription |
| DELETE | `/subscriptions/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaSubscription |
| POST | `/subscriptions/{id}/reauthorize` | v1.0, beta | Delegated | Delegated |  | Invoke-MgReauthorizeSubscription, Invoke-MgBetaReauthorizeSubscription |
| GET | `/subscriptions/getVapidPublicKey` | v1.0, beta | Delegated | Delegated |  | Get-MgSubscriptionVapidPublicKey, Get-MgBetaSubscriptionVapidPublicKey |
| POST | `/teams` | v1.0, beta | Application, Delegated |  | Team.Create (Application) | New-MgTeam, New-MgBetaTeam |
| PATCH | `/teams/(team-id)/channels/{id}/messages/{id}` | v1.0 | Application, Delegated |  | Chat.UpdatePolicyViolation.All (Application), Chat.ReadWrite (Delegated) |  |
| PATCH | `/teams/(team-id)/channels/{id}/messages/{id}/replies/{id}` | v1.0 | Application, Delegated |  | Chat.UpdatePolicyViolation.All (Application), Chat.ReadWrite (Delegated) |  |
| GET | `/teams/{id}` | v1.0, beta | Application, Delegated |  | TeamSettings.Read.Group (Application), Team.ReadBasic.All (Delegated) | Get-MgTeam, Get-MgBetaTeam |
| PATCH | `/teams/{id}` | v1.0, beta | Application, Delegated |  | TeamSettings.ReadWrite.Group (Application), TeamSettings.ReadWrite.All (Delegated) | Update-MgTeam, Update-MgBetaTeam |
| POST | `/teams/{id}/archive` | v1.0, beta | Application, Delegated |  | TeamSettings.ReadWrite.Group (Application), TeamSettings.ReadWrite.All (Delegated) | Invoke-MgArchiveTeam, Invoke-MgBetaArchiveTeam |
| GET | `/teams/{id}/channels` | v1.0, beta | Application, Delegated |  | ChannelSettings.Read.Group (Application), Channel.ReadBasic.All (Delegated) | Get-MgTeamChannel, Get-MgBetaTeamChannel |
| POST | `/teams/{id}/channels` | v1.0, beta | Application, Delegated |  | Channel.Create.Group (Application), Channel.Create (Delegated) | New-MgTeamChannel, New-MgBetaTeamChannel |
| GET | `/teams/{id}/channels/{id}` | v1.0, beta | Application, Delegated |  | ChannelSettings.Read.Group (Application), Channel.ReadBasic.All (Delegated) | Get-MgTeamChannel, Get-MgBetaTeamChannel |
| PATCH | `/teams/{id}/channels/{id}` | v1.0, beta | Application, Delegated |  | ChannelSettings.ReadWrite.Group (Application), ChannelSettings.ReadWrite.All (Delegated) | Update-MgTeamChannel, Update-MgBetaTeamChannel |
| DELETE | `/teams/{id}/channels/{id}` | v1.0, beta | Application, Delegated |  | Channel.Delete.Group (Application), Channel.Delete.All (Delegated) | Remove-MgTeamChannel, Remove-MgBetaTeamChannel |
| GET | `/teams/{id}/channels/{id}/filesFolder` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgTeamChannelFileFolder, Get-MgBetaTeamChannelFileFolder |
| PATCH | `/teams/{id}/channels/{id}/members/{id}` | v1.0, beta | Application, Delegated |  | ChannelMember.ReadWrite.Group (Application), ChannelMember.ReadWrite.All (Delegated) |  |
| GET | `/teams/{id}/channels/{id}/messages` | v1.0, beta | Application, Delegated |  | ChannelMessage.Read.Group (Application), ChannelMessage.Read.All (Delegated) | Get-MgTeamChannelMessage, Get-MgBetaTeamChannelMessage |
| POST | `/teams/{id}/channels/{id}/messages` | v1.0, beta | Delegated |  | ChannelMessage.Send (Delegated) | New-MgTeamChannelMessage, New-MgBetaTeamChannelMessage |
| GET | `/teams/{id}/channels/{id}/messages/{id}` | v1.0 | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgTeamChannelMessage |
| GET | `/teams/{id}/channels/{id}/messages/{id}/hostedcontents` | v1.0, beta | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgTeamChannelMessageHostedContent, Get-MgBetaTeamChannelMessageHostedContent |
| GET | `/teams/{id}/channels/{id}/messages/{id}/hostedcontents/{id}` | v1.0, beta | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgTeamChannelMessageHostedContent, Get-MgBetaTeamChannelMessageHostedContent |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies` | v1.0, beta | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgTeamChannelMessageReply, Get-MgBetaTeamChannelMessageReply |
| POST | `/teams/{id}/channels/{id}/messages/{id}/replies` | v1.0, beta | Delegated |  | ChatMessage.Send (Delegated) | New-MgTeamChannelMessageReply, New-MgBetaTeamChannelMessageReply |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}` | v1.0 | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgTeamChannelMessageReply |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}/hostedcontents` | v1.0, beta | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgTeamChannelMessageReplyHostedContent, Get-MgBetaTeamChannelMessageReplyHostedContent |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}/hostedcontents/{id}` | v1.0, beta | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgTeamChannelMessageReplyHostedContent, Get-MgBetaTeamChannelMessageReplyHostedContent |
| GET | `/teams/{id}/channels/{id}/messages/delta` | v1.0, beta | Application, Delegated |  | ChannelMessage.Read.Group (Application), ChannelMessage.Read.All (Delegated) | Get-MgTeamChannelMessageDelta, Get-MgBetaTeamChannelMessageDelta |
| GET | `/teams/{id}/channels/{id}/tabs` | v1.0, beta | Application, Delegated |  | TeamsTab.Read.Group (Application), TeamsTab.Read.All (Delegated) | Get-MgTeamChannelTab, Get-MgBetaTeamChannelTab |
| POST | `/teams/{id}/channels/{id}/tabs` | v1.0, beta | Application, Delegated |  | TeamsTab.Create.Group (Application), TeamsTab.Create (Delegated) | New-MgBetaTeamChannelTab, New-MgTeamChannelTab |
| GET | `/teams/{id}/channels/{id}/tabs/{id}` | v1.0, beta | Application, Delegated |  | TeamsTab.Read.Group (Application), TeamsTab.Read.All (Delegated) | Get-MgTeamChannelTab, Get-MgBetaTeamChannelTab |
| PATCH | `/teams/{id}/channels/{id}/tabs/{id}` | v1.0, beta | Application, Delegated |  | TeamsTab.ReadWrite.Group (Application), TeamsTab.ReadWriteSelfForTeam (Delegated) | Update-MgTeamChannelTab, Update-MgBetaTeamChannelTab |
| DELETE | `/teams/{id}/channels/{id}/tabs/{id}` | v1.0, beta | Application, Delegated |  | TeamsTab.Delete.Group (Application), TeamsTab.ReadWriteSelfForTeam (Delegated) | Remove-MgTeamChannelTab, Remove-MgBetaTeamChannelTab |
| POST | `/teams/{id}/clone` | v1.0, beta | Application, Delegated |  | Team.Create (Application) | Copy-MgTeam, Copy-MgBetaTeam |
| GET | `/teams/{id}/installedApps` | v1.0, beta | Application, Delegated |  | TeamsAppInstallation.Read.Group (Application), TeamsAppInstallation.ReadForTeam (Delegated) | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| POST | `/teams/{id}/installedApps` | v1.0, beta | Application, Delegated |  | TeamsAppInstallation.ReadWriteSelfForTeam.All (Application), TeamsAppInstallation.ReadWriteSelfForTeam (Delegated) | New-MgTeamInstalledApp, New-MgBetaTeamInstalledApp |
| GET | `/teams/{id}/installedApps/{id}` | v1.0, beta | Application, Delegated |  | TeamsAppInstallation.Read.Group (Application), TeamsAppInstallation.ReadWriteSelfForTeam (Delegated) | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| DELETE | `/teams/{id}/installedApps/{id}` | v1.0, beta | Application, Delegated |  | TeamsAppInstallation.ReadWriteSelfForTeam.All (Application), TeamsAppInstallation.ReadWriteSelfForTeam (Delegated) | Remove-MgTeamInstalledApp, Remove-MgBetaTeamInstalledApp |
| POST | `/teams/{id}/installedApps/{id}/upgrade` | v1.0, beta | Application, Delegated |  | TeamsAppInstallation.ReadWriteSelfForTeam.All (Application), TeamsAppInstallation.ReadWriteSelfForTeam (Delegated) | Update-MgTeamInstalledApp, Update-MgBetaTeamInstalledApp |
| GET | `/teams/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgTeamPhotoContent, Get-MgBetaTeamPhotoContent |
| GET | `/teams/{id}/schedule` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamSchedule, Get-MgBetaTeamSchedule |
| PUT | `/teams/{id}/schedule` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) | Set-MgTeamSchedule, Set-MgBetaTeamSchedule |
| GET | `/teams/{id}/schedule/offerShiftRequests` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) | Get-MgTeamScheduleOfferShiftRequest, Get-MgBetaTeamScheduleOfferShiftRequest |
| POST | `/teams/{id}/schedule/offerShiftRequests` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) | New-MgTeamScheduleOfferShiftRequest, New-MgBetaTeamScheduleOfferShiftRequest |
| GET | `/teams/{id}/schedule/offerShiftRequests/{id}` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleOfferShiftRequest, Get-MgBetaTeamScheduleOfferShiftRequest |
| POST | `/teams/{id}/schedule/offerShiftRequests/{id}/approve` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) |  |
| POST | `/teams/{id}/schedule/offerShiftRequests/{id}/decline` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) |  |
| GET | `/teams/{id}/schedule/openShiftChangeRequests` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleOpenShiftChangeRequest, Get-MgBetaTeamScheduleOpenShiftChangeRequest |
| POST | `/teams/{id}/schedule/openShiftChangeRequests` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) | New-MgTeamScheduleOpenShiftChangeRequest, New-MgBetaTeamScheduleOpenShiftChangeRequest |
| GET | `/teams/{id}/schedule/openShiftChangeRequests/{id}` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleOpenShiftChangeRequest, Get-MgBetaTeamScheduleOpenShiftChangeRequest |
| POST | `/teams/{id}/schedule/openShiftChangeRequests/{id}/approve` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) |  |
| POST | `/teams/{id}/schedule/openShiftChangeRequests/{id}/decline` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) |  |
| GET | `/teams/{id}/schedule/openShifts` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleOpenShift, Get-MgBetaTeamScheduleOpenShift |
| POST | `/teams/{id}/schedule/openShifts` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) | New-MgTeamScheduleOpenShift, New-MgBetaTeamScheduleOpenShift |
| GET | `/teams/{id}/schedule/openShifts/{id}` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleOpenShift, Get-MgBetaTeamScheduleOpenShift |
| PUT | `/teams/{id}/schedule/openShifts/{id}` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) |  |
| DELETE | `/teams/{id}/schedule/openShifts/{id}` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) | Remove-MgTeamScheduleOpenShift, Remove-MgBetaTeamScheduleOpenShift |
| POST | `/teams/{id}/schedule/openShifts/{id}/stageForDeletion` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) |  |
| GET | `/teams/{id}/schedule/schedulingGroups` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleSchedulingGroup, Get-MgBetaTeamScheduleSchedulingGroup |
| POST | `/teams/{id}/schedule/schedulingGroups` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) | New-MgTeamScheduleSchedulingGroup, New-MgBetaTeamScheduleSchedulingGroup |
| GET | `/teams/{id}/schedule/schedulingGroups/{id}` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleSchedulingGroup, Get-MgBetaTeamScheduleSchedulingGroup |
| PUT | `/teams/{id}/schedule/schedulingGroups/{id}` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) |  |
| DELETE | `/teams/{id}/schedule/schedulingGroups/{id}` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) | Remove-MgTeamScheduleSchedulingGroup, Remove-MgBetaTeamScheduleSchedulingGroup |
| POST | `/teams/{id}/schedule/share` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) | Invoke-MgShareTeamSchedule, Invoke-MgBetaShareTeamSchedule |
| GET | `/teams/{id}/schedule/shifts` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleShift, Get-MgBetaTeamScheduleShift |
| POST | `/teams/{id}/schedule/shifts` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) | New-MgTeamScheduleShift, New-MgBetaTeamScheduleShift |
| GET | `/teams/{id}/schedule/shifts/{id}` | v1.0, beta | Delegated |  | Group.Read.All (Delegated) | Get-MgTeamScheduleShift, Get-MgBetaTeamScheduleShift |
| PUT | `/teams/{id}/schedule/shifts/{id}` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) |  |
| DELETE | `/teams/{id}/schedule/shifts/{id}` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) | Remove-MgTeamScheduleShift, Remove-MgBetaTeamScheduleShift |
| GET | `/teams/{id}/schedule/swapShiftsChangeRequests` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleSwapShiftChangeRequest, Get-MgBetaTeamScheduleSwapShiftChangeRequest |
| POST | `/teams/{id}/schedule/swapShiftsChangeRequests` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) | New-MgTeamScheduleSwapShiftChangeRequest, New-MgBetaTeamScheduleSwapShiftChangeRequest |
| POST | `/teams/{id}/schedule/swapShiftsChangeRequests/{id}/approve` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) |  |
| POST | `/teams/{id}/schedule/swapShiftsChangeRequests/{id}/decline` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) |  |
| GET | `/teams/{id}/schedule/timeOffReasons` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleTimeOffReason, Get-MgBetaTeamScheduleTimeOffReason |
| POST | `/teams/{id}/schedule/timeOffReasons` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) | New-MgTeamScheduleTimeOffReason, New-MgBetaTeamScheduleTimeOffReason |
| GET | `/teams/{id}/schedule/timeOffReasons/{id}` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleTimeOffReason, Get-MgBetaTeamScheduleTimeOffReason |
| PUT | `/teams/{id}/schedule/timeOffReasons/{id}` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) |  |
| DELETE | `/teams/{id}/schedule/timeOffReasons/{id}` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) | Remove-MgTeamScheduleTimeOffReason, Remove-MgBetaTeamScheduleTimeOffReason |
| GET | `/teams/{id}/schedule/timeOffRequests` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleTimeOffRequest, Get-MgBetaTeamScheduleTimeOffRequest |
| GET | `/teams/{id}/schedule/timeOffRequests/{id}` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleTimeOffRequest, Get-MgBetaTeamScheduleTimeOffRequest |
| DELETE | `/teams/{id}/schedule/timeOffRequests/{id}` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) | Remove-MgTeamScheduleTimeOffRequest, Remove-MgBetaTeamScheduleTimeOffRequest |
| POST | `/teams/{id}/schedule/timeOffRequests/{id}/approve` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) |  |
| POST | `/teams/{id}/schedule/timeOffRequests/{id}/decline` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) |  |
| GET | `/teams/{id}/schedule/timesOff` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleTimeOff, Get-MgBetaTeamScheduleTimeOff |
| POST | `/teams/{id}/schedule/timesOff` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) | New-MgTeamScheduleTimeOff, New-MgBetaTeamScheduleTimeOff |
| GET | `/teams/{id}/schedule/timesOff/{id}` | v1.0, beta | Delegated |  | Group.Read.All (Delegated) | Get-MgTeamScheduleTimeOff, Get-MgBetaTeamScheduleTimeOff |
| PUT | `/teams/{id}/schedule/timesOff/{id}` | v1.0, beta | Delegated |  | Group.Read.All (Delegated) |  |
| DELETE | `/teams/{id}/schedule/timesOff/{id}` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) | Remove-MgTeamScheduleTimeOff, Remove-MgBetaTeamScheduleTimeOff |
| POST | `/teams/{id}/unarchive` | v1.0, beta | Application, Delegated |  | TeamSettings.ReadWrite.Group (Application), TeamSettings.ReadWrite.All (Delegated) | Invoke-MgUnarchiveTeam, Invoke-MgBetaUnarchiveTeam |
| POST | `/teams/87654321-0abc-zqf0-321456789q/installedapps` | beta | Application, Delegated |  | TeamsAppInstallation.ReadWriteSelfForTeam.All (Application), TeamsAppInstallation.ReadWriteSelfForTeam (Delegated) |  |
| GET | `/users/{id}/calendar` | v1.0, beta | Delegated | Delegated |  | Get-MgUserDefaultCalendar, Get-MgBetaUserDefaultCalendar |
| PATCH | `/users/{id}/calendar` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/calendar/calendarPermissions` | v1.0, beta | Delegated | Delegated |  | Get-MgUserCalendarPermission, Get-MgBetaUserCalendarPermission |
| POST | `/users/{id}/calendar/calendarPermissions` | v1.0, beta | Delegated | Delegated |  | New-MgUserCalendarPermission, New-MgBetaUserCalendarPermission |
| GET | `/users/{id}/calendar/calendarPermissions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserCalendarPermission, Get-MgBetaUserCalendarPermission |
| PATCH | `/users/{id}/calendar/calendarPermissions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserCalendarPermission, Update-MgBetaUserCalendarPermission |
| GET | `/users/{id}/calendar/events` | v1.0, beta | Delegated | Delegated |  | Get-MgUserDefaultCalendarEvent, Get-MgBetaUserDefaultCalendarEvent |
| POST | `/users/{id}/calendar/events` | v1.0, beta | Delegated | Delegated |  | New-MgUserDefaultCalendarEvent, New-MgBetaUserDefaultCalendarEvent |
| DELETE | `/users/{id}/calendar/events/{id}/attachments/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/calendars` | v1.0, beta | Delegated | Delegated |  | New-MgUserCalendar, New-MgBetaUserCalendar |
| GET | `/users/{id}/chats/{id}/messages/{id}` | v1.0, beta | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgAllUserChatMessage, Get-MgBetaAllUserChatMessage |
| GET | `/users/{id}/chats/{id}/messages/{id}/hostedcontents` | v1.0, beta | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgUserChatMessageHostedContent, Get-MgBetaUserChatMessageHostedContent |
| GET | `/users/{id}/chats/{id}/messages/{id}/hostedcontents/{id}` | v1.0, beta | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgUserChatMessageHostedContent, Get-MgBetaUserChatMessageHostedContent |
| POST | `/users/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgUserMemberGroup, Confirm-MgBetaUserMemberGroup |
| POST | `/users/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgUserMemberObject, Confirm-MgBetaUserMemberObject |
| POST | `/users/{id}/cloudLicensing/assignments/reprocessAssignments` | beta | Application, Delegated |  | AgentIdUser.ReadWrite.All (Application), User.ReadWrite (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/usageRights/{id}` | beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/usageRights/{id}/assignments` | beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) |  |
| POST | `/users/{id}/contactFolders` | v1.0, beta | Delegated | Delegated |  | New-MgUserContactFolder, New-MgBetaUserContactFolder |
| GET | `/users/{id}/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactFolderContactPhotoContent, Get-MgBetaUserContactFolderContactPhotoContent |
| PUT | `/users/{id}/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.ReadWrite (Application) | Set-MgUserContactFolderContactPhotoContent, Set-MgBetaUserContactFolderContactPhotoContent |
| PATCH | `/users/{id}/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.ReadWrite (Application) |  |
| POST | `/users/{id}/contacts` | v1.0, beta | Application, Delegated | Delegated | Contacts.ReadWrite (Application) | New-MgUserContact, New-MgBetaUserContact |
| PATCH | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Update-MgUserContactExtension, Update-MgBetaUserContactExtension |
| DELETE | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgUserContactExtension, Remove-MgBetaUserContactExtension |
| GET | `/users/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactPhotoContent, Get-MgBetaUserContactPhotoContent |
| PUT | `/users/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.ReadWrite (Application) | Set-MgUserContactPhotoContent, Set-MgBetaUserContactPhotoContent |
| PATCH | `/users/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.ReadWrite (Application) |  |
| GET | `/users/{id}/drive/items/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/root` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/root:/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/users/{id}/events` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | New-MgUserEvent, New-MgBetaUserEvent |
| DELETE | `/users/{id}/events/{id}/attachments/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserEventAttachment, Remove-MgBetaUserEventAttachment |
| PATCH | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Update-MgUserEventExtension, Update-MgBetaUserEventExtension |
| DELETE | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgUserEventExtension, Remove-MgBetaUserEventExtension |
| PATCH | `/users/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Update-MgUserExtension, Update-MgBetaUserExtension |
| DELETE | `/users/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgUserExtension, Remove-MgBetaUserExtension |
| POST | `/users/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgUserMemberGroup, Get-MgBetaUserMemberGroup |
| POST | `/users/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |
| POST | `/users/{id}/mailFolders` | v1.0, beta | Delegated | Delegated |  | New-MgUserMailFolder, New-MgBetaUserMailFolder |
| POST | `/users/{id}/messages` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgUserMessage, New-MgBetaUserMessage |

30 more APIs are listed in https://graphpermissions.merill.net/data/graph-permissions.json

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [agentIdentityBlueprintPrincipal](https://learn.microsoft.com/graph/api/resources/agentidentityblueprintprincipal?view=graph-rest-1.0)
- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/alert?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [approvalItem](https://learn.microsoft.com/graph/api/resources/approvalitem?view=graph-rest-1.0)
- [assignedLabel](https://learn.microsoft.com/graph/api/resources/assignedlabel?view=graph-rest-1.0)
- [assignedLicense](https://learn.microsoft.com/graph/api/resources/assignedlicense?view=graph-rest-1.0)
- [attachment](https://learn.microsoft.com/graph/api/resources/attachment?view=graph-rest-1.0)
- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [basetasklist](https://learn.microsoft.com/graph/api/resources/basetasklist?view=graph-rest-1.0)
- [calendar](https://learn.microsoft.com/graph/api/resources/calendar?view=graph-rest-1.0)
- [calendarGroup](https://learn.microsoft.com/graph/api/resources/calendargroup?view=graph-rest-1.0)
- [calendarPermission](https://learn.microsoft.com/graph/api/resources/calendarpermission?view=graph-rest-1.0)
- [callRecording](https://learn.microsoft.com/graph/api/resources/callrecording?view=graph-rest-1.0)
- [callRecord](https://learn.microsoft.com/graph/api/resources/callrecords-callrecord?view=graph-rest-1.0)
- [callTranscript](https://learn.microsoft.com/graph/api/resources/calltranscript?view=graph-rest-1.0)
- [certificateAuthorityDetail](https://learn.microsoft.com/graph/api/resources/certificateauthoritydetail?view=graph-rest-1.0)
- [certificateBasedAuthPki](https://learn.microsoft.com/graph/api/resources/certificatebasedauthpki?view=graph-rest-1.0)
- [change-notifications-api-overview](https://learn.microsoft.com/graph/api/resources/change-notifications-api-overview?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [channelModerationSettings](https://learn.microsoft.com/graph/api/resources/channelmoderationsettings?view=graph-rest-1.0)
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [chatMessage](https://learn.microsoft.com/graph/api/resources/chatmessage?view=graph-rest-1.0)
- [clonableteamparts](https://learn.microsoft.com/graph/api/resources/clonableteamparts?view=graph-rest-1.0)
- [allotment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-allotment?view=graph-rest-1.0)
- [assignment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-assignment?view=graph-rest-1.0)
- [cloudLicensing usageRight](https://learn.microsoft.com/graph/api/resources/cloudlicensing-usageright?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [contactFolder](https://learn.microsoft.com/graph/api/resources/contactfolder?view=graph-rest-1.0)
- [contentSensitivityLabelAssignment](https://learn.microsoft.com/graph/api/resources/contentsensitivitylabelassignment?view=graph-rest-1.0)
- [conversation](https://learn.microsoft.com/graph/api/resources/conversation?view=graph-rest-1.0)
- [conversationMember](https://learn.microsoft.com/graph/api/resources/conversationmember?view=graph-rest-1.0)
- [conversationThread](https://learn.microsoft.com/graph/api/resources/conversationthread?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directory](https://learn.microsoft.com/graph/api/resources/directory?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [directorySetting](https://learn.microsoft.com/graph/api/resources/directorysetting?view=graph-rest-1.0)
- [directorySettingTemplate](https://learn.microsoft.com/graph/api/resources/directorysettingtemplate?view=graph-rest-1.0)
- [drive](https://learn.microsoft.com/graph/api/resources/drive?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [emailDetails](https://learn.microsoft.com/graph/api/resources/emaildetails?view=graph-rest-1.0)
- [Endpoint](https://learn.microsoft.com/graph/api/resources/endpoint?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [extended-properties-overview](https://learn.microsoft.com/graph/api/resources/extended-properties-overview?view=graph-rest-1.0)
- [externalUserProfile](https://learn.microsoft.com/graph/api/resources/externaluserprofile?view=graph-rest-1.0)
- [fileAttachment](https://learn.microsoft.com/graph/api/resources/fileattachment?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [groups-overview](https://learn.microsoft.com/graph/api/resources/groups-overview?view=graph-rest-1.0)
- [groupSetting](https://learn.microsoft.com/graph/api/resources/groupsetting?view=graph-rest-1.0)
- [groupWritebackConfiguration](https://learn.microsoft.com/graph/api/resources/groupwritebackconfiguration?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/healthmonitoring-alert?view=graph-rest-1.0)
- [itemAttachment](https://learn.microsoft.com/graph/api/resources/itemattachment?view=graph-rest-1.0)
- [itemBody](https://learn.microsoft.com/graph/api/resources/itembody?view=graph-rest-1.0)
- [List](https://learn.microsoft.com/graph/api/resources/list?view=graph-rest-1.0)
- [listItem](https://learn.microsoft.com/graph/api/resources/listitem?view=graph-rest-1.0)
- [mailboxFolder](https://learn.microsoft.com/graph/api/resources/mailboxfolder?view=graph-rest-1.0)
- [mailFolder](https://learn.microsoft.com/graph/api/resources/mailfolder?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [multiValueLegacyExtendedProperty](https://learn.microsoft.com/graph/api/resources/multivaluelegacyextendedproperty?view=graph-rest-1.0)
- [note](https://learn.microsoft.com/graph/api/resources/note?view=graph-rest-1.0)
- [offerShiftRequest](https://learn.microsoft.com/graph/api/resources/offershiftrequest?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [openShift](https://learn.microsoft.com/graph/api/resources/openshift?view=graph-rest-1.0)
- [openShiftChangeRequest](https://learn.microsoft.com/graph/api/resources/openshiftchangerequest?view=graph-rest-1.0)
- [openShiftItem](https://learn.microsoft.com/graph/api/resources/openshiftitem?view=graph-rest-1.0)
- [opentypeextension](https://learn.microsoft.com/graph/api/resources/opentypeextension?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [orgContact](https://learn.microsoft.com/graph/api/resources/orgcontact?view=graph-rest-1.0)
- [outlooktask](https://learn.microsoft.com/graph/api/resources/outlooktask?view=graph-rest-1.0)
- [outlooktaskfolder](https://learn.microsoft.com/graph/api/resources/outlooktaskfolder?view=graph-rest-1.0)
- [ownerlessGroupPolicy](https://learn.microsoft.com/graph/api/resources/ownerlessgrouppolicy?view=graph-rest-1.0)
- [pendingExternalUserProfile](https://learn.microsoft.com/graph/api/resources/pendingexternaluserprofile?view=graph-rest-1.0)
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
- [plannerOrderHintsByAssignee](https://learn.microsoft.com/graph/api/resources/plannerorderhintsbyassignee?view=graph-rest-1.0)
- [plannerPlan](https://learn.microsoft.com/graph/api/resources/plannerplan?view=graph-rest-1.0)
- [plannerPlanContainer](https://learn.microsoft.com/graph/api/resources/plannerplancontainer?view=graph-rest-1.0)
- [plannerPlanDetails](https://learn.microsoft.com/graph/api/resources/plannerplandetails?view=graph-rest-1.0)
- [plannerProgressTaskBoardTaskFormat](https://learn.microsoft.com/graph/api/resources/plannerprogresstaskboardtaskformat?view=graph-rest-1.0)
- [plannerRecentPlanReferenceCollection](https://learn.microsoft.com/graph/api/resources/plannerrecentplanreferencecollection?view=graph-rest-1.0)
- [plannerTask](https://learn.microsoft.com/graph/api/resources/plannertask?view=graph-rest-1.0)
- [plannerTaskDetails](https://learn.microsoft.com/graph/api/resources/plannertaskdetails?view=graph-rest-1.0)
- [plannerTaskRecurrence](https://learn.microsoft.com/graph/api/resources/plannertaskrecurrence?view=graph-rest-1.0)
- [plannerUser](https://learn.microsoft.com/graph/api/resources/planneruser?view=graph-rest-1.0)
- [plannerUserIds](https://learn.microsoft.com/graph/api/resources/planneruserids?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [presence](https://learn.microsoft.com/graph/api/resources/presence?view=graph-rest-1.0)
- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printTaskDefinition](https://learn.microsoft.com/graph/api/resources/printtaskdefinition?view=graph-rest-1.0)
- [profilePhoto](https://learn.microsoft.com/graph/api/resources/profilephoto?view=graph-rest-1.0)
- [pullPrintPrinter](https://learn.microsoft.com/graph/api/resources/pullprintprinter?view=graph-rest-1.0)
- [recipient](https://learn.microsoft.com/graph/api/resources/recipient?view=graph-rest-1.0)
- [referenceAttachment](https://learn.microsoft.com/graph/api/resources/referenceattachment?view=graph-rest-1.0)
- [resourceSpecificPermissionGrant](https://learn.microsoft.com/graph/api/resources/resourcespecificpermissiongrant?view=graph-rest-1.0)
- [schedule](https://learn.microsoft.com/graph/api/resources/schedule?view=graph-rest-1.0)
- [schedulingGroup](https://learn.microsoft.com/graph/api/resources/schedulinggroup?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [shift](https://learn.microsoft.com/graph/api/resources/shift?view=graph-rest-1.0)
- [shiftItem](https://learn.microsoft.com/graph/api/resources/shiftitem?view=graph-rest-1.0)
- [singleValueLegacyExtendedProperty](https://learn.microsoft.com/graph/api/resources/singlevaluelegacyextendedproperty?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [subscribedSku](https://learn.microsoft.com/graph/api/resources/subscribedsku?view=graph-rest-1.0)
- [subscription](https://learn.microsoft.com/graph/api/resources/subscription?view=graph-rest-1.0)
- [swapShiftsChangeRequest](https://learn.microsoft.com/graph/api/resources/swapshiftschangerequest?view=graph-rest-1.0)
- [targetOwners](https://learn.microsoft.com/graph/api/resources/targetowners?view=graph-rest-1.0)
- [tasks-identifiers-disclaimer](https://learn.microsoft.com/graph/api/resources/tasks-identifiers-disclaimer?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamsAppPermissionSet](https://learn.microsoft.com/graph/api/resources/teamsapppermissionset?view=graph-rest-1.0)
- [teamsAsyncOperation](https://learn.microsoft.com/graph/api/resources/teamsasyncoperation?view=graph-rest-1.0)
- [teamsTab](https://learn.microsoft.com/graph/api/resources/teamstab?view=graph-rest-1.0)
- [teamvisibilitytype](https://learn.microsoft.com/graph/api/resources/teamvisibilitytype?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
- [timeOff](https://learn.microsoft.com/graph/api/resources/timeoff?view=graph-rest-1.0)
- [timeOffItem](https://learn.microsoft.com/graph/api/resources/timeoffitem?view=graph-rest-1.0)
- [timeOffReason](https://learn.microsoft.com/graph/api/resources/timeoffreason?view=graph-rest-1.0)
- [timeOffRequest](https://learn.microsoft.com/graph/api/resources/timeoffrequest?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
