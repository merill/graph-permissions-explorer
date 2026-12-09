# GroupMember.ReadBasic.All

> Allows the app to read basic group memberships that you have access to in the organization, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/GroupMember.ReadBasic.All.html
Last changed: 2026-12-05 (6 APIs added)
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all group memberships
- Description: Allows the app to read all basic group memberships in the organization, without signed-in user.
- ID: 8222c640-cae5-4860-8d11-b32cfad95e03
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read group memberships
- Description: Allows the app to read basic group memberships that you have access to in the organization, on behalf of the signed-in user.
- ID: 28539367-358c-4ed9-b7f0-793eccb8fd34
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (36)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/contacts/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgContactMemberGroup, Confirm-MgBetaContactMemberGroup |
| POST | `/contacts/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgContactMemberObject, Confirm-MgBetaContactMemberObject |
| POST | `/contacts/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgContactMemberGroup, Get-MgBetaContactMemberGroup |
| POST | `/contacts/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgContactMemberObject, Get-MgBetaContactMemberObject |
| POST | `/devices/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgDeviceMemberGroup, Confirm-MgBetaDeviceMemberGroup |
| POST | `/devices/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgDeviceMemberObject, Confirm-MgBetaDeviceMemberObject |
| POST | `/devices/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDeviceMemberGroup, Get-MgBetaDeviceMemberGroup |
| POST | `/devices/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDeviceMemberObject, Get-MgBetaDeviceMemberObject |
| POST | `/directoryobjects/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application), User.Read (Delegated) | Confirm-MgDirectoryObjectMemberGroup, Confirm-MgBetaDirectoryObjectMemberGroup |
| POST | `/directoryobjects/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application), User.Read (Delegated) | Confirm-MgDirectoryObjectMemberObject, Confirm-MgBetaDirectoryObjectMemberObject |
| POST | `/directoryObjects/{id}/getMemberGroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDirectoryObjectMemberGroup, Get-MgBetaDirectoryObjectMemberGroup |
| POST | `/directoryobjects/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application), User.Read (Delegated) | Get-MgDirectoryObjectMemberObject, Get-MgBetaDirectoryObjectMemberObject |
| POST | `/groups/{id}/checkmembergroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgGroupMemberGroup, Confirm-MgBetaGroupMemberGroup |
| POST | `/groups/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgGroupMemberObject, Confirm-MgBetaGroupMemberObject |
| POST | `/groups/{id}/getmembergroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupMemberGroup, Get-MgBetaGroupMemberGroup |
| POST | `/groups/{id}/getmemberobjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupMemberObject, Get-MgBetaGroupMemberObject |
| GET | `/groups/{id}/memberOf` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupMemberOf, Get-MgBetaGroupMemberOf |
| GET | `/groups/{id}/members` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupMember, Get-MgBetaGroupMember |
| GET | `/groups/{id}/transitiveMemberOf` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupTransitiveMemberOf, Get-MgBetaGroupTransitiveMemberOf |
| GET | `/groups/{id}/transitiveMembers` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupTransitiveMember, Get-MgBetaGroupTransitiveMember |
| POST | `/me/checkmembergroups` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Confirm-MgUserMemberGroup, Confirm-MgBetaUserMemberGroup |
| POST | `/me/checkmemberobjects` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Confirm-MgUserMemberObject, Confirm-MgBetaUserMemberObject |
| POST | `/me/getmembergroups` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Get-MgUserMemberGroup, Get-MgBetaUserMemberGroup |
| POST | `/me/getmemberobjects` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |
| GET | `/me/memberof` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserMemberOf, Get-MgBetaUserMemberOf |
| GET | `/me/transitivememberof` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserTransitiveMemberOf, Get-MgBetaUserTransitiveMemberOf |
| POST | `/serviceprincipals/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgServicePrincipalMemberGroup, Confirm-MgBetaServicePrincipalMemberGroup |
| POST | `/serviceprincipals/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgServicePrincipalMemberObject, Confirm-MgBetaServicePrincipalMemberObject |
| POST | `/serviceprincipals/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberGroup, Get-MgBetaServicePrincipalMemberGroup |
| POST | `/serviceprincipals/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberObject, Get-MgBetaServicePrincipalMemberObject |
| POST | `/users/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgUserMemberGroup, Confirm-MgBetaUserMemberGroup |
| POST | `/users/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgUserMemberObject, Confirm-MgBetaUserMemberObject |
| POST | `/users/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgUserMemberGroup, Get-MgBetaUserMemberGroup |
| POST | `/users/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |
| GET | `/users/{id}/memberOf` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application), User.Read (Delegated) | Get-MgUserMemberOf, Get-MgBetaUserMemberOf |
| GET | `/users/{id}/transitiveMemberOf` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUserTransitiveMemberOf, Get-MgBetaUserTransitiveMemberOf |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [directoryRole](https://learn.microsoft.com/graph/api/resources/directoryrole?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [groups-overview](https://learn.microsoft.com/graph/api/resources/groups-overview?view=graph-rest-1.0)
- [orgContact](https://learn.microsoft.com/graph/api/resources/orgcontact?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
