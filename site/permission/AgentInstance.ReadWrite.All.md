# AgentInstance.ReadWrite.All

> Allows the app to create, read, update, and delete agent instances in your organization's Agent Registry on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentInstance.ReadWrite.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read and write all agent instances in Agent Registry
- Description: Allows the app to create, read, update, and delete all agent instances in your organization's Agent Registry without a signed-in user.
- ID: 07abdd95-78dc-4353-bd32-09f880ea43d0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write agent instances in Agent Registry
- Description: Allows the app to create, read, update, and delete agent instances in your organization's Agent Registry on behalf of the signed-in user.
- ID: fc79e324-da24-497a-b5ec-e7de08320375
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/agentRegistry/agentCollections/{id}/members/{id}/$ref` | beta | Application, Delegated |  | AgentInstance.Read.All (Application) |  |
| GET | `/agentRegistry/agentInstances` | beta | Application, Delegated |  | AgentInstance.Read.All (Application) |  |
| POST | `/agentRegistry/agentInstances` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/agentRegistry/agentInstances/{id}` | beta | Application, Delegated |  | AgentInstance.Read.All (Application) |  |
| PATCH | `/agentRegistry/agentInstances/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/agentRegistry/agentInstances/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/agentRegistry/agentInstances/{id}/agentCardManifest` | beta | Application, Delegated |  | AgentInstance.Read.All (Application) |  |
| GET | `/agentRegistry/agentInstances/{id}/collections` | beta | Application, Delegated |  | AgentInstance.Read.All (Application) |  |
| POST | `/agentRegistry/agentInstances/{id}/collections/{id}/members/$ref` | beta | Application, Delegated |  | AgentCollection.ReadWrite.ManagedBy (Application), AgentInstance.Read.All (Delegated) |  |

## Data it exposes

- [agentCardManifest](https://learn.microsoft.com/graph/api/resources/agentcardmanifest?view=graph-rest-1.0)
- [agentCardSignature](https://learn.microsoft.com/graph/api/resources/agentcardsignature?view=graph-rest-1.0)
- [agentCollection](https://learn.microsoft.com/graph/api/resources/agentcollection?view=graph-rest-1.0)
- [agentInstance](https://learn.microsoft.com/graph/api/resources/agentinstance?view=graph-rest-1.0)
- [agentInterface](https://learn.microsoft.com/graph/api/resources/agentinterface?view=graph-rest-1.0)
