# CallDelegation.Read.All

> Allows the app to read delegation settings of you

Source: https://graphpermissions.merill.net/permission/CallDelegation.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read delegation settings
- Description: Allows the app to read delegation settings of you
- ID: 5aa33e77-b893-495e-bdc5-4bf6f27d42a0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/users/{id}/communications/callSettings/delegates` | beta | Application | Application |  |  |
| GET | `/users/{id}/communications/callSettings/delegates/{id}` | beta | Application | Application |  |  |
| GET | `/users/{id}/communications/callSettings/delegators` | beta | Application | Application |  |  |
| GET | `/users/{id}/communications/callSettings/delegators/{id}` | beta | Application | Application |  |  |
