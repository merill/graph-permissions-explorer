# AgentCollection.ReadWrite.Global

> Allows the app to read and update global collection and manage its membership in your organization's Agent Registry on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentCollection.ReadWrite.Global.html
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: Read and write global collection in Agent Registry
- Description: Allows the app to read and update global collection and manage its membership in your organization's Agent Registry on behalf of the signed-in user.
- ID: c001dd65-8a6b-4349-ab0c-4e8a410d28d2
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (11)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/agentRegistry/agentCollections` | beta | Delegated |  | AgentCollection.Read.All (Delegated) |  |
| POST | `/agentRegistry/agentCollections` | beta | Delegated |  | AgentCollection.ReadWrite.All (Delegated) |  |
| GET | `/agentRegistry/agentCollections/{id}` | beta | Delegated |  | AgentCollection.Read.All (Delegated) |  |
| PATCH | `/agentRegistry/agentCollections/{id}` | beta | Delegated |  | AgentCollection.ReadWrite.All (Delegated) |  |
| DELETE | `/agentRegistry/agentCollections/{id}` | beta | Delegated |  | AgentCollection.ReadWrite.All (Delegated) |  |
| GET | `/agentRegistry/agentCollections/{id}/members` | beta | Delegated |  | AgentCollection.Read.All (Delegated) |  |
| DELETE | `/agentRegistry/agentCollections/{id}/members/{id}/$ref` | beta | Delegated |  | AgentCollection.ReadWrite.All (Delegated) |  |
| POST | `/agentRegistry/agentCollections/{id}/members/$ref` | beta | Delegated |  | AgentCollection.ReadWrite.All (Delegated) |  |
| GET | `/agentRegistry/agentInstances/{id}/collections/{id}/members` | beta | Delegated |  | AgentCollection.Read.All (Delegated) |  |
| DELETE | `/agentRegistry/agentInstances/{id}/collections/{id}/members/{id}/$ref` | beta | Delegated |  | AgentCollection.ReadWrite.All (Delegated) |  |
| POST | `/agentRegistry/agentInstances/{id}/collections/{id}/members/$ref` | beta | Delegated |  | AgentInstance.Read.All (Delegated) |  |

## Data it exposes

- [agentCollection](https://learn.microsoft.com/graph/api/resources/agentcollection?view=graph-rest-1.0)
- [agentInstance](https://learn.microsoft.com/graph/api/resources/agentinstance?view=graph-rest-1.0)
