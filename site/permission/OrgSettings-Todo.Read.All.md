# OrgSettings-Todo.Read.All

> Allows the app to read organization-wide Microsoft To Do settings on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/OrgSettings-Todo.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read organization-wide Microsoft To Do settings
- Description: Allows the app to read organization-wide Microsoft To Do settings, without a signed-in user.
- ID: e4d9cd09-d858-4363-9410-abb96737f0cf
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read organization-wide Microsoft To Do settings
- Description: Allows the app to read organization-wide Microsoft To Do settings on behalf of the signed-in user.
- ID: 7ff96f41-f022-45ba-acd8-ef3f03063d6b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/todo` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [adminTodo](https://learn.microsoft.com/graph/api/resources/admintodo?view=graph-rest-1.0)
