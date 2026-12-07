# TeamsPolicyUserAssign.ReadWrite.All

> Allow the app to read or write/update the policy assignment and unassigment for Teams users for all policy type categories.

Source: https://graphpermissions.merill.net/permission/TeamsPolicyUserAssign.ReadWrite.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read and Write Teams policy user assignment and unassigment for all policy types.
- Description: Allow the app to read or write/update the policy assignment and unassigment for Teams users for all policy type categories.
- ID: 1801e8f4-cf09-4c4e-a1b5-036dfcca6c90
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and Write Teams policy user assignment and unassigment for all policy types.
- Description: Allow the app to read or write/update the policy assignment and unassigment for Teams users for all policy type categories.
- ID: 6997c35c-a586-440c-8a0b-4ffe5d118dc0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/teams/policy/getPolicyId` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/teams/policy/getPolicyId(type='{id}',name='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/admin/teams/policy/userAssignments/assign` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/admin/teams/policy/userAssignments/unassign` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [policyIdentifierDetail](https://learn.microsoft.com/graph/api/resources/teamsadministration-policyidentifierdetail?view=graph-rest-1.0)
- [teamsPolicyUserAssignment](https://learn.microsoft.com/graph/api/resources/teamsadministration-teamspolicyuserassignment?view=graph-rest-1.0)
