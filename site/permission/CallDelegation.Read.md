# CallDelegation.Read

> Allows the app to read delegation settings of you

Source: https://graphpermissions.merill.net/permission/CallDelegation.Read.html
Last changed: 2026-12-05 (1 API added)
Data checked: 2026-12-11

## Permission types


### Delegated

- Display name: Read delegation settings
- Description: Allows the app to read delegation settings of you
- ID: 305b375b-00fe-48bf-81bc-e8d78954c1b6
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/communications/callSettings/delegates` | beta | Delegated | Delegated |  |  |
| GET | `/me/communications/callSettings/delegates/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/me/communications/callSettings/delegators` | beta | Delegated | Delegated |  |  |
| GET | `/me/communications/callSettings/delegators/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/communications/callSettings/delegates` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/communications/callSettings/delegates/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/communications/callSettings/delegators` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/communications/callSettings/delegators/{id}` | beta | Delegated | Delegated |  |  |

## Data it exposes

- [delegationsettings](https://learn.microsoft.com/graph/api/resources/delegationsettings?view=graph-rest-1.0)
