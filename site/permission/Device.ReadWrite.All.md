# Device.ReadWrite.All

> Allows the app to read and write all device properties without a signed in user.  Does not allow device creation, device deletion or update of device alternative security identifiers.

Source: https://graphpermissions.merill.net/permission/Device.ReadWrite.All.html
Last changed: 2026-12-05 (4 APIs added)
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read and write devices
- Description: Allows the app to read and write all device properties without a signed in user.  Does not allow device creation, device deletion or update of device alternative security identifiers.
- ID: 1138cb37-bd11-4084-a2b7-9f71582aeddb
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: unknown

## Notes

Before December 3rd, 2020, when the application permission *Device.ReadWrite.All* was granted, the [Device Managers](https://docs.microsoft.com/azure/active-directory/users-groups-roles/directory-assign-admin-roles#deprecated-roles) directory role was also assigned to the app's service principal. This directory role assignment is not removed automatically when the associated application permissions is revoked. To ensure that an application's access to read or write to devices is removed, customers must also remove any related directory roles that were granted to the application.

A service update disabling this behavior began rolling out on December 3rd, 2020. Deployment to all customers completed on January 11th, 2021. Directory roles are no longer automatically assigned when application permissions are granted.

## APIs (129)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/administrativeUnits/{id}/extensions/{id}` | beta | Application |  | Mail.Read (Application) | Get-MgBetaAdministrativeUnitExtension |
| PATCH | `/administrativeUnits/{id}/extensions/{id}` | beta | Application |  | Mail.ReadWrite (Application) | Update-MgBetaAdministrativeUnitExtension |
| DELETE | `/administrativeUnits/{id}/extensions/{id}` | beta | Application |  | Mail.ReadWrite (Application) | Remove-MgBetaAdministrativeUnitExtension |
| POST | `/contacts/{id}/checkmembergroups` | v1.0, beta | Application |  | Application.Read.All (Application) | Confirm-MgContactMemberGroup, Confirm-MgBetaContactMemberGroup |
| POST | `/contacts/{id}/checkmemberobjects` | v1.0, beta | Application |  | Application.Read.All (Application) | Confirm-MgContactMemberObject, Confirm-MgBetaContactMemberObject |
| POST | `/contacts/{id}/getmembergroups` | v1.0, beta | Application |  | Application.Read.All (Application) | Get-MgContactMemberGroup, Get-MgBetaContactMemberGroup |
| POST | `/contacts/{id}/getmemberobjects` | v1.0, beta | Application |  | Application.Read.All (Application) | Get-MgContactMemberObject, Get-MgBetaContactMemberObject |
| GET | `/devices` | v1.0, beta | Application |  | Device.Read.All (Application) | Get-MgDevice, Get-MgBetaDevice |
| GET | `/devices(deviceId='{id}')` | v1.0, beta | Application | Application |  | Get-MgDeviceByDeviceId, Get-MgBetaDeviceByDeviceId |
| PATCH | `/devices(deviceId='{id}')` | v1.0, beta | Application | Application |  | Update-MgDeviceByDeviceId, Update-MgBetaDeviceByDeviceId |
| DELETE | `/devices(deviceId='{id}')` | v1.0, beta | Application | Application |  | Remove-MgDeviceByDeviceId, Remove-MgBetaDeviceByDeviceId |
| GET | `/devices(deviceId='{id}')/memberOf` | v1.0, beta | Application |  | Device.Read.All (Application) |  |
| GET | `/devices(deviceId='{id}')/registeredOwners` | v1.0, beta | Application |  | Device.Read.All (Application) |  |
| GET | `/devices(deviceId='{id}')/registeredUsers` | v1.0, beta | Application |  | Device.Read.All (Application) |  |
| GET | `/devices(deviceId='{id}')/transitiveMemberOf` | v1.0, beta | Application |  | Device.Read.All (Application) |  |
| GET | `/devices(deviceId='{id}')/usageRights` | beta | Application |  | Device.Read.All (Application) |  |
| GET | `/devices/{id}` | v1.0, beta | Application | Application |  | Get-MgDevice, Get-MgBetaDevice |
| PATCH | `/devices/{id}` | v1.0, beta | Application | Application |  | Update-MgDevice, Update-MgBetaDevice |
| DELETE | `/devices/{id}` | v1.0, beta | Application | Application |  | Remove-MgDevice, Remove-MgBetaDevice |
| POST | `/devices/{id}/checkmembergroups` | v1.0, beta | Application |  | Application.Read.All (Application) | Confirm-MgDeviceMemberGroup, Confirm-MgBetaDeviceMemberGroup |
| POST | `/devices/{id}/checkmemberobjects` | v1.0, beta | Application |  | Application.Read.All (Application) | Confirm-MgDeviceMemberObject, Confirm-MgBetaDeviceMemberObject |
| GET | `/devices/{id}/cloudLicensing/assignments` | v1.0, beta | Application |  | Device-CloudLicensing.Read.All (Application) |  |
| POST | `/devices/{id}/cloudLicensing/assignments` | v1.0, beta | Application |  |  |  |
| GET | `/devices/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application |  | Device-CloudLicensing.Read.All (Application) |  |
| PATCH | `/devices/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application |  |  |  |
| DELETE | `/devices/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application |  |  |  |
| GET | `/devices/{id}/cloudLicensing/assignments/{id}/allotment` | v1.0, beta | Application |  | Device-CloudLicensing.Read.All (Application) |  |
| PUT | `/devices/{id}/cloudLicensing/assignments/{id}/allotment/$ref` | v1.0, beta | Application |  |  |  |
| PUT | `/devices/{id}/cloudLicensing/assignments/{id}/assignedTo/$ref` | v1.0, beta | Application |  |  |  |
| POST | `/devices/{id}/cloudLicensing/assignments/reprocessAssignments` | v1.0, beta | Application |  |  |  |
| GET | `/devices/{id}/cloudLicensing/usageRights` | v1.0, beta | Application |  | Device.Read.All (Application) |  |
| GET | `/devices/{id}/cloudLicensing/usageRights/{id}` | v1.0, beta | Application |  | Device.Read.All (Application) |  |
| GET | `/devices/{id}/cloudLicensing/usageRights/{id}/assignments` | v1.0, beta | Application |  | Device-CloudLicensing.Read.All (Application) |  |
| GET | `/devices/{id}/cloudLicensing/waitingMembers` | beta | Application |  | Device-CloudLicensing.Read.All (Application) |  |
| GET | `/devices/{id}/cloudLicensing/waitingMembers/{id}` | v1.0, beta | Application |  | Device-CloudLicensing.Read.All (Application) |  |
| GET | `/devices/{id}/cloudLicensing/waitingMembers/{id}/allotment` | v1.0, beta | Application |  | Device-CloudLicensing.Read.All (Application) |  |
| GET | `/devices/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgBetaDeviceExtension, Get-MgDeviceExtension |
| PATCH | `/devices/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Update-MgBetaDeviceExtension, Update-MgDeviceExtension |
| DELETE | `/devices/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Remove-MgBetaDeviceExtension, Remove-MgDeviceExtension |
| POST | `/devices/{id}/getmembergroups` | v1.0, beta | Application |  | Application.Read.All (Application) | Get-MgDeviceMemberGroup, Get-MgBetaDeviceMemberGroup |
| POST | `/devices/{id}/getmemberobjects` | v1.0, beta | Application |  | Application.Read.All (Application) | Get-MgDeviceMemberObject, Get-MgBetaDeviceMemberObject |
| GET | `/devices/{id}/memberOf` | v1.0, beta | Application |  | Device.Read.All (Application) | Get-MgDeviceMemberOf, Get-MgBetaDeviceMemberOf |
| GET | `/devices/{id}/registeredOwners` | v1.0, beta | Application |  | Device.Read.All (Application) | Get-MgDeviceRegisteredOwner, Get-MgBetaDeviceRegisteredOwner |
| GET | `/devices/{id}/registeredUsers` | v1.0, beta | Application |  | Device.Read.All (Application) | Get-MgDeviceRegisteredUser, Get-MgBetaDeviceRegisteredUser |
| GET | `/devices/{id}/transitiveMemberOf` | v1.0, beta | Application |  | Device.Read.All (Application) | Get-MgDeviceTransitiveMemberOf, Get-MgBetaDeviceTransitiveMemberOf |
| GET | `/devices/{id}/usageRights` | beta | Application |  | Device.Read.All (Application) | Get-MgBetaDeviceUsageRights |
| DELETE | `/directory/deletedItems/{id}` | beta | Application, Delegated | Delegated | AgentIdentity.ReadWrite.All (Application) | Remove-MgBetaDirectoryDeletedItem |
| POST | `/directory/deletedItems/{id}/restore` | beta | Application, Delegated | Delegated | User.DeleteRestore.All (Application) | Restore-MgBetaDirectoryDeletedItem |
| POST | `/directoryObjects/{id}/checkMemberGroups` | v1.0 | Application, Delegated |  | Device.Read.All (Application), User.Read (Delegated) | Confirm-MgDirectoryObjectMemberGroup |
| POST | `/directoryObjects/{id}/checkMemberObjects` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application), User.Read (Delegated) | Confirm-MgDirectoryObjectMemberObject, Confirm-MgBetaDirectoryObjectMemberObject |
| POST | `/directoryObjects/{id}/getMemberGroups` | v1.0, beta | Application |  | Application.Read.All (Application) | Get-MgDirectoryObjectMemberGroup, Get-MgBetaDirectoryObjectMemberGroup |
| POST | `/directoryObjects/{id}/getMemberObjects` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application), User.Read (Delegated) | Get-MgDirectoryObjectMemberObject, Get-MgBetaDirectoryObjectMemberObject |
| POST | `/drive/items/{id}/children` | beta | Application |  | Mail.ReadWrite (Application) |  |
| GET | `/drive/items/{id}/extensions/{id}` | beta | Application |  | Mail.Read (Application) |  |
| PATCH | `/drive/items/{id}/extensions/{id}` | beta | Application |  | Mail.ReadWrite (Application) |  |
| DELETE | `/drive/items/{id}/extensions/{id}` | beta | Application |  | Mail.ReadWrite (Application) |  |
| PATCH | `/groups/{id}` | v1.0, beta | Application |  | Group-NestingSupport.ReadWrite.All (Application) | Update-MgGroup, Update-MgBetaGroup |
| POST | `/groups/{id}/checkmembergroups` | v1.0, beta | Application |  | GroupMember.ReadBasic.All (Application) | Confirm-MgGroupMemberGroup, Confirm-MgBetaGroupMemberGroup |
| POST | `/groups/{id}/checkmemberobjects` | v1.0, beta | Application |  | GroupMember.ReadBasic.All (Application) | Confirm-MgGroupMemberObject, Confirm-MgBetaGroupMemberObject |
| POST | `/groups/{id}/events` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | New-MgGroupEvent, New-MgBetaGroupEvent |
| GET | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgBetaGroupEventExtension, Get-MgGroupEventExtension |
| PATCH | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Update-MgBetaGroupEventExtension, Update-MgGroupEventExtension |
| DELETE | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Remove-MgBetaGroupEventExtension, Remove-MgGroupEventExtension |
| GET | `/groups/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgBetaGroupExtension, Get-MgGroupExtension |
| PATCH | `/groups/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Update-MgBetaGroupExtension, Update-MgGroupExtension |
| DELETE | `/groups/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Remove-MgBetaGroupExtension, Remove-MgGroupExtension |
| POST | `/groups/{id}/getmembergroups` | v1.0, beta | Application |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberGroup, Get-MgBetaGroupMemberGroup |
| POST | `/groups/{id}/getmemberobjects` | v1.0, beta | Application |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberObject, Get-MgBetaGroupMemberObject |
| POST | `/groups/{id}/members/$ref` | v1.0, beta | Application |  | RoleManagement.ReadWrite.Directory (Application) | New-MgGroupMemberByRef, New-MgBetaGroupMemberByRef |
| GET | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgBetaGroupThreadPostExtension, Get-MgGroupThreadPostExtension |
| PATCH | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Update-MgBetaGroupThreadPostExtension, Update-MgGroupThreadPostExtension |
| DELETE | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Remove-MgBetaGroupThreadPostExtension, Remove-MgGroupThreadPostExtension |
| POST | `/groups/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Application |  | Group-Conversation.ReadWrite.All (Application) | Invoke-MgReplyGroupThreadPost, Invoke-MgBetaReplyGroupThreadPost |
| POST | `/me/checkmembergroups` | v1.0, beta | Application |  | Application.Read.All (Application) | Confirm-MgUserMemberGroup, Confirm-MgBetaUserMemberGroup |
| POST | `/me/checkmemberobjects` | v1.0, beta | Application |  | Application.Read.All (Application) | Confirm-MgUserMemberObject, Confirm-MgBetaUserMemberObject |
| DELETE | `/me/extensions/{id}` | v1.0 | Application |  | Mail.ReadWrite (Application) | Remove-MgUserExtension |
| POST | `/me/getmembergroups` | v1.0, beta | Application |  | Application.Read.All (Application) | Get-MgUserMemberGroup, Get-MgBetaUserMemberGroup |
| POST | `/me/getmemberobjects` | v1.0, beta | Application |  | Application.Read.All (Application) | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |
| DELETE | `/me/todo/lists/{id}/extensions/{id}` | v1.0 | Application |  | Mail.ReadWrite (Application) | Remove-MgUserTodoListExtension |
| DELETE | `/me/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0 | Application |  | Mail.ReadWrite (Application) | Remove-MgUserTodoListTaskExtension |
| GET | `/organization/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgOrganizationExtension, Get-MgBetaOrganizationExtension |
| PATCH | `/organization/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Update-MgOrganizationExtension, Update-MgBetaOrganizationExtension |
| DELETE | `/organization/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Remove-MgOrganizationExtension, Remove-MgBetaOrganizationExtension |
| POST | `/serviceprincipals/{id}/checkmembergroups` | v1.0, beta | Application |  | Application.Read.All (Application) | Confirm-MgServicePrincipalMemberGroup, Confirm-MgBetaServicePrincipalMemberGroup |
| POST | `/serviceprincipals/{id}/checkmemberobjects` | v1.0, beta | Application |  | Application.Read.All (Application) | Confirm-MgServicePrincipalMemberObject, Confirm-MgBetaServicePrincipalMemberObject |
| POST | `/serviceprincipals/{id}/getmembergroups` | v1.0, beta | Application |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberGroup, Get-MgBetaServicePrincipalMemberGroup |
| POST | `/serviceprincipals/{id}/getmemberobjects` | v1.0, beta | Application |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberObject, Get-MgBetaServicePrincipalMemberObject |
| GET | `/sites/{id}/extensions/{id}` | beta | Application |  | Files.Read.All (Application) |  |
| PATCH | `/sites/{id}/extensions/{id}` | beta | Application |  | Files.ReadWrite.All (Application) |  |
| DELETE | `/sites/{id}/extensions/{id}` | beta | Application |  | Files.ReadWrite.All (Application) |  |
| POST | `/users/{id}/checkmembergroups` | v1.0, beta | Application |  | Application.Read.All (Application) | Confirm-MgUserMemberGroup, Confirm-MgBetaUserMemberGroup |
| POST | `/users/{id}/checkmemberobjects` | v1.0, beta | Application |  | Application.Read.All (Application) | Confirm-MgUserMemberObject, Confirm-MgBetaUserMemberObject |
| POST | `/users/{id}/contacts` | v1.0, beta | Application |  | Contacts.ReadWrite (Application) | New-MgUserContact, New-MgBetaUserContact |
| GET | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgUserContactExtension, Get-MgBetaUserContactExtension |
| PATCH | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Update-MgUserContactExtension, Update-MgBetaUserContactExtension |
| DELETE | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Remove-MgUserContactExtension, Remove-MgBetaUserContactExtension |
| POST | `/users/{id}/events` | v1.0, beta | Application |  | Calendars.ReadWrite (Application) | New-MgUserEvent, New-MgBetaUserEvent |
| GET | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgBetaUserEventExtension, Get-MgUserEventExtension |
| PATCH | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Update-MgUserEventExtension, Update-MgBetaUserEventExtension |
| DELETE | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Remove-MgUserEventExtension, Remove-MgBetaUserEventExtension |
| GET | `/users/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgUserExtension, Get-MgBetaUserExtension |
| PATCH | `/users/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Update-MgUserExtension, Update-MgBetaUserExtension |
| DELETE | `/users/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Remove-MgUserExtension, Remove-MgBetaUserExtension |
| POST | `/users/{id}/getmembergroups` | v1.0, beta | Application |  | Application.Read.All (Application) | Get-MgUserMemberGroup, Get-MgBetaUserMemberGroup |
| POST | `/users/{id}/getmemberobjects` | v1.0, beta | Application |  | Application.Read.All (Application) | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |
| POST | `/users/{id}/messages` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | New-MgUserMessage, New-MgBetaUserMessage |
| GET | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgUserMessageExtension, Get-MgBetaUserMessageExtension |
| PATCH | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Update-MgUserMessageExtension, Update-MgBetaUserMessageExtension |
| DELETE | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Remove-MgUserMessageExtension, Remove-MgBetaUserMessageExtension |
| POST | `/users/{id}/notes` | v1.0, beta | Application |  | ShortNotes.ReadWrite.All (Application) |  |
| GET | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.Read (Application) |  |
| PATCH | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) |  |
| DELETE | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) |  |
| POST | `/users/{id}/tasks/lists` | beta | Application |  | Mail.ReadWrite (Application) |  |
| GET | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Application |  | Mail.Read (Application) |  |
| PATCH | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Application |  | Mail.ReadWrite (Application) |  |
| DELETE | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Application |  | Mail.ReadWrite (Application) |  |
| POST | `/users/{id}/tasks/lists/{id}/tasks` | beta | Application |  | Mail.ReadWrite (Application) |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Application |  | Mail.Read (Application) |  |
| PATCH | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Application |  | Mail.ReadWrite (Application) |  |
| DELETE | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Application |  | Mail.ReadWrite (Application) |  |
| POST | `/users/{id}/todo/lists` | v1.0, beta | Application |  | Tasks.ReadWrite.All (Application) | New-MgUserTodoList, New-MgBetaUserTodoList |
| GET | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgUserTodoListExtension, Get-MgBetaUserTodoListExtension |
| PATCH | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Update-MgUserTodoListExtension, Update-MgBetaUserTodoListExtension |
| DELETE | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Remove-MgUserTodoListExtension, Remove-MgBetaUserTodoListExtension |
| POST | `/users/{id}/todo/lists/{id}/tasks` | v1.0, beta | Application |  | Tasks.ReadWrite.All (Application) | New-MgUserTodoListTask, New-MgBetaUserTodoListTask |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.Read (Application) | Get-MgUserTodoTaskExtension, Get-MgBetaUserTodoTaskExtension |
| PATCH | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Update-MgUserTodoListTaskExtension, Update-MgBetaUserTodoListTaskExtension |
| DELETE | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Application |  | Mail.ReadWrite (Application) | Remove-MgUserTodoListTaskExtension, Remove-MgBetaUserTodoListTaskExtension |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [agentIdentityBlueprintPrincipal](https://learn.microsoft.com/graph/api/resources/agentidentityblueprintprincipal?view=graph-rest-1.0)
- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [basetasklist](https://learn.microsoft.com/graph/api/resources/basetasklist?view=graph-rest-1.0)
- [certificateAuthorityDetail](https://learn.microsoft.com/graph/api/resources/certificateauthoritydetail?view=graph-rest-1.0)
- [certificateBasedAuthPki](https://learn.microsoft.com/graph/api/resources/certificatebasedauthpki?view=graph-rest-1.0)
- [waitingMember](https://learn.microsoft.com/graph/api/resources/cloudlicensing-waitingmember?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directory](https://learn.microsoft.com/graph/api/resources/directory?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [externalUserProfile](https://learn.microsoft.com/graph/api/resources/externaluserprofile?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [groups-overview](https://learn.microsoft.com/graph/api/resources/groups-overview?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [note](https://learn.microsoft.com/graph/api/resources/note?view=graph-rest-1.0)
- [opentypeextension](https://learn.microsoft.com/graph/api/resources/opentypeextension?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [orgContact](https://learn.microsoft.com/graph/api/resources/orgcontact?view=graph-rest-1.0)
- [pendingExternalUserProfile](https://learn.microsoft.com/graph/api/resources/pendingexternaluserprofile?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
- [usageRight](https://learn.microsoft.com/graph/api/resources/usageright?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
