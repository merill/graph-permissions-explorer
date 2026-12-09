# Policy.Read.B2BManagementPolicy

> Allows the app to read your organization's B2BManagement policies on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Policy.Read.B2BManagementPolicy.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read your organization's B2BManagement policies
- Description: Allows the app to read all your organization's B2BManagement policies without a signed in user.
- ID: 227900ff-df89-40f8-90e2-8157cf6995d5
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read your organization's B2BManagement policies
- Description: Allows the app to read your organization's B2BManagement policies on behalf of the signed-in user.
- ID: 4b293250-121d-4cb4-acc7-5280438c18a6
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/policies/b2bManagementPolicies` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaPolicyB2BManagementPolicy |
| GET | `/policies/b2bManagementPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaPolicyB2BManagementPolicy |
| GET | `/serviceprincipals/{id}/b2bmanagementpolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/serviceprincipals/{id}/b2bmanagementpolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [b2bManagementPolicy](https://learn.microsoft.com/graph/api/resources/b2bmanagementpolicy?view=graph-rest-1.0)
