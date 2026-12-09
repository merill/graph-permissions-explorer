# BitlockerKey.Read.All

> Allows the app to read BitLocker keys on behalf of the signed-in user, for their owned devices. Allows read of the recovery key.

Source: https://graphpermissions.merill.net/permission/BitlockerKey.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all BitLocker keys
- Description: Allows an app to read BitLocker keys for all devices, without a signed-in user. Allows read of the recovery key.
- ID: 57f1cf28-c0c4-4ec3-9a30-19a2eaaf2f6e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read BitLocker keys
- Description: Allows the app to read BitLocker keys on behalf of the signed-in user, for their owned devices. Allows read of the recovery key.
- ID: b27a61ec-b99c-4d6a-b126-c4375d08ae30
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/informationProtection/bitlocker/recoveryKeys` | v1.0, beta | Application, Delegated |  | BitlockerKey.ReadBasic.All (Application) | Get-MgInformationProtectionBitlockerRecoveryKey, Get-MgBetaInformationProtectionBitlockerRecoveryKey |
| GET | `/informationProtection/bitlocker/recoveryKeys/{id}` | v1.0, beta | Application, Delegated |  | BitlockerKey.ReadBasic.All (Application) | Get-MgInformationProtectionBitlockerRecoveryKey, Get-MgBetaInformationProtectionBitlockerRecoveryKey |

## Data it exposes

- [bitlockerRecoveryKey](https://learn.microsoft.com/graph/api/resources/bitlockerrecoverykey?view=graph-rest-1.0)
