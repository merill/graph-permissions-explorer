# AgentCommunicationConfiguration.ReadWrite.All

> Allows the app to read and update the communication configuration of agent blueprints without a signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentCommunicationConfiguration.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write all agent communication configurations
- Description: Allows the app to read and update the communication configuration of agent blueprints without a signed-in user.
- ID: 9c72696d-c77b-4d8d-b59e-dfca4792c9ec
- Admin consent required: Yes
- Microsoft privilege level: unknown


## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/communicationConfiguration` | beta | Application | Application |  |  |
| PUT | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/communicationConfiguration` | beta | Application | Application |  |  |
| GET | `/servicePrincipals/microsoft.graph.agentIdentity/{id}/communicationConfiguration` | beta | Application | Application |  |  |
| PUT | `/servicePrincipals/microsoft.graph.agentIdentity/{id}/communicationConfiguration` | beta | Application | Application |  |  |
| POST | `/servicePrincipals/microsoft.graph.agentIdentity/{id}/communicationConfiguration/reset` | beta | Application | Application |  |  |

## Data it exposes

- [agentCommunicationConfiguration](https://learn.microsoft.com/graph/api/resources/agentcommunicationconfiguration?view=graph-rest-1.0)
- [agentEndpointConfiguration](https://learn.microsoft.com/graph/api/resources/agentendpointconfiguration?view=graph-rest-1.0)
- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [agentTeamworkConfiguration](https://learn.microsoft.com/graph/api/resources/agentteamworkconfiguration?view=graph-rest-1.0)
- [enums](https://learn.microsoft.com/graph/api/resources/enums?view=graph-rest-1.0)
