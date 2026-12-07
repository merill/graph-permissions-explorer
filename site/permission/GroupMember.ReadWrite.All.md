# GroupMember.ReadWrite.All

> Allows the app to list groups, read basic properties, read and update the membership of the groups the signed-in user has access to. Group properties and owners cannot be updated and groups cannot be deleted.

Source: https://graphpermissions.merill.net/permission/GroupMember.ReadWrite.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read and write all group memberships
- Description: Allows the app to list groups, read basic properties, read and update the membership of the groups this app has access to without a signed-in user. Group properties and owners cannot be updated and groups cannot be deleted.
- ID: dbaae8cf-10b5-4b86-a4a1-f871c94c6695
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write group memberships
- Description: Allows the app to list groups, read basic properties, read and update the membership of the groups the signed-in user has access to. Group properties and owners cannot be updated and groups cannot be deleted.
- ID: f81125ac-d3b7-4573-a3b2-7099cc39df9e
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/groups/{id}` | v1.0, beta | Application, Delegated | Delegated | Group-NestingSupport.ReadWrite.All (Application) | Update-MgGroup, Update-MgBetaGroup |
| GET | `/groups/{id}/members` | v1.0, beta | Application, Delegated |  | Member.Read.Hidden (Application) | Get-MgGroupMember, Get-MgBetaGroupMember |
| DELETE | `/groups/{id}/members/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/groups/{id}/members/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgGroupMemberDirectoryObjectByRef, Remove-MgBetaGroupMemberDirectoryObjectByRef |
| POST | `/groups/{id}/members/$ref` | v1.0, beta | Application, Delegated | Delegated | RoleManagement.ReadWrite.Directory (Application) | New-MgGroupMemberByRef, New-MgBetaGroupMemberByRef |
| GET | `/groups/{id}/owners` | v1.0, beta | Application, Delegated |  | GroupMember.Read.All (Application) | Get-MgGroupOwner, Get-MgBetaGroupOwner |
| GET | `/groups/{id}/permissionGrants` | v1.0, beta | Application, Delegated |  | GroupMember.Read.All (Application) | Get-MgGroupPermissionGrant, Get-MgBetaGroupPermissionGrant |
| GET | `/groups/{id}/transitiveMembers` | v1.0, beta | Application, Delegated |  | Member.Read.Hidden (Application) | Get-MgGroupTransitiveMember, Get-MgBetaGroupTransitiveMember |
| GET | `/groups/dynamicMembershipProcessingStatus(state={id},dynamicMembershipPriority={id})` | beta | Application, Delegated |  | GroupMember.Read.All (Application) |  |

## Data it exposes

- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [groups-overview](https://learn.microsoft.com/graph/api/resources/groups-overview?view=graph-rest-1.0)
- [resourceSpecificPermissionGrant](https://learn.microsoft.com/graph/api/resources/resourcespecificpermissiongrant?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
