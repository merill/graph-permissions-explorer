# OrgSettings-Todo.ReadWrite.All

> Allows the app to read and write organization-wide Microsoft To Do settings on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/OrgSettings-Todo.ReadWrite.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read and write organization-wide Microsoft To Do settings
- Description: Allows the app to read and write organization-wide Microsoft To Do settings, without a signed-in user.
- ID: 5febc9da-e0d0-4576-bd13-ae70b2179a39
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write organization-wide Microsoft To Do settings
- Description: Allows the app to read and write organization-wide Microsoft To Do settings on behalf of the signed-in user.
- ID: 087502c2-5263-433e-abe3-8f77231a0627
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/todo` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/admin/todo` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [adminTodo](https://learn.microsoft.com/graph/api/resources/admintodo?view=graph-rest-1.0)
- [todoSettings](https://learn.microsoft.com/graph/api/resources/todosettings?view=graph-rest-1.0)
