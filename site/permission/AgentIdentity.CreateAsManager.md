# AgentIdentity.CreateAsManager

> Allows the app to create agent identities as the parent agent identity blueprint and fully manage them, including reading, updating, and deleting, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentIdentity.CreateAsManager.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Create and manage agent identities as the parent agent identity blueprint
- Description: Allows the app to create agent identities as the parent agent identity blueprint and fully manage them, including reading, updating, and deleting, without a signed-in user.
- ID: 4c390976-b2b7-42e0-9187-c6be3bead001
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)


## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentity` | v1.0, beta | Application | Application |  |  |
| PATCH | `/servicePrincipals/{id}/microsoft.graph.agentIdentity` | v1.0, beta | Application | Application |  |  |
| DELETE | `/servicePrincipals/{id}/microsoft.graph.agentIdentity` | v1.0, beta | Application | Application |  |  |
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentity/memberOf` | v1.0, beta | Application | Application |  |  |
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentity/ownedObjects` | v1.0, beta | Application | Application |  |  |
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentity/owners` | v1.0, beta | Application | Application |  |  |
| DELETE | `/servicePrincipals/{id}/microsoft.graph.agentIdentity/owners/{id}/$ref` | v1.0, beta | Application | Application |  |  |
| POST | `/servicePrincipals/{id}/microsoft.graph.agentIdentity/owners/$ref` | v1.0, beta | Application | Application |  |  |
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentity/transitiveMemberOf` | v1.0, beta | Application | Application |  |  |
| POST | `/servicePrincipals/microsoft.graph.agentIdentity` | v1.0, beta | Application |  | AgentIdentity.Create.All (Application) |  |

## Data it exposes

- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
