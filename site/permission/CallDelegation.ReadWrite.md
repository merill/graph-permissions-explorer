# CallDelegation.ReadWrite

> Allows the app to read and write delegation settings of you

Source: https://graphpermissions.merill.net/permission/CallDelegation.ReadWrite.html
Last changed: 2026-12-05 (4 APIs added)
Data checked: 2026-12-05

## Permission types


### Delegated

- Display name: Read and write delegation settings
- Description: Allows the app to read and write delegation settings of you
- ID: 599abf67-f72b-4b5f-98a3-cb38fe646118
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (14)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/communications/callSettings/delegates` | beta | Delegated |  |  |  |
| POST | `/me/communications/callSettings/delegates` | beta | Delegated | Delegated |  |  |
| GET | `/me/communications/callSettings/delegates/{id}` | beta | Delegated |  |  |  |
| PATCH | `/me/communications/callSettings/delegates/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/me/communications/callSettings/delegates/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/me/communications/callSettings/delegators` | beta | Delegated |  |  |  |
| GET | `/me/communications/callSettings/delegators/{id}` | beta | Delegated |  |  |  |
| GET | `/users/{id}/communications/callSettings/delegates` | beta | Delegated |  |  |  |
| POST | `/users/{id}/communications/callSettings/delegates` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/communications/callSettings/delegates/{id}` | beta | Delegated |  |  |  |
| PATCH | `/users/{id}/communications/callSettings/delegates/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/communications/callSettings/delegates/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/communications/callSettings/delegators` | beta | Delegated |  |  |  |
| GET | `/users/{id}/communications/callSettings/delegators/{id}` | beta | Delegated |  |  |  |

## Data it exposes

- [delegationSettings](https://learn.microsoft.com/graph/api/resources/delegationsettings?view=graph-rest-1.0)
