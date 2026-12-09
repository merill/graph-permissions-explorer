# AgentCollection.Read.Quarantined

> Allows the app to read quarantined collection and its membership in your organization's Agent Registry on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentCollection.Read.Quarantined.html
Data checked: 2026-12-09

## Permission types


### Delegated

- Display name: Read quarantined collection in Agent Registry
- Description: Allows the app to read quarantined collection and its membership in your organization's Agent Registry on behalf of the signed-in user.
- ID: 43acfda3-daf3-4aa4-955d-b051d0024e82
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
