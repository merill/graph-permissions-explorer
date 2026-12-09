# AgentCollection.ReadWrite.ManagedBy

> Allows the app to create, read, update, and delete collections that designate the calling app as their manager and manage their membership in your organization's Agent Registry without a signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentCollection.ReadWrite.ManagedBy.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read and write managed-by collections in Agent Registry
- Description: Allows the app to create, read, update, and delete collections that designate the calling app as their manager and manage their membership in your organization's Agent Registry without a signed-in user.
- ID: 2e0fb698-9996-479f-926b-ce63f4397829
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)


## APIs (11)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/agentRegistry/agentCollections` | beta | Application |  |  |  |
| POST | `/agentRegistry/agentCollections` | beta | Application |  |  |  |
| GET | `/agentRegistry/agentCollections/{id}` | beta | Application |  |  |  |
| PATCH | `/agentRegistry/agentCollections/{id}` | beta | Application |  |  |  |
| DELETE | `/agentRegistry/agentCollections/{id}` | beta | Application |  |  |  |
| GET | `/agentRegistry/agentCollections/{id}/members` | beta | Application |  |  |  |
| DELETE | `/agentRegistry/agentCollections/{id}/members/{id}/$ref` | beta | Application |  |  |  |
| POST | `/agentRegistry/agentCollections/{id}/members/$ref` | beta | Application |  |  |  |
| GET | `/agentRegistry/agentInstances/{id}/collections/{id}/members` | beta | Application |  |  |  |
| DELETE | `/agentRegistry/agentInstances/{id}/collections/{id}/members/{id}/$ref` | beta | Application | Application |  |  |
| POST | `/agentRegistry/agentInstances/{id}/collections/{id}/members/$ref` | beta | Application | Application |  |  |

## Data it exposes

- [agentCollection](https://learn.microsoft.com/graph/api/resources/agentcollection?view=graph-rest-1.0)
- [agentInstance](https://learn.microsoft.com/graph/api/resources/agentinstance?view=graph-rest-1.0)
