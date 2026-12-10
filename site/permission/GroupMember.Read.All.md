# GroupMember.Read.All

> Allows the app to list groups, read basic group properties and read membership of all groups the signed-in user has access to.

Source: https://graphpermissions.merill.net/permission/GroupMember.Read.All.html
Last changed: 2026-12-05 (4 APIs added)
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all group memberships
- Description: Allows the app to read memberships and basic group properties for all groups without a signed-in user.
- ID: 98830695-27a2-44f7-8c18-0c3ebc9698f6
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read group memberships
- Description: Allows the app to list groups, read basic group properties and read membership of all groups the signed-in user has access to.
- ID: bc024368-1153-4739-b217-4326f2e966d0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (42)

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
| POST | `/directoryObjects/{id}/checkMemberGroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgDirectoryObjectMemberGroup, Confirm-MgBetaDirectoryObjectMemberGroup |
| POST | `/directoryObjects/{id}/checkMemberObjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgDirectoryObjectMemberObject, Confirm-MgBetaDirectoryObjectMemberObject |
| POST | `/directoryObjects/{id}/getMemberGroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDirectoryObjectMemberGroup, Get-MgBetaDirectoryObjectMemberGroup |
| POST | `/directoryObjects/{id}/getMemberObjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryObjectMemberObject, Get-MgBetaDirectoryObjectMemberObject |
| GET | `/groups` | v1.0, beta | Application, Delegated |  | Group.ReadBasic.All (Application) | Get-MgGroup, Get-MgBetaGroup |
| GET | `/groups/{id}` | v1.0, beta | Application, Delegated |  | Group-NestingSupport.ReadWrite.All (Application) | Get-MgGroup, Get-MgBetaGroup |
| POST | `/groups/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Confirm-MgGroupMemberGroup, Confirm-MgBetaGroupMemberGroup |
| POST | `/groups/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Confirm-MgGroupMemberObject, Confirm-MgBetaGroupMemberObject |
| POST | `/groups/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberGroup, Get-MgBetaGroupMemberGroup |
| POST | `/groups/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberObject, Get-MgBetaGroupMemberObject |
| GET | `/groups/{id}/memberOf` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberOf, Get-MgBetaGroupMemberOf |
| GET | `/groups/{id}/members` | v1.0, beta | Application, Delegated |  | Member.Read.Hidden (Application) | Get-MgGroupMember, Get-MgBetaGroupMember |
| GET | `/groups/{id}/owners` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupOwner, Get-MgBetaGroupOwner |
| GET | `/groups/{id}/permissionGrants` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupPermissionGrant, Get-MgBetaGroupPermissionGrant |
| GET | `/groups/{id}/transitiveMemberOf` | v1.0, beta | Delegated |  | GroupMember.ReadBasic.All (Delegated) | Get-MgGroupTransitiveMemberOf, Get-MgBetaGroupTransitiveMemberOf |
| GET | `/groups/{id}/transitiveMembers` | v1.0, beta | Application, Delegated |  | Member.Read.Hidden (Application) | Get-MgGroupTransitiveMember, Get-MgBetaGroupTransitiveMember |
| GET | `/groups/delta` | v1.0, beta | Application, Delegated |  | Group.ReadBasic.All (Application) | Get-MgGroupDelta, Get-MgBetaGroupDelta |
| GET | `/groups/dynamicMembershipProcessingStatus(state={id},dynamicMembershipPriority={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/checkmembergroups` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Confirm-MgUserMemberGroup, Confirm-MgBetaUserMemberGroup |
| POST | `/me/checkmemberobjects` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Confirm-MgUserMemberObject, Confirm-MgBetaUserMemberObject |
| POST | `/me/getmembergroups` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Get-MgUserMemberGroup, Get-MgBetaUserMemberGroup |
| POST | `/me/getmemberobjects` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |
| GET | `/me/memberOf` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserMemberOf, Get-MgBetaUserMemberOf |
| GET | `/me/transitiveMemberOf` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUserTransitiveMemberOf, Get-MgBetaUserTransitiveMemberOf |
| POST | `/serviceprincipals/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgServicePrincipalMemberGroup, Confirm-MgBetaServicePrincipalMemberGroup |
| POST | `/serviceprincipals/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgServicePrincipalMemberObject, Confirm-MgBetaServicePrincipalMemberObject |
| POST | `/serviceprincipals/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberGroup, Get-MgBetaServicePrincipalMemberGroup |
| POST | `/serviceprincipals/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberObject, Get-MgBetaServicePrincipalMemberObject |
| POST | `/users/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgUserMemberGroup, Confirm-MgBetaUserMemberGroup |
| POST | `/users/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgUserMemberObject, Confirm-MgBetaUserMemberObject |
| POST | `/users/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgUserMemberGroup, Get-MgBetaUserMemberGroup |
| POST | `/users/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |
| GET | `/users/{id}/memberOf` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserMemberOf, Get-MgBetaUserMemberOf |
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
- [resourceSpecificPermissionGrant](https://learn.microsoft.com/graph/api/resources/resourcespecificpermissiongrant?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
