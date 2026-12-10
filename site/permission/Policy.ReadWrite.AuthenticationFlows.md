# Policy.ReadWrite.AuthenticationFlows

> Allows the app to read and write the authentication flow policies, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Policy.ReadWrite.AuthenticationFlows.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write authentication flow policies
- Description: Allows the app to read and write all authentication flow policies for the tenant, without a signed-in user.
- ID: 25f85f3c-f66c-4205-8cd5-de92dd7f0cec
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write authentication flow policies
- Description: Allows the app to read and write the authentication flow policies, on behalf of the signed-in user.
- ID: edb72de9-4252-4d03-a925-451deef99db7
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/policies/authenticationFlowsPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyAuthenticationFlowPolicy, Get-MgBetaPolicyAuthenticationFlowPolicy |
| PATCH | `/policies/authenticationFlowsPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPolicyAuthenticationFlowPolicy, Update-MgBetaPolicyAuthenticationFlowPolicy |

## Data it exposes

- [authenticationFlowsPolicy](https://learn.microsoft.com/graph/api/resources/authenticationflowspolicy?view=graph-rest-1.0)
- [selfServiceSignUpAuthenticationFlowConfiguration](https://learn.microsoft.com/graph/api/resources/selfservicesignupauthenticationflowconfiguration?view=graph-rest-1.0)
