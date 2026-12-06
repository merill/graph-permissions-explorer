# Policy.ReadWrite.TrustFramework

> Allows the app to read and write your organization's trust framework policies on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Policy.ReadWrite.TrustFramework.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read and write your organization's trust framework policies
- Description: Allows the app to read and write your organization's trust framework policies without a signed in user.
- ID: 79a677f7-b79d-40d0-a36a-3e6f8688dd7a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write your organization's trust framework policies
- Description: Allows the app to read and write your organization's trust framework policies on behalf of the signed-in user.
- ID: cefba324-1a70-4a6e-9c1d-fd670b7ae392
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/trustFramework/policies` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaTrustFrameworkPolicy |
| GET | `/trustFramework/policies/` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTrustFrameworkPolicy |
| GET | `/trustframework/policies/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTrustFrameworkPolicy |
| PUT | `/trustframework/policies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/trustFramework/policies/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaTrustFrameworkPolicy |
| GET | `/trustFramework/policies/{id}/$value` | beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgBetaTrustFrameworkPolicyContent |
| PUT | `/trustFramework/policies/{id}/$value` | beta | Application, Delegated | Application, Delegated |  | Set-MgBetaTrustFrameworkPolicyContent |

## Data it exposes

- [trustFrameworkPolicy](https://learn.microsoft.com/graph/api/resources/trustframeworkpolicy?view=graph-rest-1.0)
