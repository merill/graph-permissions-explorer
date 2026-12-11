# SchedulePermissions.ReadWrite.All

> Allows the app to read/write schedule permissions for a specific role in Shifts application on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/SchedulePermissions.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read/Write schedule permissions for a role
- Description: Allows the app to read/write schedule permissions for a specific role in Shifts application without a signed-in user.
- ID: 7239b71d-b402-4150-b13d-78ecfe8df441
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read/Write schedule permissions for a role.
- Description: Allows the app to read/write schedule permissions for a specific role in Shifts application on behalf of the signed-in user.
- ID: 07919803-6073-4cd8-bc55-28077db0ee10
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/team/{id}/schedule/shiftsRoleDefinitions/{id}` | beta | Application, Delegated |  | Schedule.Read.All (Application) |  |
| PATCH | `/team/{id}/schedule/shiftsRoleDefinitions/{id}` | beta | Application, Delegated |  | Schedule.ReadWrite.All (Application) |  |
| GET | `/teams/{id}/schedule/shiftsRoleDefinitions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTeamScheduleShiftRoleDefinition |
| PUT | `/teams/{id}/schedule/shiftsRoleDefinitions` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/teams/{id}/schedule/shiftsRoleDefinitions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/teams/{id}/schedule/shiftsRoleDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTeamScheduleShiftRoleDefinition |
| PUT | `/teams/{id}/schedule/shiftsRoleDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/teams/{id}/schedule/shiftsRoleDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaTeamScheduleShiftRoleDefinition |

## Data it exposes

- [shiftsRoleDefinition](https://learn.microsoft.com/graph/api/resources/shiftsroledefinition?view=graph-rest-1.0)
- [shiftsRolePermission](https://learn.microsoft.com/graph/api/resources/shiftsrolepermission?view=graph-rest-1.0)
