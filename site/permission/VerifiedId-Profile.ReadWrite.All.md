# VerifiedId-Profile.ReadWrite.All

> This role can read and write Verified Id profiles in a tenant.

Source: https://graphpermissions.merill.net/permission/VerifiedId-Profile.ReadWrite.All.html
Data checked: 2026-12-08

## Permission types


### Delegated

- Display name: Read and write Verified Id profiles
- Description: This role can read and write Verified Id profiles in a tenant.
- ID: e4a9cb5e-4767-48f8-9029-decf26a54456
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identity/verifiedId/profiles` | v1.0, beta | Delegated | Delegated |  | Get-MgIdentityVerifiedIdProfile, Get-MgBetaIdentityVerifiedIdProfile |
| POST | `/identity/verifiedId/profiles` | v1.0, beta | Delegated | Delegated |  | New-MgIdentityVerifiedIdProfile, New-MgBetaIdentityVerifiedIdProfile |
| PATCH | `/identity/verifiedId/profiles` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/identity/verifiedId/profiles` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/identity/verifiedId/profiles/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgIdentityVerifiedIdProfile, Get-MgBetaIdentityVerifiedIdProfile |
| POST | `/identity/verifiedId/profiles/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/identity/verifiedId/profiles/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgIdentityVerifiedIdProfile, Update-MgBetaIdentityVerifiedIdProfile |
| DELETE | `/identity/verifiedId/profiles/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgIdentityVerifiedIdProfile, Remove-MgBetaIdentityVerifiedIdProfile |

## Data it exposes

- [faceCheckConfiguration](https://learn.microsoft.com/graph/api/resources/facecheckconfiguration?view=graph-rest-1.0)
- [mobileDriversLicenseConfiguration](https://learn.microsoft.com/graph/api/resources/mobiledriverslicenseconfiguration?view=graph-rest-1.0)
- [verifiedIdProfile](https://learn.microsoft.com/graph/api/resources/verifiedidprofile?view=graph-rest-1.0)
- [verifiedIdProfileConfiguration](https://learn.microsoft.com/graph/api/resources/verifiedidprofileconfiguration?view=graph-rest-1.0)
- [verifiedIdSelfServiceIssuance](https://learn.microsoft.com/graph/api/resources/verifiedidselfserviceissuance?view=graph-rest-1.0)
- [verifiedIdUsageConfiguration](https://learn.microsoft.com/graph/api/resources/verifiedidusageconfiguration?view=graph-rest-1.0)
