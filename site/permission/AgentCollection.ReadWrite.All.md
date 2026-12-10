# AgentCollection.ReadWrite.All

> Allows the app to create, read, update, and delete collections and manage their membership in your organization's Agent Registry on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentCollection.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write all collections in Agent Registry, except quarantined and global
- Description: Allows the app to create, read, update, and delete all collections and manage their membership in your organization's Agent Registry without a signed-in user.
- ID: feb31d7d-a227-4487-898c-e014840d07b3
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write collections in Agent Registry, except quarantined and global
- Description: Allows the app to create, read, update, and delete collections and manage their membership in your organization's Agent Registry on behalf of the signed-in user.
- ID: 6d8a7002-a05e-4b95-a768-0e6f0badc6c8
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (11)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/agentRegistry/agentCollections` | beta | Application, Delegated |  | AgentCollection.Read.All (Application) |  |
| POST | `/agentRegistry/agentCollections` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/agentRegistry/agentCollections/{id}` | beta | Application, Delegated |  | AgentCollection.Read.All (Application) |  |
| PATCH | `/agentRegistry/agentCollections/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/agentRegistry/agentCollections/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/agentRegistry/agentCollections/{id}/members` | beta | Application, Delegated |  | AgentCollection.Read.All (Application) |  |
| DELETE | `/agentRegistry/agentCollections/{id}/members/{id}/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/agentRegistry/agentCollections/{id}/members/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/agentRegistry/agentInstances/{id}/collections/{id}/members` | beta | Application, Delegated |  | AgentCollection.Read.All (Application) |  |
| DELETE | `/agentRegistry/agentInstances/{id}/collections/{id}/members/{id}/$ref` | beta | Application, Delegated | Delegated | AgentCollection.ReadWrite.ManagedBy (Application) |  |
| POST | `/agentRegistry/agentInstances/{id}/collections/{id}/members/$ref` | beta | Application, Delegated | Delegated | AgentCollection.ReadWrite.ManagedBy (Application) |  |

## Data it exposes

- [agentCollection](https://learn.microsoft.com/graph/api/resources/agentcollection?view=graph-rest-1.0)
- [agentInstance](https://learn.microsoft.com/graph/api/resources/agentinstance?view=graph-rest-1.0)
