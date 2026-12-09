# Agreement.Read.All

> Allows the app to read terms of use agreements on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Agreement.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all terms of use agreements
- Description: Allows the app to read terms of use agreements, without a signed in user.
- ID: 2f3e6f8c-093b-4c57-a58b-ba5ce494a169
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read all terms of use agreements
- Description: Allows the app to read terms of use agreements on behalf of the signed-in user.
- ID: af2819c9-df71-4dd3-ade7-4d7c9dc653b7
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/agreements/{id}?$expand=files` | v1.0, beta | Delegated | Delegated |  | Get-MgAgreement, Get-MgBetaAgreement |
| GET | `/agreements/{id}/file` | v1.0, beta | Delegated | Delegated |  | Get-MgAgreementFile, Get-MgBetaAgreementFile |
| GET | `/agreements/{id}/file/localizations` | v1.0, beta | Delegated | Delegated |  | Get-MgAgreementFileLocalization, Get-MgBetaAgreementFileLocalization |
| GET | `/identityGovernance/termsOfUse/agreements` | v1.0, beta | Delegated | Delegated |  | Get-MgIdentityGovernanceTermsOfUseAgreement, Get-MgBetaIdentityGovernanceTermsOfUseAgreement |
| GET | `/identityGovernance/termsOfUse/agreements/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgIdentityGovernanceTermsOfUseAgreement, Get-MgBetaIdentityGovernanceTermsOfUseAgreement |

## Data it exposes

- [agreement](https://learn.microsoft.com/graph/api/resources/agreement?view=graph-rest-1.0)
- [agreementFile](https://learn.microsoft.com/graph/api/resources/agreementfile?view=graph-rest-1.0)
- [agreementFileLocalization](https://learn.microsoft.com/graph/api/resources/agreementfilelocalization?view=graph-rest-1.0)
