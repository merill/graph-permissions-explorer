# Policy.ReadWrite.FedTokenValidation

> Allows the application to read and update the organization's federated token validation policy on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Policy.ReadWrite.FedTokenValidation.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write your organization's federated token validation policy
- Description: Allows the application to read and update the organization's federated token validation policy without a signed-in user.
- ID: 90bbca0b-227c-4cdc-8083-1c6cfb95bac6
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write your organization's federated token validation policy
- Description: Allows the application to read and update the organization's federated token validation policy on behalf of the signed-in user.
- ID: be1be369-4540-4ac9-8928-79de99f70d8f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/policies/federatedtokenvalidationpolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPolicyFederatedTokenValidationPolicy, Update-MgBetaPolicyFederatedTokenValidationPolicy |
| GET | `/policies/federatedTokenValidationPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyFederatedTokenValidationPolicy, Get-MgBetaPolicyFederatedTokenValidationPolicy |
| PUT | `/policies/federatedTokenValidationPolicy` | v1.0 | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [federatedTokenValidationPolicy](https://learn.microsoft.com/graph/api/resources/federatedtokenvalidationpolicy?view=graph-rest-1.0)
- [validatingDomains](https://learn.microsoft.com/graph/api/resources/validatingdomains?view=graph-rest-1.0)
