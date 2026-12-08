# ResourcePolicyDefinition.Read.All

> Allows the app to read resource policy definitions, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ResourcePolicyDefinition.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read all resource policy definitions
- Description: Allows the app to read all resource policy definitions, without a signed-in user.
- ID: 1de97903-f478-4d01-9cc2-b70fb1236a80
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read resource policy definitions
- Description: Allows the app to read resource policy definitions, on behalf of the signed-in user.
- ID: 79f3c575-c4ca-426f-ab61-1ff946f0806b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (12)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/resourcePolicy/builtInDefinitions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/builtInDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/builtInDefinitions/{id}/previousVersions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/builtInDefinitions/{id}/previousVersions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/definitions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/definitions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/definitions/{id}/previousVersions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/definitions/{id}/previousVersions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/deletedItems/definitions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/deletedItems/definitions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/deletedItems/definitions/{id}/previousVersions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/deletedItems/definitions/{id}/previousVersions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [resourcePolicyDefinition](https://learn.microsoft.com/graph/api/resources/resourcepolicydefinition?view=graph-rest-1.0)
- [resourcePolicyDefinitionVersion](https://learn.microsoft.com/graph/api/resources/resourcepolicydefinitionversion?view=graph-rest-1.0)
