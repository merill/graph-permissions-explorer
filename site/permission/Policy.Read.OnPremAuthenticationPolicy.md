# Policy.Read.OnPremAuthenticationPolicy

> 

Source: https://graphpermissions.merill.net/permission/Policy.Read.OnPremAuthenticationPolicy.html
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/policies/onPremAuthenticationPolicies` | beta | Delegated | Delegated |  | Get-MgBetaPolicyOnPremAuthenticationPolicy |
| GET | `/policies/onPremAuthenticationPolicies/{id}` | beta | Delegated | Delegated |  | Get-MgBetaPolicyOnPremAuthenticationPolicy |
| GET | `/policies/onPremAuthenticationPolicies/{id}/appliesTo` | beta | Delegated | Delegated |  | Get-MgBetaPolicyOnPremAuthenticationPolicyApplyTo |

## Data it exposes

- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [onPremAuthenticationPolicy](https://learn.microsoft.com/graph/api/resources/onpremauthenticationpolicy?view=graph-rest-1.0)
