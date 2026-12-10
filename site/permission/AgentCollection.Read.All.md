# AgentCollection.Read.All

> Allows the app to read collections and their membership in your organization's Agent Registry on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentCollection.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all collections in Agent Registry, except quarantined and global
- Description: Allows the app to read all collections and their membership in your organization's Agent Registry without a signed-in user.
- ID: e65ee1da-d1d5-467b-bdd0-3e9bb94e6e0c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all collections in Agent Registry, except quarantined and global
- Description: Allows the app to read collections and their membership in your organization's Agent Registry on behalf of the signed-in user.
- ID: fa50be38-fdff-469c-96dc-ef5fce3c64bf
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/agentRegistry/agentCollections` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/agentRegistry/agentCollections/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/agentRegistry/agentCollections/{id}/members` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/agentRegistry/agentInstances/{id}/collections/{id}/members` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [agentCollection](https://learn.microsoft.com/graph/api/resources/agentcollection?view=graph-rest-1.0)
- [agentInstance](https://learn.microsoft.com/graph/api/resources/agentinstance?view=graph-rest-1.0)
