# Directory.AccessAsUser.All

> Allows the app to have the same access to information in the directory as the signed-in user.

Source: https://graphpermissions.merill.net/permission/Directory.AccessAsUser.All.html
Last changed: 2026-12-05 (1 API added)
Data checked: 2026-12-09

## Permission types


### Delegated

- Display name: Access directory as the signed in user
- Description: Allows the app to have the same access to information in the directory as the signed-in user.
- ID: 0e263e50-5827-48a4-b97c-d940288653c7
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## Notes

> [!CAUTION]
> Directory permissions grant broad access to directory (Microsoft Entra ID) resources such as [user](https://docs.microsoft.com/graph/api/resources/user), [group](https://docs.microsoft.com/graph/api/resources/group), and [device](https://docs.microsoft.com/graph/api/resources/device) in an organization. Whenever possible, choose permissions specific to these resources and avoid using directory permissions.
>
> Directory permissions might be deprecated in the future.

## APIs (91)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/administrativeUnits/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Update-MgBetaAdministrativeUnitExtension |
| DELETE | `/administrativeUnits/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaAdministrativeUnitExtension |
| POST | `/devices` | v1.0, beta | Delegated | Delegated |  | New-MgDevice, New-MgBetaDevice |
| PATCH | `/devices(deviceId='{id}')` | v1.0, beta | Delegated | Delegated |  | Update-MgDeviceByDeviceId, Update-MgBetaDeviceByDeviceId |
| DELETE | `/devices(deviceId='{id}')` | v1.0, beta | Delegated | Delegated |  | Remove-MgDeviceByDeviceId, Remove-MgBetaDeviceByDeviceId |
| POST | `/devices(deviceId='{id}')/registeredOwners/$ref` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/devices(deviceId='{id}')/registeredUsers/$ref` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/devices(deviceid={id})/registeredowners` | beta | Delegated | Delegated |  |  |
| POST | `/devices(deviceid={id})/registeredusers` | beta | Delegated | Delegated |  |  |
| PATCH | `/devices/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgDevice, Update-MgBetaDevice |
| DELETE | `/devices/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgDevice, Remove-MgBetaDevice |
| PATCH | `/devices/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgBetaDeviceExtension, Update-MgDeviceExtension |
| DELETE | `/devices/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgBetaDeviceExtension, Remove-MgDeviceExtension |
| POST | `/devices/{id}/registeredowners` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/devices/{id}/registeredowners/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/devices/{id}/registeredOwners/{id}/$ref` | v1.0, beta | Delegated | Delegated |  | Remove-MgDeviceRegisteredOwnerDirectoryObjectByRef, Remove-MgBetaDeviceRegisteredOwnerDirectoryObjectByRef |
| POST | `/devices/{id}/registeredOwners/$ref` | v1.0, beta | Delegated | Delegated |  | New-MgDeviceRegisteredOwnerByRef, New-MgBetaDeviceRegisteredOwnerByRef |
| POST | `/devices/{id}/registeredusers` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/devices/{id}/registeredusers/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/devices/{id}/registeredUsers/{id}/$ref` | v1.0, beta | Delegated | Delegated |  | Remove-MgDeviceRegisteredUserDirectoryObjectByRef, Remove-MgBetaDeviceRegisteredUserDirectoryObjectByRef |
| POST | `/devices/{id}/registeredUsers/$ref` | v1.0, beta | Delegated | Delegated |  | New-MgDeviceRegisteredUserByRef, New-MgBetaDeviceRegisteredUserByRef |
| POST | `/directory/administrativeunits/{id}/members` | v1.0, beta | Delegated |  | AdministrativeUnit.ReadWrite.All (Delegated) | New-MgDirectoryAdministrativeUnitMember, New-MgBetaDirectoryAdministrativeUnitMember |
| POST | `/drive/items/{id}/children` | beta | Delegated | Delegated |  |  |
| PATCH | `/drive/items/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/drive/items/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/deletePasswordSingleSignOnCredentials` | beta | Delegated | Delegated |  | Remove-MgBetaGroupPasswordSingleSignOnCredential |
| POST | `/groups/{id}/events` | v1.0, beta | Delegated | Delegated |  | New-MgGroupEvent, New-MgBetaGroupEvent |
| PATCH | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgBetaGroupEventExtension, Update-MgGroupEventExtension |
| DELETE | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgBetaGroupEventExtension, Remove-MgGroupEventExtension |
| PATCH | `/groups/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgBetaGroupExtension, Update-MgGroupExtension |
| DELETE | `/groups/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgBetaGroupExtension, Remove-MgGroupExtension |
| POST | `/groups/{id}/getPasswordSingleSignOnCredentials` | beta | Delegated | Delegated |  | Get-MgBetaGroupPasswordSingleSignOnCredential |
| PATCH | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgBetaGroupThreadPostExtension, Update-MgGroupThreadPostExtension |
| DELETE | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgBetaGroupThreadPostExtension, Remove-MgGroupThreadPostExtension |
| POST | `/groups/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Delegated | Delegated |  | Invoke-MgReplyGroupThreadPost, Invoke-MgBetaReplyGroupThreadPost |
| PATCH | `/me/authentication/qrCodePinMethod/pin/updatepin` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/extensions/{id}` | v1.0 | Delegated | Delegated |  | Remove-MgUserExtension |
| DELETE | `/me/todo/lists/{id}/extensions/{id}` | v1.0 | Delegated | Delegated |  | Remove-MgUserTodoListExtension |
| DELETE | `/me/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0 | Delegated | Delegated |  | Remove-MgUserTodoListTaskExtension |
| PATCH | `/organization/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgOrganizationExtension, Update-MgBetaOrganizationExtension |
| DELETE | `/organization/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgOrganizationExtension, Remove-MgBetaOrganizationExtension |
| POST | `/privilegedapproval` | beta | Delegated | Delegated |  | New-MgBetaPrivilegedApproval |
| GET | `/privilegedapproval/myrequests` | beta | Delegated | Delegated |  | Request-MgBetaPrivilegedApprovalMy |
| GET | `/privilegedoperationevents` | beta | Delegated | Delegated |  | Get-MgBetaPrivilegedOperationEvent |
| GET | `/privilegedroleassignments` | beta | Delegated | Delegated |  | Get-MgBetaPrivilegedRoleRoleAssignment |
| POST | `/privilegedroleassignments` | beta | Delegated | Delegated |  | New-MgBetaPrivilegedRoleAssignment |
| GET | `/privilegedroleassignments/{id}` | beta | Delegated | Delegated |  | Get-MgBetaPrivilegedRoleRoleAssignment |
| DELETE | `/privilegedroleassignments/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaPrivilegedRoleAssignment |
| POST | `/privilegedroleassignments/{id}/makeeligible` | beta | Delegated | Delegated |  | New-MgBetaPrivilegedRoleAssignmentEligible |
| POST | `/privilegedroleassignments/{id}/makepermanent` | beta | Delegated | Delegated |  | New-MgBetaPrivilegedRoleAssignmentPermanent |
| GET | `/privilegedroleassignments/{id}/roleinfo` | beta | Delegated | Delegated |  | Get-MgBetaPrivilegedRoleAssignmentRoleInfo |
| GET | `/privilegedroleassignments/my` | beta | Delegated | Delegated |  | Invoke-MgBetaMyPrivilegedRoleAssignment |
| GET | `/privilegedroles` | beta | Delegated | Delegated |  | Get-MgBetaPrivilegedRole |
| GET | `/privilegedroles/{id}` | beta | Delegated | Delegated |  | Get-MgBetaPrivilegedRole |
| GET | `/privilegedroles/{id}/assignments` | beta | Delegated | Delegated |  |  |
| POST | `/privilegedroles/{id}/selfactivate` | beta | Delegated | Delegated |  | Invoke-MgBetaSelfPrivilegedRoleActivate |
| POST | `/privilegedroles/{id}/selfdeactivate` | beta | Delegated | Delegated |  | Invoke-MgBetaSelfPrivilegedRoleDeactivate |
| GET | `/privilegedroles/{id}/settings` | beta | Delegated | Delegated |  | Get-MgBetaPrivilegedRoleSetting |
| PATCH | `/sites/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/sites/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}` | v1.0, beta | Delegated |  |  | Remove-MgUser, Remove-MgBetaUser |
| PATCH | `/users/{id}/authentication/qrcodepinmethod/pin/updatepin` | beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/contacts` | v1.0, beta | Delegated | Delegated |  | New-MgUserContact, New-MgBetaUserContact |
| PATCH | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserContactExtension, Update-MgBetaUserContactExtension |
| DELETE | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserContactExtension, Remove-MgBetaUserContactExtension |
| POST | `/users/{id}/deletePasswordSingleSignOnCredentials` | beta | Delegated | Delegated |  | Remove-MgBetaUserPasswordSingleSignOnCredential |
| POST | `/users/{id}/events` | v1.0, beta | Delegated | Delegated |  | New-MgUserEvent, New-MgBetaUserEvent |
| PATCH | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserEventExtension, Update-MgBetaUserEventExtension |
| DELETE | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserEventExtension, Remove-MgBetaUserEventExtension |
| PATCH | `/users/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserExtension, Update-MgBetaUserExtension |
| DELETE | `/users/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserExtension, Remove-MgBetaUserExtension |
| POST | `/users/{id}/getPasswordSingleSignOnCredentials` | beta | Delegated | Delegated |  | Get-MgBetaUserPasswordSingleSignOnCredential |
| POST | `/users/{id}/messages` | v1.0, beta | Delegated | Delegated |  | New-MgUserMessage, New-MgBetaUserMessage |
| PATCH | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserMessageExtension, Update-MgBetaUserMessageExtension |
| DELETE | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserMessageExtension, Remove-MgBetaUserMessageExtension |
| POST | `/users/{id}/notes` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/tasks/lists` | beta | Delegated | Delegated |  |  |
| PATCH | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/tasks/lists/{id}/tasks` | beta | Delegated | Delegated |  |  |
| PATCH | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/todo/lists` | v1.0, beta | Delegated | Delegated |  | New-MgUserTodoList, New-MgBetaUserTodoList |
| PATCH | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserTodoListExtension, Update-MgBetaUserTodoListExtension |
| DELETE | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserTodoListExtension, Remove-MgBetaUserTodoListExtension |
| POST | `/users/{id}/todo/lists/{id}/tasks` | v1.0, beta | Delegated | Delegated |  | New-MgUserTodoListTask, New-MgBetaUserTodoListTask |
| PATCH | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserTodoListTaskExtension, Update-MgBetaUserTodoListTaskExtension |
| DELETE | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserTodoListTaskExtension, Remove-MgBetaUserTodoListTaskExtension |
| DELETE | `/users/microsoft.graph.agentUser/{id}` | v1.0, beta | Delegated |  | AgentIdUser.ReadWrite.IdentityParentedBy (Delegated) |  |

## Data it exposes

- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [basetasklist](https://learn.microsoft.com/graph/api/resources/basetasklist?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directory](https://learn.microsoft.com/graph/api/resources/directory?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [note](https://learn.microsoft.com/graph/api/resources/note?view=graph-rest-1.0)
- [opentypeextension](https://learn.microsoft.com/graph/api/resources/opentypeextension?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [passwordSingleSignOnCredentialSet](https://learn.microsoft.com/graph/api/resources/passwordsinglesignoncredentialset?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [qrPin](https://learn.microsoft.com/graph/api/resources/qrpin?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [users](https://learn.microsoft.com/graph/api/resources/users?view=graph-rest-1.0)
