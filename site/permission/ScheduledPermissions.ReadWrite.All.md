# ScheduledPermissions.ReadWrite.All

> **Hidden permission.** Microsoft has set it up but not released it yet. It is not on the Microsoft Graph service principal, so apps cannot request or be granted it today. It might show up in the future, or not at all. Listed for reference only.

Source: https://graphpermissions.merill.net/permission/ScheduledPermissions.ReadWrite.All.html
Data checked: 2026-12-20

## Permission types


### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/identityGovernance/permissionsManagement/scheduledPermissionsRequests` | beta | Delegated | Delegated |  | New-MgBetaIdentityGovernancePermissionManagementScheduledPermissionRequest |

## Data it exposes

- [permissionsDefinition](https://learn.microsoft.com/graph/api/resources/permissionsdefinition?view=graph-rest-1.0)
- [requestSchedule](https://learn.microsoft.com/graph/api/resources/requestschedule?view=graph-rest-1.0)
- [scheduledPermissionsRequest](https://learn.microsoft.com/graph/api/resources/scheduledpermissionsrequest?view=graph-rest-1.0)
- [ticketInfo](https://learn.microsoft.com/graph/api/resources/ticketinfo?view=graph-rest-1.0)
