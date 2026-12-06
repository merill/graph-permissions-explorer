# AgreementAcceptance.Read.All

> Allows the app to read terms of use acceptance statuses on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgreementAcceptance.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read all terms of use acceptance statuses
- Description: Allows the app to read terms of use acceptance statuses, without a signed in user.
- ID: d8e4ec18-f6c0-4620-8122-c8b1f2bf400e
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read terms of use acceptance statuses that user can access
- Description: Allows the app to read terms of use acceptance statuses on behalf of the signed-in user.
- ID: a66a5341-e66e-4897-9d52-c2df58c2bfb9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/termsOfUse/agreements/{id}/acceptances` | v1.0, beta | Delegated |  | AgreementAcceptance.Read (Delegated) |  |
| GET | `/me/agreementAcceptances` | v1.0, beta | Delegated |  | AgreementAcceptance.Read (Delegated) | Get-MgUserAgreementAcceptance, Get-MgBetaUserAgreementAcceptance |
| GET | `/users/{id}/agreementAcceptances` | v1.0, beta | Delegated |  | AgreementAcceptance.Read (Delegated) | Get-MgUserAgreementAcceptance, Get-MgBetaUserAgreementAcceptance |

## Data it exposes

- [agreementAcceptance](https://learn.microsoft.com/graph/api/resources/agreementacceptance?view=graph-rest-1.0)
