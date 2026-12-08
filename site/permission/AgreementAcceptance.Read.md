# AgreementAcceptance.Read

> Allows the app to read terms of use acceptance statuses on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgreementAcceptance.Read.html
Data checked: 2026-12-08

## Permission types


### Delegated

- Display name: Read user terms of use acceptance statuses
- Description: Allows the app to read terms of use acceptance statuses on behalf of the signed-in user.
- ID: 0b7643bb-5336-476f-80b5-18fbfbc91806
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/termsOfUse/agreements/{id}/acceptances` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/agreementAcceptances` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAgreementAcceptance, Get-MgBetaUserAgreementAcceptance |
| GET | `/users/{id}/agreementAcceptances` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAgreementAcceptance, Get-MgBetaUserAgreementAcceptance |

## Data it exposes

- [agreementAcceptance](https://learn.microsoft.com/graph/api/resources/agreementacceptance?view=graph-rest-1.0)
