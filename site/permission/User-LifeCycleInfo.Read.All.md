# User-LifeCycleInfo.Read.All

> Allows the app to read the lifecycle information like employeeLeaveDateTime of users in your organization, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/User-LifeCycleInfo.Read.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read all users' lifecycle information
- Description: Allows the app to read the lifecycle information like employeeLeaveDateTime of users in your organization, without a signed-in user.
- ID: 8556a004-db57-4d7a-8b82-97a13428e96f
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read all users' lifecycle information
- Description: Allows the app to read the lifecycle information like employeeLeaveDateTime of users in your organization, on behalf of the signed-in user.
- ID: ed8d2a04-0374-41f1-aefe-da8ac87ccc87
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me` | v1.0, beta | Application, Delegated | Delegated | User.Read.All (Application) | Get-MgUser, Get-MgBetaUser |
| GET | `/users/{id}` | v1.0 | Application, Delegated | Delegated | User.Read.All (Application) | Get-MgUser |
| GET | `/users/{id}/microsoft.graph.agentUser?$select=id,managerApplications` | v1.0 | Application, Delegated | Delegated | User.ReadBasic.All (Application) |  |
| GET | `/users/microsoft.graph.agentUser/{id}` | v1.0, beta | Application, Delegated | Delegated | User.ReadBasic.All (Application) |  |

## Data it exposes

- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
