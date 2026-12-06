# LicenseAssignment.Read.All

> Allows an app to read license assignments for users and groups, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/LicenseAssignment.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read all license assignments.
- Description: Allows an app to read license assignments for users and groups, without a signed-in user.
- ID: e2f98668-2877-4f38-a2f4-8202e0717aa1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all license assignments.
- Description: Allows an app to read license assignments for users and groups, on behalf of the signed-in user.
- ID: f395577a-0960-456b-979f-7228de0c5996
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/licenseDetails` | v1.0, beta | Delegated | Delegated |  | Get-MgUserLicenseDetail, Get-MgBetaUserLicenseDetail |
| GET | `/subscribedSkus` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSubscribedSku, Get-MgBetaSubscribedSku |
| GET | `/subscribedSkus/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSubscribedSku, Get-MgBetaSubscribedSku |
| GET | `/users/{id}/licenseDetails` | v1.0, beta | Delegated | Delegated |  | Get-MgUserLicenseDetail, Get-MgBetaUserLicenseDetail |

## Data it exposes

- [licenseDetails](https://learn.microsoft.com/graph/api/resources/licensedetails?view=graph-rest-1.0)
- [subscribedSku](https://learn.microsoft.com/graph/api/resources/subscribedsku?view=graph-rest-1.0)
