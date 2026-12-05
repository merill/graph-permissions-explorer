# ContentActivity.Write

> Allows the application to upload bulk contents activity audit logs to the audit store.

Source: https://graphpermissions.merill.net/permission/ContentActivity.Write.html
Last changed: 2026-12-05 (1 API added)
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Upload content activity audit logs to the audit store.
- Description: Allows the application to upload bulk contents activity audit logs to the audit store.
- ID: 2932e07a-3c29-44e4-bb36-6d0fc176387f
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

### Delegated

- Display name: Upload contents activity audit logs to the audit store.
- Description: Allows the application to upload bulk contents activity audit logs to the audit store.
- ID: 948caae6-152a-48cd-a746-4844af30e8e9
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/me/dataSecurityAndGovernance/activities/contentActivities` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/dataSecurityAndGovernance/activities/contentActivities` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [contentActivity](https://learn.microsoft.com/graph/api/resources/contentactivity?view=graph-rest-1.0)
