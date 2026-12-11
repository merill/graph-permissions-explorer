# BitlockerKey.ReadBasic.All

> Allows the app to read basic BitLocker key properties on behalf of the signed-in user, for their owned devices. Does not allow read of the recovery key itself.

Source: https://graphpermissions.merill.net/permission/BitlockerKey.ReadBasic.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read all BitLocker keys basic information
- Description: Allows an app to read basic BitLocker key properties for all devices, without a signed-in user. Does not allow read of the recovery key.
- ID: f690d423-6b29-4d04-98c6-694c42282419
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read BitLocker keys basic information
- Description: Allows the app to read basic BitLocker key properties on behalf of the signed-in user, for their owned devices. Does not allow read of the recovery key itself.
- ID: 5a107bfc-4f00-4e1a-b67e-66451267bc68
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/informationProtection/bitlocker/recoveryKeys` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgInformationProtectionBitlockerRecoveryKey, Get-MgBetaInformationProtectionBitlockerRecoveryKey |
| GET | `/informationProtection/bitlocker/recoveryKeys/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgInformationProtectionBitlockerRecoveryKey, Get-MgBetaInformationProtectionBitlockerRecoveryKey |

## Data it exposes

- [bitlockerRecoveryKey](https://learn.microsoft.com/graph/api/resources/bitlockerrecoverykey?view=graph-rest-1.0)
