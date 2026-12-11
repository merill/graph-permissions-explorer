# Policy.ReadWrite.B2BManagementPolicy

> Allows the app to read and write your organization's B2BManagement policies on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Policy.ReadWrite.B2BManagementPolicy.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write your organization's B2BManagement policies
- Description: Allows the app to read and write all your organization's B2BManagement policies without a signed in user.
- ID: 886bd2d9-5b8b-4b49-adea-ca75fb50d9ef
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write your organization's B2BManagement policies
- Description: Allows the app to read and write your organization's B2BManagement policies on behalf of the signed-in user.
- ID: 723c4a0c-85b0-4a02-bb2a-c9eb07959de9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/policies/b2bManagementPolicies` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaPolicyB2BManagementPolicy |
| POST | `/policies/b2bManagementPolicies` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaPolicyB2BManagementPolicy |
| GET | `/policies/b2bManagementPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaPolicyB2BManagementPolicy |
| PATCH | `/policies/b2bManagementPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaPolicyB2BManagementPolicy |
| DELETE | `/policies/b2bManagementPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaPolicyB2BManagementPolicy |

## Data it exposes

- [b2bManagementPolicy](https://learn.microsoft.com/graph/api/resources/b2bmanagementpolicy?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [policyBase](https://learn.microsoft.com/graph/api/resources/policybase?view=graph-rest-1.0)
- [stsPolicy](https://learn.microsoft.com/graph/api/resources/stspolicy?view=graph-rest-1.0)
