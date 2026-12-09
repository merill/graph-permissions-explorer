# Group.ManageProtection.All

> Allows the app to list groups, and to read their basic properties and manage the MIP label for all label enabled groups on behalf of the signed-in user. 

Source: https://graphpermissions.merill.net/permission/Group.ManageProtection.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Manage the Microsoft Information Protection (MIP) label for M365 and security groups.
- Description: Allows the app to list groups, and to read their basic properties and manage the MIP label for all label enabled groups without a signed-in user.
- ID: 60f8cea0-2476-45c9-ab18-70e79e60ad14
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Manage the Microsoft Information Protection (MIP) label for M365 and security groups.
- Description: Allows the app to list groups, and to read their basic properties and manage the MIP label for all label enabled groups on behalf of the signed-in user. 
- ID: 36263ed6-285e-4f84-b25a-62ec2ba17d29
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/groups` | v1.0, beta | Application, Delegated |  | Group.ReadBasic.All (Application) | Get-MgGroup, Get-MgBetaGroup |
| GET | `/groups/{id}` | v1.0, beta | Application, Delegated |  | Group-NestingSupport.ReadWrite.All (Application) | Get-MgGroup, Get-MgBetaGroup |
| PATCH | `/groups/{id}` | v1.0, beta | Application, Delegated |  | Group-NestingSupport.ReadWrite.All (Application), Device.Read.All (Delegated) | Update-MgGroup, Update-MgBetaGroup |

## Data it exposes

- [assignedLabel](https://learn.microsoft.com/graph/api/resources/assignedlabel?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [groupWritebackConfiguration](https://learn.microsoft.com/graph/api/resources/groupwritebackconfiguration?view=graph-rest-1.0)
