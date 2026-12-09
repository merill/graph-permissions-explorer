# Policy.ReadWrite.OnPremAuthenticationPolicy

> 

Source: https://graphpermissions.merill.net/permission/Policy.ReadWrite.OnPremAuthenticationPolicy.html
Data checked: 2026-12-09

## Permission types


### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/policies/onPremAuthenticationPolicies` | beta | Delegated | Delegated |  | Get-MgBetaPolicyOnPremAuthenticationPolicy |
| POST | `/policies/onPremAuthenticationPolicies` | beta | Delegated | Delegated |  | New-MgBetaPolicyOnPremAuthenticationPolicy |
| GET | `/policies/onPremAuthenticationPolicies/{id}` | beta | Delegated | Delegated |  | Get-MgBetaPolicyOnPremAuthenticationPolicy |
| PATCH | `/policies/onPremAuthenticationPolicies/{id}` | beta | Delegated | Delegated |  | Update-MgBetaPolicyOnPremAuthenticationPolicy |
| DELETE | `/policies/onPremAuthenticationPolicies/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaPolicyOnPremAuthenticationPolicy |
| DELETE | `/policies/onPremAuthenticationPolicies/{id}/appliesTo/{id}/$ref` | beta | Delegated | Delegated |  |  |
| POST | `/policies/onPremAuthenticationPolicies/{id}/appliesTo/$ref` | beta | Delegated | Delegated |  |  |

## Data it exposes

- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [onPremAuthenticationPolicy](https://learn.microsoft.com/graph/api/resources/onpremauthenticationpolicy?view=graph-rest-1.0)
- [policyBase](https://learn.microsoft.com/graph/api/resources/policybase?view=graph-rest-1.0)
- [stsPolicy](https://learn.microsoft.com/graph/api/resources/stspolicy?view=graph-rest-1.0)
