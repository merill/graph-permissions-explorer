# Policy.ReadWrite.SecurityDefaults

> Allows the app to read and write your organization's security defaults policy on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Policy.ReadWrite.SecurityDefaults.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write your organization's security defaults policy
- Description: Allows the app to read and write your organization's security defaults policy, without a signed-in user.
- ID: 1c6e93a6-28e2-4cbb-9f64-1a46a821124d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write your organization's security defaults policy
- Description: Allows the app to read and write your organization's security defaults policy on behalf of the signed-in user.
- ID: 0b2a744c-2abf-4f1e-ad7e-17a087e2be99
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identity/securitydefaults` | beta | Application, Delegated |  |  |  |
| GET | `/identity/securitydefaults/rules` | beta | Application, Delegated |  |  |  |
| GET | `/identity/securitydefaults/rules/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/policies/identitysecuritydefaultsenforcementpolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyIdentitySecurityDefaultEnforcementPolicy, Get-MgBetaPolicyIdentitySecurityDefaultEnforcementPolicy |
| PATCH | `/policies/identitysecuritydefaultsenforcementpolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPolicyIdentitySecurityDefaultEnforcementPolicy, Update-MgBetaPolicyIdentitySecurityDefaultEnforcementPolicy |
