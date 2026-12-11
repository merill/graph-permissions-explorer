# Agreement.ReadWrite.All

> Allows the app to read and write terms of use agreements on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Agreement.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write all terms of use agreements
- Description: Allows the app to read and write terms of use agreements, without a signed in user.
- ID: c9090d00-6101-42f0-a729-c41074260d47
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read and write all terms of use agreements
- Description: Allows the app to read and write terms of use agreements on behalf of the signed-in user.
- ID: ef4b5d93-3104-4664-9053-a5c49ab44218
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/agreements/{id}/file` | v1.0, beta | Delegated |  | Agreement.Read.All (Delegated) | Get-MgAgreementFile, Get-MgBetaAgreementFile |
| GET | `/agreements/{id}/file/localizations` | v1.0, beta | Delegated |  | Agreement.Read.All (Delegated) | Get-MgAgreementFileLocalization, Get-MgBetaAgreementFileLocalization |
| POST | `/agreements/{id}/files` | v1.0, beta | Delegated | Delegated |  | New-MgAgreementFile, New-MgBetaAgreementFile |
| POST | `/identityGovernance/termsOfUse/agreements` | v1.0, beta | Delegated | Delegated |  | New-MgIdentityGovernanceTermsOfUseAgreement, New-MgBetaIdentityGovernanceTermsOfUseAgreement |
| PATCH | `/identityGovernance/termsOfUse/agreements/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgIdentityGovernanceTermsOfUseAgreement, Update-MgBetaIdentityGovernanceTermsOfUseAgreement |
| DELETE | `/identityGovernance/termsOfUse/agreements/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgIdentityGovernanceTermsOfUseAgreement, Remove-MgBetaIdentityGovernanceTermsOfUseAgreement |

## Data it exposes

- [agreement](https://learn.microsoft.com/graph/api/resources/agreement?view=graph-rest-1.0)
- [agreementFile](https://learn.microsoft.com/graph/api/resources/agreementfile?view=graph-rest-1.0)
- [agreementFileData](https://learn.microsoft.com/graph/api/resources/agreementfiledata?view=graph-rest-1.0)
- [agreementFileLocalization](https://learn.microsoft.com/graph/api/resources/agreementfilelocalization?view=graph-rest-1.0)
