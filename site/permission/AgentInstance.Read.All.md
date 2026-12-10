# AgentInstance.Read.All

> Allows the app to read agent instances and their related collections in your organization's Agent Registry on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentInstance.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all agent instances in Agent Registry
- Description: Allows the app to read all agent instances and their related collections in your organization's Agent Registry without a signed-in user.
- ID: 799a4732-85b8-4c67-b048-75f0e88a232b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all agent instances in Agent Registry
- Description: Allows the app to read agent instances and their related collections in your organization's Agent Registry on behalf of the signed-in user.
- ID: 4c3c738a-2df0-4877-bf4a-f796950ff34c
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/agentRegistry/agentCollections/{id}/members/{id}/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/agentRegistry/agentInstances` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/agentRegistry/agentInstances/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/agentRegistry/agentInstances/{id}/agentCardManifest` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/agentRegistry/agentInstances/{id}/collections` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/agentRegistry/agentInstances/{id}/collections/{id}/members/$ref` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [agentCardManifest](https://learn.microsoft.com/graph/api/resources/agentcardmanifest?view=graph-rest-1.0)
- [agentCollection](https://learn.microsoft.com/graph/api/resources/agentcollection?view=graph-rest-1.0)
- [agentInstance](https://learn.microsoft.com/graph/api/resources/agentinstance?view=graph-rest-1.0)
