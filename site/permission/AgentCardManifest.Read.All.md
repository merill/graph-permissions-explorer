# AgentCardManifest.Read.All

> Allows the app to read agent card manifests in your organization's Agent Registry on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentCardManifest.Read.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read all agent card manifests in Agent Registry
- Description: Allows the app to read all agent card manifests in your organization's Agent Registry without a signed-in user.
- ID: 3ee18438-e6e5-4858-8f1c-d7b723b45213
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all agent card manifests in Agent Registry
- Description: Allows the app to read agent card manifests in your organization's Agent Registry on behalf of the signed-in user.
- ID: ada96a26-9579-4c29-a578-c3482a765716
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/agentRegistry/agentCardManifests` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/agentRegistry/agentCardManifests/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/agentRegistry/agentInstances?$filter=agentCardManifest/ideq'{id}'` | beta | Application, Delegated |  | AgentInstance.Read.All (Application) |  |
| GET | `/agentRegistry/agentInstances/{id}/agentCardManifest` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [agentCardManifest](https://learn.microsoft.com/graph/api/resources/agentcardmanifest?view=graph-rest-1.0)
- [agentInstance](https://learn.microsoft.com/graph/api/resources/agentinstance?view=graph-rest-1.0)
