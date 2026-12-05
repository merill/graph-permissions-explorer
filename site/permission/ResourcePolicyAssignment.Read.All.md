# ResourcePolicyAssignment.Read.All

> Allows the app to read resource policy assignments, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ResourcePolicyAssignment.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read all resource policy assignments
- Description: Allows the app to read all resource policy assignments, without a signed-in user.
- ID: 6ea4f0cd-532a-415b-b82f-9b9d84ca5cfd
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read resource policy assignments
- Description: Allows the app to read resource policy assignments, on behalf of the signed-in user.
- ID: 38e416e3-8cc7-4969-b90e-43d9b5dbac5c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/resourcePolicy/assignments` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/assignments(uniqueName={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/deletedItems/assignments` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/deletedItems/assignments(uniqueName={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/deletedItems/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [assignedPolicyReference](https://learn.microsoft.com/graph/api/resources/assignedpolicyreference?view=graph-rest-1.0)
- [policyDefinitionReference](https://learn.microsoft.com/graph/api/resources/policydefinitionreference?view=graph-rest-1.0)
- [resourcePolicyAssignment](https://learn.microsoft.com/graph/api/resources/resourcepolicyassignment?view=graph-rest-1.0)
- [resourcePolicyDefinition](https://learn.microsoft.com/graph/api/resources/resourcepolicydefinition?view=graph-rest-1.0)
