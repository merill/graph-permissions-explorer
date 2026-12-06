# Sites.Archive.All

> Allow the application to archive/reactivate site collections without a signed in user.

Source: https://graphpermissions.merill.net/permission/Sites.Archive.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Archive/reactivate Site Collections without a signed in user.
- Description: Allow the application to archive/reactivate site collections without a signed in user.
- ID: e3530185-4080-478c-a4ab-39322704df58
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/sites/{id}/archive` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaArchiveSite |
| POST | `/sites/{id}/unarchive` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaUnarchiveSite |

## Data it exposes

- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
