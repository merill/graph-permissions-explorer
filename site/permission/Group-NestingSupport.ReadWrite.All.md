# Group-NestingSupport.ReadWrite.All

> Allows the app to read and write groups' disableNesting property on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Group-NestingSupport.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write groups' disableNesting property
- Description: Allows the app to read and write groups' disableNesting property without a signed-in user.
- ID: 2d53948b-d2c5-4008-9c4e-6361bf192555
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write groups' disableNesting property
- Description: Allows the app to read and write groups' disableNesting property on behalf of the signed-in user.
- ID: afc507db-8793-4d2f-999d-6e34cff02b7c
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/groups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroup, Get-MgBetaGroup |
| GET | `/groups/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroup, Get-MgBetaGroup |
| PATCH | `/groups/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgGroup, Update-MgBetaGroup |
| GET | `/groups/delta` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupDelta, Get-MgBetaGroupDelta |

## Data it exposes

- [assignedLabel](https://learn.microsoft.com/graph/api/resources/assignedlabel?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [groupWritebackConfiguration](https://learn.microsoft.com/graph/api/resources/groupwritebackconfiguration?view=graph-rest-1.0)
