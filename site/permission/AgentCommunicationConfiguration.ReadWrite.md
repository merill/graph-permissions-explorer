# AgentCommunicationConfiguration.ReadWrite

> Allows the app to read and update the communication configuration of agent blueprints on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentCommunicationConfiguration.ReadWrite.html
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: Read and write agent communication configuration
- Description: Allows the app to read and update the communication configuration of agent blueprints on behalf of the signed-in user.
- ID: 15e0db35-0641-4175-b014-c2cb39286338
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/communicationConfiguration` | beta | Delegated | Delegated |  |  |
| PUT | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/communicationConfiguration` | beta | Delegated | Delegated |  |  |
| GET | `/servicePrincipals/microsoft.graph.agentIdentity/{id}/communicationConfiguration` | beta | Delegated | Delegated |  |  |
| PUT | `/servicePrincipals/microsoft.graph.agentIdentity/{id}/communicationConfiguration` | beta | Delegated | Delegated |  |  |
| POST | `/servicePrincipals/microsoft.graph.agentIdentity/{id}/communicationConfiguration/reset` | beta | Delegated | Delegated |  |  |

## Data it exposes

- [agentCommunicationConfiguration](https://learn.microsoft.com/graph/api/resources/agentcommunicationconfiguration?view=graph-rest-1.0)
- [agentEndpointConfiguration](https://learn.microsoft.com/graph/api/resources/agentendpointconfiguration?view=graph-rest-1.0)
- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [agentTeamworkConfiguration](https://learn.microsoft.com/graph/api/resources/agentteamworkconfiguration?view=graph-rest-1.0)
- [enums](https://learn.microsoft.com/graph/api/resources/enums?view=graph-rest-1.0)
