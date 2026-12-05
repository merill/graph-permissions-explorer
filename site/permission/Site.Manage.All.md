# Site.Manage.All

> 

Source: https://graphpermissions.merill.net/permission/Site.Manage.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: unknown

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
| POST | `/sites/{id}/contentModels/{id}/addToDrive` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [contentModel](https://learn.microsoft.com/graph/api/resources/contentmodel?view=graph-rest-1.0)
- [contentModelUsage](https://learn.microsoft.com/graph/api/resources/contentmodelusage?view=graph-rest-1.0)
