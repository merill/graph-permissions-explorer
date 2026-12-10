# AgentInstance.ReadWrite.ManagedBy

> Allows the app to create, read, update, and delete agent instances that designate the calling app as their manager in your organization's Agent Registry without a signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentInstance.ReadWrite.ManagedBy.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write managed-by agent instances in Agent Registry
- Description: Allows the app to create, read, update, and delete agent instances that designate the calling app as their manager in your organization's Agent Registry without a signed-in user.
- ID: 782ab1bf-24f1-4c27-8bbc-2006d42792a6
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)


## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/agentRegistry/agentCollections/{id}/members/{id}/$ref` | beta | Application |  |  |  |
| GET | `/agentRegistry/agentInstances` | beta | Application |  |  |  |
| POST | `/agentRegistry/agentInstances` | beta | Application |  |  |  |
| GET | `/agentRegistry/agentInstances/{id}` | beta | Application |  |  |  |
| PATCH | `/agentRegistry/agentInstances/{id}` | beta | Application |  |  |  |
| DELETE | `/agentRegistry/agentInstances/{id}` | beta | Application |  |  |  |
| GET | `/agentRegistry/agentInstances/{id}/agentCardManifest` | beta | Application |  |  |  |
| GET | `/agentRegistry/agentInstances/{id}/collections` | beta | Application |  |  |  |
| POST | `/agentRegistry/agentInstances/{id}/collections/{id}/members/$ref` | beta | Application |  | AgentCollection.ReadWrite.ManagedBy (Application) |  |

## Data it exposes

- [agentCardManifest](https://learn.microsoft.com/graph/api/resources/agentcardmanifest?view=graph-rest-1.0)
- [agentCardSignature](https://learn.microsoft.com/graph/api/resources/agentcardsignature?view=graph-rest-1.0)
- [agentCollection](https://learn.microsoft.com/graph/api/resources/agentcollection?view=graph-rest-1.0)
- [agentInstance](https://learn.microsoft.com/graph/api/resources/agentinstance?view=graph-rest-1.0)
- [agentInterface](https://learn.microsoft.com/graph/api/resources/agentinterface?view=graph-rest-1.0)
