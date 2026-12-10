# AgentCardManifest.ReadWrite.All

> Allows the app to read and write agent card manifests in your organization's Agent Registry on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentCardManifest.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write all agent card manifests in Agent Registry
- Description: Allows the app to read and write to all agent card manifests in your organization's Agent Registry without a signed-in user.
- ID: 228b1a03-f7ca-4348-b50d-e8a547ab61af
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write agent card manifests in Agent Registry
- Description: Allows the app to read and write agent card manifests in your organization's Agent Registry on behalf of the signed-in user.
- ID: 80151b1a-1c31-4846-ae0d-c79939ee13d1
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/agentRegistry/agentCardManifests` | beta | Application, Delegated |  | AgentCardManifest.Read.All (Application) |  |
| GET | `/agentRegistry/agentCardManifests/{id}` | beta | Application, Delegated |  | AgentCardManifest.Read.All (Application) |  |
| PATCH | `/agentRegistry/agentCardManifests/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/agentRegistry/agentInstances?$filter=agentCardManifest/ideq'{id}'` | beta | Application, Delegated |  | AgentInstance.Read.All (Application) |  |
| GET | `/agentRegistry/agentInstances/{id}/agentCardManifest` | beta | Application, Delegated |  | AgentInstance.Read.All (Application) |  |

## Data it exposes

- [agentCapabilities](https://learn.microsoft.com/graph/api/resources/agentcapabilities?view=graph-rest-1.0)
- [agentCardManifest](https://learn.microsoft.com/graph/api/resources/agentcardmanifest?view=graph-rest-1.0)
- [agentInstance](https://learn.microsoft.com/graph/api/resources/agentinstance?view=graph-rest-1.0)
- [agentProvider](https://learn.microsoft.com/graph/api/resources/agentprovider?view=graph-rest-1.0)
- [agentSkill](https://learn.microsoft.com/graph/api/resources/agentskill?view=graph-rest-1.0)
- [securityRequirement](https://learn.microsoft.com/graph/api/resources/securityrequirement?view=graph-rest-1.0)
- [securitySchemes](https://learn.microsoft.com/graph/api/resources/securityschemes?view=graph-rest-1.0)
