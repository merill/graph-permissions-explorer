# SecurityIdentitiesAutoConfig.Read.All

> Allows the app to read the sensors window auditing configuration of the signed in user

Source: https://graphpermissions.merill.net/permission/SecurityIdentitiesAutoConfig.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read sensors window auditing configuration
- Description: Allows the app to read sensors window auditing configuration without a signed-in user
- ID: 58971758-9844-4fe4-9fba-7e4ce7a659bf
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read sensors window auditing configuration
- Description: Allows the app to read the sensors window auditing configuration of the signed in user
- ID: 8ff90903-1ecb-4f3a-b8b2-42120374ecd6
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/identities/settings/autoAuditingConfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityIdentitySettingAutoAuditingConfiguration, Get-MgBetaSecurityIdentitySettingAutoAuditingConfiguration |

## Data it exposes

- [autoAuditingConfiguration](https://learn.microsoft.com/graph/api/resources/security-autoauditingconfiguration?view=graph-rest-1.0)
