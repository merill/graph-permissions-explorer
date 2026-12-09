# ResourcePolicyDefinition.ReadWrite.All

> Allows the app to read and write resource policy definitions, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ResourcePolicyDefinition.ReadWrite.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read and write all resource policy definitions
- Description: Allows the app to read and write all resource policy definitions, without a signed-in user.
- ID: 365dc158-5200-4b0e-9c5d-be9a2068cb4c
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write resource policy definitions
- Description: Allows the app to read and write resource policy definitions, on behalf of the signed-in user.
- ID: 18a6e3c6-487b-493d-8d75-eaaeb423148b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (18)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/resourcePolicy/builtInDefinitions` | beta | Application, Delegated |  | ResourcePolicyDefinition.Read.All (Application) |  |
| GET | `/admin/resourcePolicy/builtInDefinitions/{id}` | beta | Application, Delegated |  | ResourcePolicyDefinition.Read.All (Application) |  |
| GET | `/admin/resourcePolicy/builtInDefinitions/{id}/previousVersions` | beta | Application, Delegated |  | ResourcePolicyDefinition.Read.All (Application) |  |
| GET | `/admin/resourcePolicy/builtInDefinitions/{id}/previousVersions/{id}` | beta | Application, Delegated |  | ResourcePolicyDefinition.Read.All (Application) |  |
| GET | `/admin/resourcePolicy/definitions` | beta | Application, Delegated |  | ResourcePolicyDefinition.Read.All (Application) |  |
| POST | `/admin/resourcePolicy/definitions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/definitions/{id}` | beta | Application, Delegated |  | ResourcePolicyDefinition.Read.All (Application) |  |
| PATCH | `/admin/resourcePolicy/definitions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/admin/resourcePolicy/definitions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/definitions/{id}/previousVersions` | beta | Application, Delegated |  | ResourcePolicyDefinition.Read.All (Application) |  |
| GET | `/admin/resourcePolicy/definitions/{id}/previousVersions/{id}` | beta | Application, Delegated |  | ResourcePolicyDefinition.Read.All (Application) |  |
| DELETE | `/admin/resourcePolicy/definitions/{id}/previousVersions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/deletedItems/definitions` | beta | Application, Delegated |  | ResourcePolicyDefinition.Read.All (Application) |  |
| GET | `/admin/resourcePolicy/deletedItems/definitions/{id}` | beta | Application, Delegated |  | ResourcePolicyDefinition.Read.All (Application) |  |
| DELETE | `/admin/resourcePolicy/deletedItems/definitions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/deletedItems/definitions/{id}/previousVersions` | beta | Application, Delegated |  | ResourcePolicyDefinition.Read.All (Application) |  |
| GET | `/admin/resourcePolicy/deletedItems/definitions/{id}/previousVersions/{id}` | beta | Application, Delegated |  | ResourcePolicyDefinition.Read.All (Application) |  |
| POST | `/admin/resourcePolicy/deletedItems/definitions/{id}/restore` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [resourcePolicyAssignment](https://learn.microsoft.com/graph/api/resources/resourcepolicyassignment?view=graph-rest-1.0)
- [resourcePolicyDefinition](https://learn.microsoft.com/graph/api/resources/resourcepolicydefinition?view=graph-rest-1.0)
- [resourcePolicyDefinitionVersion](https://learn.microsoft.com/graph/api/resources/resourcepolicydefinitionversion?view=graph-rest-1.0)
- [resourcePolicyDeletableRoot](https://learn.microsoft.com/graph/api/resources/resourcepolicydeletableroot?view=graph-rest-1.0)
- [resourcePolicyRule](https://learn.microsoft.com/graph/api/resources/resourcepolicyrule?view=graph-rest-1.0)
