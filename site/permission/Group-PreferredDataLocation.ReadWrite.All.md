# Group-PreferredDataLocation.ReadWrite.All

> Allows the app to create, read and update groups’ preferred data location property that you have access to in the organization, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Group-PreferredDataLocation.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write all groups’ preferred data location property
- Description: Allows the app to create, read and update all groups’ preferred data location property, without a signed-in user.
- ID: 603ce4e3-fb05-4b63-91ba-729bb1dca667
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all groups’ preferred data location property that user can access
- Description: Allows the app to create, read and update groups’ preferred data location property that you have access to in the organization, on behalf of the signed-in user.
- ID: 7ba6c25f-c181-4bfd-80b1-3ac184ac5629
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/groups` | v1.0, beta | Application, Delegated |  | Group.ReadBasic.All (Application) | Get-MgGroup, Get-MgBetaGroup |
| POST | `/groups` | v1.0, beta | Application, Delegated |  | Group.Create (Application) | New-MgGroup, New-MgBetaGroup |
| GET | `/groups/{id}` | v1.0, beta | Application, Delegated |  | Group-NestingSupport.ReadWrite.All (Application) | Get-MgGroup, Get-MgBetaGroup |
| PATCH | `/groups/{id}` | v1.0, beta | Application, Delegated |  | Group-NestingSupport.ReadWrite.All (Application), Device.Read.All (Delegated) | Update-MgGroup, Update-MgBetaGroup |

## Data it exposes

- [assignedLabel](https://learn.microsoft.com/graph/api/resources/assignedlabel?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [groupWritebackConfiguration](https://learn.microsoft.com/graph/api/resources/groupwritebackconfiguration?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
