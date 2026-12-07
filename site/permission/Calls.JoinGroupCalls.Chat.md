# Calls.JoinGroupCalls.Chat

> 

Source: https://graphpermissions.merill.net/permission/Calls.JoinGroupCalls.Chat.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)


## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/app/calls` | beta | Application | Application |  |  |
| POST | `/communications/calls` | v1.0, beta | Application | Application |  | New-MgCommunicationCall, New-MgBetaCommunicationCall |

## Data it exposes

- [appHostedMediaConfig](https://learn.microsoft.com/graph/api/resources/apphostedmediaconfig?view=graph-rest-1.0)
- [call](https://learn.microsoft.com/graph/api/resources/call?view=graph-rest-1.0)
- [identitySet](https://learn.microsoft.com/graph/api/resources/identityset?view=graph-rest-1.0)
