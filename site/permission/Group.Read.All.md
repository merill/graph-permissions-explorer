# Group.Read.All

> Allows the app to list groups, and to read their properties and all group memberships on behalf of the signed-in user.  Also allows the app to read calendar, conversations, files, and other group content for all groups the signed-in user can access.

Source: https://graphpermissions.merill.net/permission/Group.Read.All.html
Last changed: 2026-12-11 (8 APIs added)
Data checked: 2027-01-01

## Permission types

### Application

- Display name: Read all groups
- Description: Allows the app to read group properties and memberships, and read conversations for all groups, without a signed-in user.
- ID: 5b567255-7703-4780-807c-7be8301ae99b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all groups
- Description: Allows the app to list groups, and to read their properties and all group memberships on behalf of the signed-in user.  Also allows the app to read calendar, conversations, files, and other group content for all groups the signed-in user can access.
- ID: 5f8c59db-677d-491f-a6b8-5f174b11ec1d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## Notes

For Microsoft 365 groups, *Group.** permissions grant the app access to the contents of the group; for example, conversations, files, notes, and so on.

In some cases, an app might need extra permissions to read some group properties like `member` and `memberOf`. For example, if a group has one or more [service principals](https://docs.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-beta&preserve-view=true) as members, the app also needs permissions to read service principals, otherwise Microsoft Graph returns an error or limited information. To read the full information, the app also needs permissions in the organization to read service principals. For more information, see [Limited information returned for inaccessible member objects](https://docs.microsoft.com/graph/permissions-overview#limited-information-returned-for-inaccessible-member-objects).

*Group.** permissions are used to control access to [Microsoft Teams](https://docs.microsoft.com/graph/api/resources/teams-api-overview) resources and APIs. Personal Microsoft accounts are not supported.

*Group.** permissions are also used to control access to [Microsoft Planner](https://docs.microsoft.com/graph/api/resources/planner-overview) resources and APIs. Only delegated permissions are supported for Microsoft Planner APIs; application permissions are not supported. Personal Microsoft accounts are not supported.

## APIs (273)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/cloudLicensing/allotments/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/allotments/{id}/assignments` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/allotments/{id}/assignments/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/assignments` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/assignments/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/assignments/{id}/allotment` | beta | Application, Delegated |  |  |  |
| GET | `/administrativeUnits/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  | Get-MgBetaAdministrativeUnitExtension |
| GET | `/chats/{id}/messages/{id}` | v1.0, beta | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgChatMessage, Get-MgBetaChatMessage |
| GET | `/chats/{id}/messages/{id}/hostedcontents` | v1.0, beta | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgChatMessageHostedContent, Get-MgBetaChatMessageHostedContent |
| GET | `/chats/{id}/messages/{id}/hostedcontents/{id}` | v1.0, beta | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgChatMessageHostedContent, Get-MgBetaChatMessageHostedContent |
| POST | `/contacts/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgContactMemberGroup, Confirm-MgBetaContactMemberGroup |
| POST | `/contacts/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgContactMemberObject, Confirm-MgBetaContactMemberObject |
| GET | `/contacts/{id}/directReports` | v1.0, beta | Application, Delegated |  | OrgContact.Read.All (Application) | Get-MgContactDirectReport, Get-MgBetaContactDirectReport |
| POST | `/contacts/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgContactMemberGroup, Get-MgBetaContactMemberGroup |
| POST | `/contacts/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgContactMemberObject, Get-MgBetaContactMemberObject |
| GET | `/contacts/{id}/manager` | v1.0, beta | Application, Delegated |  | OrgContact.Read.All (Application) | Get-MgContactManager, Get-MgBetaContactManager |
| GET | `/contacts/{id}/memberOf` | v1.0, beta | Application, Delegated |  | OrgContact.Read.All (Application) | Get-MgContactMemberOf, Get-MgBetaContactMemberOf |
| GET | `/contacts/{id}/transitiveMemberOf` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgContactTransitiveMemberOf, Get-MgBetaContactTransitiveMemberOf |
| POST | `/devices/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgDeviceMemberGroup, Confirm-MgBetaDeviceMemberGroup |
| POST | `/devices/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgDeviceMemberObject, Confirm-MgBetaDeviceMemberObject |
| GET | `/devices/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgBetaDeviceExtension, Get-MgDeviceExtension |
| POST | `/devices/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDeviceMemberGroup, Get-MgBetaDeviceMemberGroup |
| POST | `/devices/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDeviceMemberObject, Get-MgBetaDeviceMemberObject |
| GET | `/directory/deletedItems/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItem, Get-MgBetaDirectoryDeletedItem |
| POST | `/directory/deletedItems/getUserOwnedObjects` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.administrativeUnit` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsAdministrativeUnit, Get-MgBetaDirectoryDeletedItemAsAdministrativeUnit |
| GET | `/directory/deletedItems/microsoft.graph.application` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsApplication, Get-MgBetaDirectoryDeletedItemAsApplication |
| GET | `/directory/deletedItems/microsoft.graph.certificateAuthorityDetail` | v1.0, beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.certificateBasedAuthPki` | v1.0, beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.device` | beta | Application, Delegated | Delegated |  | Get-MgBetaDirectoryDeletedItemAsDevice |
| GET | `/directory/deletedItems/microsoft.graph.externalUserProfile` | beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.group` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsGroup, Get-MgBetaDirectoryDeletedItemAsGroup |
| GET | `/directory/deletedItems/microsoft.graph.pendingExternalUserProfile` | beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.servicePrincipal` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsServicePrincipal, Get-MgBetaDirectoryDeletedItemAsServicePrincipal |
| GET | `/directory/deletedItems/microsoft.graph.user` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsUser, Get-MgBetaDirectoryDeletedItemAsUser |
| POST | `/directoryObjects/{id}/checkMemberGroups` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application), User.Read (Delegated) | Confirm-MgDirectoryObjectMemberGroup, Confirm-MgBetaDirectoryObjectMemberGroup |
| POST | `/directoryObjects/{id}/checkMemberObjects` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application), User.Read (Delegated) | Confirm-MgDirectoryObjectMemberObject, Confirm-MgBetaDirectoryObjectMemberObject |
| POST | `/directoryObjects/{id}/getMemberGroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDirectoryObjectMemberGroup, Get-MgBetaDirectoryObjectMemberGroup |
| POST | `/directoryObjects/{id}/getMemberObjects` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application), User.Read (Delegated) | Get-MgDirectoryObjectMemberObject, Get-MgBetaDirectoryObjectMemberObject |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.administrativeUnit')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.application')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.appRoleAssignment')orisof('microsoft.graph.user')` | v1.0 | Delegated | Delegated |  | Get-MgDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.device')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.directoryRole')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.group')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.orgContact')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.servicePrincipal')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.user')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| POST | `/directoryObjects/validateProperties` | v1.0, beta | Application, Delegated | Application, Delegated |  | Test-MgDirectoryObjectProperty, Test-MgBetaDirectoryObjectProperty |
| GET | `/drive/items/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| GET | `/drive/root/createdByUser/planner/plans` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) |  |
| GET | `/drive/root/createdbyuser/planner/tasks` | beta | Delegated |  | Tasks.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}` | v1.0, beta | Application, Delegated |  | Files.Read (Delegated) | Get-MgDriveItem, Get-MgBetaDriveItem |
| GET | `/drives/{id}/root:/{id}` | v1.0, beta | Application, Delegated |  | Files.Read (Delegated) |  |
| GET | `/groups` | v1.0, beta | Application, Delegated |  | Group.ReadBasic.All (Application) | Get-MgGroup, Get-MgBetaGroup |
| GET | `/groups/{id}` | v1.0, beta | Application, Delegated |  | Group-NestingSupport.ReadWrite.All (Application) | Get-MgGroup, Get-MgBetaGroup |
| GET | `/groups/{id}/acceptedSenders` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupAcceptedSender, Get-MgBetaGroupAcceptedSender |
| POST | `/groups/{id}/appRoleAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgGroupAppRoleAssignment, New-MgBetaGroupAppRoleAssignment |
| DELETE | `/groups/{id}/appRoleAssignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgGroupAppRoleAssignment, Remove-MgBetaGroupAppRoleAssignment |
| GET | `/groups/{id}/calendar` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupCalendar, Get-MgBetaGroupCalendar |
| GET | `/groups/{id}/calendar/calendarview` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupCalendarView, Get-MgBetaGroupCalendarView |
| GET | `/groups/{id}/calendar/calendarview/delta` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/calendar/events` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupCalendarEvent, Get-MgBetaGroupCalendarEvent |
| GET | `/groups/{id}/calendar/events/{id}` | v1.0, beta | Delegated |  | Calendars.ReadBasic (Delegated) | Get-MgGroupCalendarEvent, Get-MgBetaGroupCalendarEvent |
| GET | `/groups/{id}/calendarView?startDateTime={id}&endDateTime={id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/calendarview/delta` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Confirm-MgGroupMemberGroup, Confirm-MgBetaGroupMemberGroup |
| POST | `/groups/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Confirm-MgGroupMemberObject, Confirm-MgBetaGroupMemberObject |
| GET | `/groups/{id}/cloudLicensing/assignments` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/groups/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/groups/{id}/cloudLicensing/assignments/{id}/allotment` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/groups/{id}/cloudLicensing/usageRights` | beta | Application, Delegated |  |  |  |
| GET | `/groups/{id}/cloudLicensing/usageRights/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/groups/{id}/cloudLicensing/usageRights/{id}/assignments` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/groups/{id}/conversations` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Delegated) | Get-MgGroupConversation, Get-MgBetaGroupConversation |
| GET | `/groups/{id}/conversations/{id}` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Delegated) | Get-MgGroupConversation, Get-MgBetaGroupConversation |
| GET | `/groups/{id}/conversations/{id}/threads` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Delegated) | Get-MgGroupConversationThread, Get-MgBetaGroupConversationThread |
| GET | `/groups/{id}/conversations/{id}/threads/{id}` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Delegated) | Get-MgGroupConversationThread, Get-MgBetaGroupConversationThread |
| GET | `/groups/{id}/conversations/{id}/threads/{id}/posts` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Delegated) | Get-MgGroupConversationThreadPost, Get-MgBetaGroupConversationThreadPost |
| GET | `/groups/{id}/conversations/{id}/threads/{id}/posts/{id}` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Delegated) | Get-MgGroupConversationThreadPost, Get-MgBetaGroupConversationThreadPost |
| GET | `/groups/{id}/conversations/{id}/threads/{id}/posts/{id}/attachments` | v1.0, beta | Delegated |  | Group-Conversation.Read.All (Delegated) | Get-MgGroupConversationThreadPostAttachment, Get-MgBetaGroupConversationThreadPostAttachment |
| GET | `/groups/{id}/drive/items/{id}` | v1.0, beta | Application, Delegated |  | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/root:/{id}` | v1.0, beta | Application, Delegated |  | Files.Read (Delegated) |  |
| GET | `/groups/{id}/endpoints` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaGroupEndpoint |
| GET | `/groups/{id}/endpoints/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaGroupEndpoint |
| POST | `/groups/{id}/evaluateDynamicMembership` | beta | Delegated | Delegated |  | Test-MgBetaGroupDynamicMembership |
| GET | `/groups/{id}/events` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupEvent, Get-MgBetaGroupEvent |
| GET | `/groups/{id}/events/{id}` | v1.0, beta | Delegated |  | Calendars.ReadBasic (Delegated) | Get-MgGroupEvent, Get-MgBetaGroupEvent |
| GET | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgBetaGroupEventExtension, Get-MgGroupEventExtension |
| GET | `/groups/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgBetaGroupExtension, Get-MgGroupExtension |
| POST | `/groups/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberGroup, Get-MgBetaGroupMemberGroup |
| POST | `/groups/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberObject, Get-MgBetaGroupMemberObject |
| GET | `/groups/{id}/memberOf` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberOf, Get-MgBetaGroupMemberOf |
| GET | `/groups/{id}/members` | v1.0, beta | Application, Delegated |  | Member.Read.Hidden (Application) | Get-MgGroupMember, Get-MgBetaGroupMember |
| GET | `/groups/{id}/organizationalUnitParent` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/groups/{id}/owners` | v1.0, beta | Application, Delegated |  | GroupMember.Read.All (Application) | Get-MgGroupOwner, Get-MgBetaGroupOwner |
| GET | `/groups/{id}/permissionGrants` | v1.0, beta | Application, Delegated |  | GroupMember.Read.All (Application) | Get-MgGroupPermissionGrant, Get-MgBetaGroupPermissionGrant |
| GET | `/groups/{id}/photo` | v1.0, beta | Application, Delegated |  | ProfilePhoto.Read.All (Application) | Get-MgGroupPhoto, Get-MgBetaGroupPhoto |
| GET | `/groups/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgGroupPhotoContent, Get-MgBetaGroupPhotoContent |
| GET | `/groups/{id}/photos` | v1.0, beta | Application, Delegated |  | ProfilePhoto.Read.All (Application) | Get-MgGroupPhoto, Get-MgBetaGroupPhoto |
| GET | `/groups/{id}/photos/{id}` | v1.0, beta | Application, Delegated |  | ProfilePhoto.Read.All (Application) |  |
| GET | `/groups/{id}/planner/plans` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgGroupPlannerPlan, Get-MgBetaGroupPlannerPlan |
| GET | `/groups/{id}/rejectedSenders` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupRejectedSender, Get-MgBetaGroupRejectedSender |
| GET | `/groups/{id}/settings` | v1.0, beta | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgGroupSetting, Get-MgBetaGroupSetting |
| GET | `/groups/{id}/settings/{id}` | v1.0, beta | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgGroupSetting, Get-MgBetaGroupSetting |
| GET | `/groups/{id}/sponsorOf` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/groups/{id}/sponsorOf/$count` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/groups/{id}/sponsorOf/microsoft.graph.agentIdentity` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/groups/{id}/sponsorOf/microsoft.graph.agentIdentityBlueprint` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/groups/{id}/sponsorOf/microsoft.graph.agentIdentityBlueprintPrincipal` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/groups/{id}/sponsorOf/microsoft.graph.agentUser` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/groups/{id}/sponsorOf/microsoft.graph.application` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/groups/{id}/sponsorOf/microsoft.graph.servicePrincipal` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/groups/{id}/sponsorOf/microsoft.graph.user` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/groups/{id}/team` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupTeam, Get-MgBetaGroupTeam |
| GET | `/groups/{id}/team/channels` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupTeamChannel, Get-MgBetaGroupTeamChannel |
| GET | `/groups/{id}/team/channels/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupTeamChannel, Get-MgBetaGroupTeamChannel |
| GET | `/groups/{id}/threads` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Delegated) | Get-MgGroupThread, Get-MgBetaGroupThread |
| GET | `/groups/{id}/threads/{id}` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Delegated) | Get-MgGroupThread, Get-MgBetaGroupThread |
| GET | `/groups/{id}/threads/{id}/posts` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Delegated) | Get-MgGroupThreadPost, Get-MgBetaGroupThreadPost |
| GET | `/groups/{id}/threads/{id}/posts/{id}` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Delegated) | Get-MgGroupThreadPost, Get-MgBetaGroupThreadPost |
| GET | `/groups/{id}/threads/{id}/posts/{id}/attachments` | v1.0, beta | Delegated |  | Group-Conversation.Read.All (Delegated) | Get-MgGroupThreadPostAttachment, Get-MgBetaGroupThreadPostAttachment |
| GET | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgBetaGroupThreadPostExtension, Get-MgGroupThreadPostExtension |
| GET | `/groups/{id}/transitiveMemberOf` | v1.0, beta | Delegated |  | GroupMember.ReadBasic.All (Delegated) | Get-MgGroupTransitiveMemberOf, Get-MgBetaGroupTransitiveMemberOf |
| GET | `/groups/{id}/transitiveMembers` | v1.0, beta | Application, Delegated |  | Member.Read.Hidden (Application) | Get-MgGroupTransitiveMember, Get-MgBetaGroupTransitiveMember |
| POST | `/groups/{id}/validateProperties` | v1.0, beta | Application, Delegated | Application, Delegated |  | Test-MgGroupProperty, Test-MgBetaGroupProperty |
| GET | `/groups/delta` | v1.0, beta | Application, Delegated |  | Group.ReadBasic.All (Application) | Get-MgGroupDelta, Get-MgBetaGroupDelta |
| GET | `/groups/dynamicMembershipProcessingStatus(state={id},dynamicMembershipPriority={id})` | beta | Application, Delegated |  | GroupMember.Read.All (Application) |  |
| POST | `/groups/evaluateDynamicMembership` | beta | Delegated | Delegated |  | Test-MgBetaGroupDynamicMembershipRule |
| GET | `/groupSettings` | v1.0 | Application, Delegated |  | GroupSettings.Read.All (Application) |  |
| GET | `/groupSettings/{id}` | v1.0 | Application, Delegated |  | GroupSettings.Read.All (Application) |  |
| GET | `/me/calendar` | v1.0, beta | Delegated | Delegated |  | Get-MgUserDefaultCalendar, Get-MgBetaUserDefaultCalendar |
| GET | `/me/calendar/events` | v1.0, beta | Delegated | Delegated |  | Get-MgUserDefaultCalendarEvent, Get-MgBetaUserDefaultCalendarEvent |
| GET | `/me/chats/{id}/messages/{id}` | v1.0, beta | Delegated |  | Chat.Read (Delegated) | Get-MgAllUserChatMessage, Get-MgBetaAllUserChatMessage |
| POST | `/me/checkmembergroups` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Confirm-MgUserMemberGroup, Confirm-MgBetaUserMemberGroup |
| POST | `/me/checkmemberobjects` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Confirm-MgUserMemberObject, Confirm-MgBetaUserMemberObject |
| GET | `/me/cloudLicensing/usageRights/{id}` | beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/usageRights/{id}/assignments` | beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/me/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactFolderContactPhotoContent, Get-MgBetaUserContactFolderContactPhotoContent |
| GET | `/me/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactPhotoContent, Get-MgBetaUserContactPhotoContent |
| GET | `/me/drive/items/{id}` | v1.0, beta | Application, Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/root` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/root:/{id}` | v1.0, beta | Application, Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/events/{id}/attachments/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserEventAttachment, Get-MgBetaUserEventAttachment |
| GET | `/me/events/{id}/attachments/{id}/$value` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/getmembergroups` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Get-MgUserMemberGroup, Get-MgBetaUserMemberGroup |
| POST | `/me/getmemberobjects` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |
| GET | `/me/mailFolders/{id}/messages/{id}?$expand=multiValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/me/mailFolders/{id}/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/me/messages/{id}?$expand=multiValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/me/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/me/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserPhotoContent, Get-MgBetaUserPhotoContent |
| GET | `/me/planner` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaUserPlanner |
| GET | `/me/planner/all/delta` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaUserPlannerAllDelta |
| GET | `/me/planner/favoritePlans` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaUserPlannerFavoritePlan |
| GET | `/me/planner/plans` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgUserPlannerPlan, Get-MgBetaUserPlannerPlan |
| GET | `/me/planner/recentPlans` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaUserPlannerRecentPlan |
| GET | `/me/planner/tasks` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgUserPlannerTask, Get-MgBetaUserPlannerTask |
| GET | `/me/transitiveMemberOf` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUserTransitiveMemberOf, Get-MgBetaUserTransitiveMemberOf |
| GET | `/organization/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgOrganizationExtension, Get-MgBetaOrganizationExtension |
| GET | `/planner/buckets` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerBucket, Get-MgBetaPlannerBucket |
| GET | `/planner/buckets/{id}` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerBucket, Get-MgBetaPlannerBucket |
| GET | `/planner/buckets/{id}/tasks` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerBucketTask, Get-MgBetaPlannerBucketTask |
| GET | `/planner/plans` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerPlan, Get-MgBetaPlannerPlan |
| GET | `/planner/plans/{id}` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerPlan, Get-MgBetaPlannerPlan |
| GET | `/planner/plans/{id}/buckets` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerPlanBucket, Get-MgBetaPlannerPlanBucket |
| GET | `/planner/plans/{id}/details` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerPlanDetail, Get-MgBetaPlannerPlanDetail |
| GET | `/planner/plans/{id}/tasks` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerPlanTask, Get-MgBetaPlannerPlanTask |
| GET | `/planner/tasks` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerTask, Get-MgBetaPlannerTask |
| GET | `/planner/tasks/{id}` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerTask, Get-MgBetaPlannerTask |
| GET | `/planner/tasks/{id}/assignedToTaskBoardFormat` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerTaskAssignedToTaskBoardFormat, Get-MgBetaPlannerTaskAssignedToTaskBoardFormat |
| GET | `/planner/tasks/{id}/bucketTaskBoardFormat` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerTaskBucketTaskBoardFormat, Get-MgBetaPlannerTaskBucketTaskBoardFormat |
| GET | `/planner/tasks/{id}/details` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerTaskDetail, Get-MgBetaPlannerTaskDetail |
| GET | `/planner/tasks/{id}/progressTaskBoardFormat` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgPlannerTaskProgressTaskBoardFormat, Get-MgBetaPlannerTaskProgressTaskBoardFormat |
| GET | `/policies/ownerlessGroupPolicy` | v1.0, beta | Delegated | Delegated |  | Get-MgPolicyOwnerlessGroupPolicy, Get-MgBetaPolicyOwnerlessGroupPolicy |
| GET | `/servicePrincipals(appId='{id}')/appRoleAssignments/{id}` | v1.0, beta | Application, Delegated | Delegated |  |  |
| GET | `/servicePrincipals/{id}/appRoleAssignments/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgServicePrincipalAppRoleAssignment, Get-MgBetaServicePrincipalAppRoleAssignment |
| POST | `/serviceprincipals/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgServicePrincipalMemberGroup, Confirm-MgBetaServicePrincipalMemberGroup |
| POST | `/serviceprincipals/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgServicePrincipalMemberObject, Confirm-MgBetaServicePrincipalMemberObject |
| POST | `/serviceprincipals/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberGroup, Get-MgBetaServicePrincipalMemberGroup |
| POST | `/serviceprincipals/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberObject, Get-MgBetaServicePrincipalMemberObject |
| GET | `/settings` | beta | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgBetaDirectorySetting |
| GET | `/settings/{id}` | beta | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgBetaDirectorySetting |
| GET | `/sites/{id}/drive/items/{id}` | v1.0, beta | Application, Delegated |  | Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/root:/{id}` | v1.0, beta | Application, Delegated |  | Files.Read (Delegated) |  |
| GET | `/sites/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| GET | `/sites/{id}/lists/{id}/items/{id}/driveItem` | v1.0 | Application, Delegated |  | Files.Read (Delegated) | Get-MgSiteListItemDriveItem |
| GET | `/subscriptions` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscription, Get-MgBetaSubscription |
| POST | `/subscriptions` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | New-MgSubscription, New-MgBetaSubscription |
| GET | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscription, Get-MgBetaSubscription |
| PATCH | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Update-MgSubscription, Update-MgBetaSubscription |
| DELETE | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Remove-MgSubscription, Remove-MgBetaSubscription |
| POST | `/subscriptions/{id}/reauthorize` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Invoke-MgReauthorizeSubscription, Invoke-MgBetaReauthorizeSubscription |
| GET | `/subscriptions/getVapidPublicKey` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscriptionVapidPublicKey, Get-MgBetaSubscriptionVapidPublicKey |
| GET | `/teams/{id}` | v1.0, beta | Application, Delegated |  | TeamSettings.Read.Group (Application), Team.ReadBasic.All (Delegated) | Get-MgTeam, Get-MgBetaTeam |
| GET | `/teams/{id}/channels` | v1.0, beta | Application, Delegated |  | ChannelSettings.Read.Group (Application), Channel.ReadBasic.All (Delegated) | Get-MgTeamChannel, Get-MgBetaTeamChannel |
| GET | `/teams/{id}/channels/{id}` | v1.0, beta | Application, Delegated |  | ChannelSettings.Read.Group (Application), Channel.ReadBasic.All (Delegated) | Get-MgTeamChannel, Get-MgBetaTeamChannel |
| GET | `/teams/{id}/channels/{id}/filesFolder` | v1.0, beta | Application, Delegated |  | Files.Read (Delegated) | Get-MgTeamChannelFileFolder, Get-MgBetaTeamChannelFileFolder |
| GET | `/teams/{id}/channels/{id}/members` | v1.0, beta | Delegated |  | ChannelMember.Read.All (Delegated) |  |
| GET | `/teams/{id}/channels/{id}/messages` | v1.0, beta | Application, Delegated |  | ChannelMessage.Read.All (Delegated) | Get-MgTeamChannelMessage, Get-MgBetaTeamChannelMessage |
| GET | `/teams/{id}/channels/{id}/messages/{id}` | v1.0 | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgTeamChannelMessage |
| GET | `/teams/{id}/channels/{id}/messages/{id}/hostedcontents` | v1.0, beta | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgTeamChannelMessageHostedContent, Get-MgBetaTeamChannelMessageHostedContent |
| GET | `/teams/{id}/channels/{id}/messages/{id}/hostedcontents/{id}` | v1.0, beta | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgTeamChannelMessageHostedContent, Get-MgBetaTeamChannelMessageHostedContent |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies` | v1.0, beta | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgTeamChannelMessageReply, Get-MgBetaTeamChannelMessageReply |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}` | v1.0 | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgTeamChannelMessageReply |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}/hostedcontents` | v1.0, beta | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgTeamChannelMessageReplyHostedContent, Get-MgBetaTeamChannelMessageReplyHostedContent |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}/hostedcontents/{id}` | v1.0, beta | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgTeamChannelMessageReplyHostedContent, Get-MgBetaTeamChannelMessageReplyHostedContent |
| GET | `/teams/{id}/channels/{id}/messages/delta` | v1.0, beta | Application, Delegated |  | ChannelMessage.Read.All (Delegated) | Get-MgTeamChannelMessageDelta, Get-MgBetaTeamChannelMessageDelta |
| GET | `/teams/{id}/channels/{id}/tabs` | v1.0, beta | Application, Delegated |  | TeamsTab.Read.Group (Application), TeamsTab.Read.All (Delegated) | Get-MgTeamChannelTab, Get-MgBetaTeamChannelTab |
| GET | `/teams/{id}/channels/{id}/tabs/{id}` | v1.0, beta | Application, Delegated |  | TeamsTab.Read.Group (Application), TeamsTab.Read.All (Delegated) | Get-MgTeamChannelTab, Get-MgBetaTeamChannelTab |
| GET | `/teams/{id}/installedApps` | v1.0, beta | Application, Delegated |  | TeamsAppInstallation.Read.Group (Application), TeamsAppInstallation.ReadForTeam (Delegated) | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| GET | `/teams/{id}/installedApps/{id}` | v1.0, beta | Application, Delegated |  | TeamsAppInstallation.Read.Group (Application), TeamsAppInstallation.ReadWriteSelfForTeam (Delegated) | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| GET | `/teams/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgTeamPhotoContent, Get-MgBetaTeamPhotoContent |
| GET | `/teams/{id}/schedule` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamSchedule, Get-MgBetaTeamSchedule |
| GET | `/teams/{id}/schedule/offerShiftRequests/{id}` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleOfferShiftRequest, Get-MgBetaTeamScheduleOfferShiftRequest |
| GET | `/teams/{id}/schedule/openShiftChangeRequests` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleOpenShiftChangeRequest, Get-MgBetaTeamScheduleOpenShiftChangeRequest |
| GET | `/teams/{id}/schedule/openShiftChangeRequests/{id}` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleOpenShiftChangeRequest, Get-MgBetaTeamScheduleOpenShiftChangeRequest |
| GET | `/teams/{id}/schedule/openShifts` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleOpenShift, Get-MgBetaTeamScheduleOpenShift |
| POST | `/teams/{id}/schedule/openShifts` | v1.0, beta | Delegated |  | Schedule.ReadWrite.All (Delegated) | New-MgTeamScheduleOpenShift, New-MgBetaTeamScheduleOpenShift |
| GET | `/teams/{id}/schedule/openShifts/{id}` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleOpenShift, Get-MgBetaTeamScheduleOpenShift |
| GET | `/teams/{id}/schedule/schedulingGroups` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleSchedulingGroup, Get-MgBetaTeamScheduleSchedulingGroup |
| GET | `/teams/{id}/schedule/schedulingGroups/{id}` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleSchedulingGroup, Get-MgBetaTeamScheduleSchedulingGroup |
| GET | `/teams/{id}/schedule/shifts` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleShift, Get-MgBetaTeamScheduleShift |
| GET | `/teams/{id}/schedule/shifts/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgTeamScheduleShift, Get-MgBetaTeamScheduleShift |
| GET | `/teams/{id}/schedule/swapShiftsChangeRequests` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleSwapShiftChangeRequest, Get-MgBetaTeamScheduleSwapShiftChangeRequest |
| GET | `/teams/{id}/schedule/timeOffReasons` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleTimeOffReason, Get-MgBetaTeamScheduleTimeOffReason |
| GET | `/teams/{id}/schedule/timeOffReasons/{id}` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleTimeOffReason, Get-MgBetaTeamScheduleTimeOffReason |
| GET | `/teams/{id}/schedule/timeOffRequests` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleTimeOffRequest, Get-MgBetaTeamScheduleTimeOffRequest |
| GET | `/teams/{id}/schedule/timeOffRequests/{id}` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleTimeOffRequest, Get-MgBetaTeamScheduleTimeOffRequest |
| GET | `/teams/{id}/schedule/timesOff` | v1.0, beta | Delegated |  | Schedule.Read.All (Delegated) | Get-MgTeamScheduleTimeOff, Get-MgBetaTeamScheduleTimeOff |
| GET | `/teams/{id}/schedule/timesOff/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgTeamScheduleTimeOff, Get-MgBetaTeamScheduleTimeOff |
| PUT | `/teams/{id}/schedule/timesOff/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/calendar` | v1.0, beta | Delegated | Delegated |  | Get-MgUserDefaultCalendar, Get-MgBetaUserDefaultCalendar |
| GET | `/users/{id}/calendar/calendarPermissions` | v1.0, beta | Delegated | Delegated |  | Get-MgUserCalendarPermission, Get-MgBetaUserCalendarPermission |
| POST | `/users/{id}/calendar/calendarPermissions` | v1.0, beta | Delegated | Delegated |  | New-MgUserCalendarPermission, New-MgBetaUserCalendarPermission |
| GET | `/users/{id}/calendar/calendarPermissions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserCalendarPermission, Get-MgBetaUserCalendarPermission |
| GET | `/users/{id}/calendar/events` | v1.0, beta | Delegated | Delegated |  | Get-MgUserDefaultCalendarEvent, Get-MgBetaUserDefaultCalendarEvent |
| GET | `/users/{id}/chats/{id}/messages/{id}` | v1.0, beta | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgAllUserChatMessage, Get-MgBetaAllUserChatMessage |
| GET | `/users/{id}/chats/{id}/messages/{id}/hostedcontents` | v1.0, beta | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgUserChatMessageHostedContent, Get-MgBetaUserChatMessageHostedContent |
| GET | `/users/{id}/chats/{id}/messages/{id}/hostedcontents/{id}` | v1.0, beta | Application, Delegated |  | ChatMessage.Read.Chat (Application), Chat.Read (Delegated) | Get-MgUserChatMessageHostedContent, Get-MgBetaUserChatMessageHostedContent |
| POST | `/users/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgUserMemberGroup, Confirm-MgBetaUserMemberGroup |
| POST | `/users/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgUserMemberObject, Confirm-MgBetaUserMemberObject |
| GET | `/users/{id}/cloudLicensing/usageRights/{id}` | beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/usageRights/{id}/assignments` | beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactFolderContactPhotoContent, Get-MgBetaUserContactFolderContactPhotoContent |
| GET | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgUserContactExtension, Get-MgBetaUserContactExtension |
| GET | `/users/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactPhotoContent, Get-MgBetaUserContactPhotoContent |
| GET | `/users/{id}/drive/items/{id}` | v1.0, beta | Application, Delegated |  | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/root` | v1.0, beta | Application, Delegated |  | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/root:/{id}` | v1.0, beta | Application, Delegated |  | Files.Read (Delegated) |  |
| GET | `/users/{id}/events/{id}/attachments/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserEventAttachment, Get-MgBetaUserEventAttachment |
| GET | `/users/{id}/events/{id}/attachments/{id}/$value` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgBetaUserEventExtension, Get-MgUserEventExtension |
| GET | `/users/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgUserExtension, Get-MgBetaUserExtension |
| POST | `/users/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgUserMemberGroup, Get-MgBetaUserMemberGroup |
| POST | `/users/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |
| GET | `/users/{id}/joinedGroups/{id}/photos` | v1.0, beta | Application, Delegated |  | ProfilePhoto.Read.All (Application) |  |
| GET | `/users/{id}/messages/{id}?$expand=multiValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/users/{id}/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgUserMessageExtension, Get-MgBetaUserMessageExtension |
| GET | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  |  |
| GET | `/users/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserPhotoContent, Get-MgBetaUserPhotoContent |
| GET | `/users/{id}/planner` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaUserPlanner |
| GET | `/users/{id}/planner/all/delta` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaUserPlannerAllDelta |
| GET | `/users/{id}/planner/favoritePlans` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaUserPlannerFavoritePlan |
| GET | `/users/{id}/planner/plans` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgUserPlannerPlan, Get-MgBetaUserPlannerPlan |
| GET | `/users/{id}/planner/recentPlans` | beta | Delegated |  | Tasks.Read (Delegated) | Get-MgBetaUserPlannerRecentPlan |
| GET | `/users/{id}/planner/tasks` | v1.0, beta | Delegated |  | Tasks.Read (Delegated) | Get-MgUserPlannerTask, Get-MgBetaUserPlannerTask |
| GET | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| GET | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgUserTodoListExtension, Get-MgBetaUserTodoListExtension |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgUserTodoTaskExtension, Get-MgBetaUserTodoTaskExtension |
| GET | `/users/{id}/transitiveMemberOf` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUserTransitiveMemberOf, Get-MgBetaUserTransitiveMemberOf |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [agentIdentityBlueprintPrincipal](https://learn.microsoft.com/graph/api/resources/agentidentityblueprintprincipal?view=graph-rest-1.0)
- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/alert?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [appRole](https://learn.microsoft.com/graph/api/resources/approle?view=graph-rest-1.0)
- [appRoleAssignment](https://learn.microsoft.com/graph/api/resources/approleassignment?view=graph-rest-1.0)
- [approvalItem](https://learn.microsoft.com/graph/api/resources/approvalitem?view=graph-rest-1.0)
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
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [chatMessage](https://learn.microsoft.com/graph/api/resources/chatmessage?view=graph-rest-1.0)
- [allotment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-allotment?view=graph-rest-1.0)
- [assignment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-assignment?view=graph-rest-1.0)
- [cloudLicensing usageRight](https://learn.microsoft.com/graph/api/resources/cloudlicensing-usageright?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [contactFolder](https://learn.microsoft.com/graph/api/resources/contactfolder?view=graph-rest-1.0)
- [conversation](https://learn.microsoft.com/graph/api/resources/conversation?view=graph-rest-1.0)
- [conversationMember](https://learn.microsoft.com/graph/api/resources/conversationmember?view=graph-rest-1.0)
- [conversationThread](https://learn.microsoft.com/graph/api/resources/conversationthread?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directory](https://learn.microsoft.com/graph/api/resources/directory?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [directoryRole](https://learn.microsoft.com/graph/api/resources/directoryrole?view=graph-rest-1.0)
- [directorySetting](https://learn.microsoft.com/graph/api/resources/directorysetting?view=graph-rest-1.0)
- [drive](https://learn.microsoft.com/graph/api/resources/drive?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [Endpoint](https://learn.microsoft.com/graph/api/resources/endpoint?view=graph-rest-1.0)
- [evaluateDynamicMembershipResult](https://learn.microsoft.com/graph/api/resources/evaluatedynamicmembershipresult?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [eventMessage](https://learn.microsoft.com/graph/api/resources/eventmessage?view=graph-rest-1.0)
- [extended-properties-overview](https://learn.microsoft.com/graph/api/resources/extended-properties-overview?view=graph-rest-1.0)
- [externalUserProfile](https://learn.microsoft.com/graph/api/resources/externaluserprofile?view=graph-rest-1.0)
- [fileAttachment](https://learn.microsoft.com/graph/api/resources/fileattachment?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [groups-overview](https://learn.microsoft.com/graph/api/resources/groups-overview?view=graph-rest-1.0)
- [groupSetting](https://learn.microsoft.com/graph/api/resources/groupsetting?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/healthmonitoring-alert?view=graph-rest-1.0)
- [itemAttachment](https://learn.microsoft.com/graph/api/resources/itemattachment?view=graph-rest-1.0)
- [List](https://learn.microsoft.com/graph/api/resources/list?view=graph-rest-1.0)
- [listItem](https://learn.microsoft.com/graph/api/resources/listitem?view=graph-rest-1.0)
- [mailboxFolder](https://learn.microsoft.com/graph/api/resources/mailboxfolder?view=graph-rest-1.0)
- [mailboxItem](https://learn.microsoft.com/graph/api/resources/mailboxitem?view=graph-rest-1.0)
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
- [planner-overview](https://learn.microsoft.com/graph/api/resources/planner-overview?view=graph-rest-1.0)
- [plannerAssignedToTaskBoardTaskFormat](https://learn.microsoft.com/graph/api/resources/plannerassignedtotaskboardtaskformat?view=graph-rest-1.0)
- [plannerBucket](https://learn.microsoft.com/graph/api/resources/plannerbucket?view=graph-rest-1.0)
- [plannerBucketTaskBoardTaskFormat](https://learn.microsoft.com/graph/api/resources/plannerbuckettaskboardtaskformat?view=graph-rest-1.0)
- [plannerPlan](https://learn.microsoft.com/graph/api/resources/plannerplan?view=graph-rest-1.0)
- [plannerPlanDetails](https://learn.microsoft.com/graph/api/resources/plannerplandetails?view=graph-rest-1.0)
- [plannerProgressTaskBoardTaskFormat](https://learn.microsoft.com/graph/api/resources/plannerprogresstaskboardtaskformat?view=graph-rest-1.0)
- [plannerTask](https://learn.microsoft.com/graph/api/resources/plannertask?view=graph-rest-1.0)
- [plannerTaskDetails](https://learn.microsoft.com/graph/api/resources/plannertaskdetails?view=graph-rest-1.0)
- [plannerUser](https://learn.microsoft.com/graph/api/resources/planneruser?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [presence](https://learn.microsoft.com/graph/api/resources/presence?view=graph-rest-1.0)
- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printTaskDefinition](https://learn.microsoft.com/graph/api/resources/printtaskdefinition?view=graph-rest-1.0)
- [profilePhoto](https://learn.microsoft.com/graph/api/resources/profilephoto?view=graph-rest-1.0)
- [pullPrintPrinter](https://learn.microsoft.com/graph/api/resources/pullprintprinter?view=graph-rest-1.0)
- [referenceAttachment](https://learn.microsoft.com/graph/api/resources/referenceattachment?view=graph-rest-1.0)
- [resourceSpecificPermissionGrant](https://learn.microsoft.com/graph/api/resources/resourcespecificpermissiongrant?view=graph-rest-1.0)
- [schedule](https://learn.microsoft.com/graph/api/resources/schedule?view=graph-rest-1.0)
- [schedulingGroup](https://learn.microsoft.com/graph/api/resources/schedulinggroup?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [shift](https://learn.microsoft.com/graph/api/resources/shift?view=graph-rest-1.0)
- [singleValueLegacyExtendedProperty](https://learn.microsoft.com/graph/api/resources/singlevaluelegacyextendedproperty?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [subscription](https://learn.microsoft.com/graph/api/resources/subscription?view=graph-rest-1.0)
- [swapShiftsChangeRequest](https://learn.microsoft.com/graph/api/resources/swapshiftschangerequest?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamsTab](https://learn.microsoft.com/graph/api/resources/teamstab?view=graph-rest-1.0)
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
