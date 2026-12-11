# ResourcePolicyAssignment.ReadWrite.All

> Allows the app to read and write resource policy assignments, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ResourcePolicyAssignment.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write all resource policy assignments
- Description: Allows the app to read and write all resource policy assignments, without a signed-in user.
- ID: 4ebf7277-a0b3-4fb6-866e-9ade27c776c7
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write resource policy assignments
- Description: Allows the app to read and write resource policy assignments, on behalf of the signed-in user.
- ID: 52539709-8326-4b50-8ed5-aa675504e94d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (17)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/resourcePolicy/assignments` | beta | Application, Delegated |  | ResourcePolicyAssignment.Read.All (Application) |  |
| POST | `/admin/resourcePolicy/assignments` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/assignments(uniqueName={id})` | beta | Application, Delegated |  | ResourcePolicyAssignment.Read.All (Application) |  |
| PATCH | `/admin/resourcePolicy/assignments(uniqueName={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/admin/resourcePolicy/assignments(uniqueName={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/assignments/{id}` | beta | Application, Delegated |  | ResourcePolicyAssignment.Read.All (Application) |  |
| PATCH | `/admin/resourcePolicy/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/admin/resourcePolicy/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/deletedItems/assignments` | beta | Application, Delegated |  | ResourcePolicyAssignment.Read.All (Application) |  |
| GET | `/admin/resourcePolicy/deletedItems/assignments(uniqueName={id})` | beta | Application, Delegated |  | ResourcePolicyAssignment.Read.All (Application) |  |
| PATCH | `/admin/resourcePolicy/deletedItems/assignments(uniqueName={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/admin/resourcePolicy/deletedItems/assignments(uniqueName={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/admin/resourcePolicy/deletedItems/assignments(uniqueName={id})/restore` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/deletedItems/assignments/{id}` | beta | Application, Delegated |  | ResourcePolicyAssignment.Read.All (Application) |  |
| PATCH | `/admin/resourcePolicy/deletedItems/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/admin/resourcePolicy/deletedItems/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/admin/resourcePolicy/deletedItems/assignments/{id}/restore` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [assignedPolicyReference](https://learn.microsoft.com/graph/api/resources/assignedpolicyreference?view=graph-rest-1.0)
- [enums](https://learn.microsoft.com/graph/api/resources/enums?view=graph-rest-1.0)
- [json](https://learn.microsoft.com/graph/api/resources/json?view=graph-rest-1.0)
- [policyDefinitionReference](https://learn.microsoft.com/graph/api/resources/policydefinitionreference?view=graph-rest-1.0)
- [resourcePolicyAssignment](https://learn.microsoft.com/graph/api/resources/resourcepolicyassignment?view=graph-rest-1.0)
- [resourcePolicyDefinition](https://learn.microsoft.com/graph/api/resources/resourcepolicydefinition?view=graph-rest-1.0)
- [resourcePolicyDeletableRoot](https://learn.microsoft.com/graph/api/resources/resourcepolicydeletableroot?view=graph-rest-1.0)
