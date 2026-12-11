# AgentCardManifest.ReadWrite.ManagedBy

> Allows the app to read and write agent card manifests that name it as manager in your organization's Agent Registry without a signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentCardManifest.ReadWrite.ManagedBy.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write managed-by agent card manifests in Agent Registry
- Description: Allows the app to read and write agent card manifests that name it as manager in your organization's Agent Registry without a signed-in user.
- ID: 77f6034c-52f5-4526-9fa1-d55a67e72cc4
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)


## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/agentRegistry/agentCardManifests` | beta | Application |  |  |  |
| GET | `/agentRegistry/agentCardManifests/{id}` | beta | Application |  |  |  |
| PATCH | `/agentRegistry/agentCardManifests/{id}` | beta | Application |  |  |  |
| GET | `/agentRegistry/agentInstances?$filter=agentCardManifest/ideq'{id}'` | beta | Application |  |  |  |
| GET | `/agentRegistry/agentInstances/{id}/agentCardManifest` | beta | Application |  |  |  |

## Data it exposes

- [agentCapabilities](https://learn.microsoft.com/graph/api/resources/agentcapabilities?view=graph-rest-1.0)
- [agentCardManifest](https://learn.microsoft.com/graph/api/resources/agentcardmanifest?view=graph-rest-1.0)
- [agentInstance](https://learn.microsoft.com/graph/api/resources/agentinstance?view=graph-rest-1.0)
- [agentProvider](https://learn.microsoft.com/graph/api/resources/agentprovider?view=graph-rest-1.0)
- [agentSkill](https://learn.microsoft.com/graph/api/resources/agentskill?view=graph-rest-1.0)
- [securityRequirement](https://learn.microsoft.com/graph/api/resources/securityrequirement?view=graph-rest-1.0)
- [securitySchemes](https://learn.microsoft.com/graph/api/resources/securityschemes?view=graph-rest-1.0)
