# AgentCollection.Read.Global

> Allows the app to read global collection and its membership in your organization's Agent Registry on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentCollection.Read.Global.html
Data checked: 2026-12-08

## Permission types


### Delegated

- Display name: Read global collection in Agent Registry
- Description: Allows the app to read global collection and its membership in your organization's Agent Registry on behalf of the signed-in user.
- ID: b14924c8-87f1-438a-81f2-dc370ba2f45d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/agentRegistry/agentCollections` | beta | Delegated |  | AgentCollection.Read.All (Delegated) |  |
| GET | `/agentRegistry/agentCollections/{id}` | beta | Delegated |  | AgentCollection.Read.All (Delegated) |  |
| GET | `/agentRegistry/agentCollections/{id}/members` | beta | Delegated |  | AgentCollection.Read.All (Delegated) |  |
| GET | `/agentRegistry/agentInstances/{id}/collections/{id}/members` | beta | Delegated |  | AgentCollection.Read.All (Delegated) |  |

## Data it exposes

- [agentCollection](https://learn.microsoft.com/graph/api/resources/agentcollection?view=graph-rest-1.0)
- [agentInstance](https://learn.microsoft.com/graph/api/resources/agentinstance?view=graph-rest-1.0)
