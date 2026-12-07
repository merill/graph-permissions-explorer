# CallDelegation.ReadWrite.All

> Allows the app to read and write delegation settings of you

Source: https://graphpermissions.merill.net/permission/CallDelegation.ReadWrite.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read and write delegation settings
- Description: Allows the app to read and write delegation settings of you
- ID: 8d06abce-e69b-4122-ba60-4f901bb1db2f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/users/{id}/communications/callSettings/delegates` | beta | Application |  | CallDelegation.Read.All (Application) |  |
| POST | `/users/{id}/communications/callSettings/delegates` | beta | Application | Application |  |  |
| GET | `/users/{id}/communications/callSettings/delegates/{id}` | beta | Application |  | CallDelegation.Read.All (Application) |  |
| PATCH | `/users/{id}/communications/callSettings/delegates/{id}` | beta | Application | Application |  |  |
| DELETE | `/users/{id}/communications/callSettings/delegates/{id}` | beta | Application | Application |  |  |
| GET | `/users/{id}/communications/callSettings/delegators` | beta | Application |  | CallDelegation.Read.All (Application) |  |
| GET | `/users/{id}/communications/callSettings/delegators/{id}` | beta | Application |  | CallDelegation.Read.All (Application) |  |
