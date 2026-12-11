# TrustFrameworkKeySet.ReadWrite.All

> Allows the app to read and write trust framework key set properties on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TrustFrameworkKeySet.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write trust framework key sets
- Description: Allows the app to read and write trust framework key set properties without a signed-in user.
- ID: 4a771c9a-1cf2-4609-b88e-3d3e02d539cd
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write trust framework key sets
- Description: Allows the app to read and write trust framework key set properties on behalf of the signed-in user.
- ID: 39244520-1e7d-4b4a-aee0-57c65826e427
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (15)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/trustFramework/keySets` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTrustFrameworkKeySet |
| POST | `/trustFramework/keySets` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaTrustFrameworkKeySet |
| PATCH | `/trustframework/keysets/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaTrustFrameworkKeySet |
| GET | `/trustFramework/keySets/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTrustFrameworkKeySet |
| PUT | `/trustFramework/keySets/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/trustFramework/keySets/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaTrustFrameworkKeySet |
| POST | `/trustFramework/keySets/{id}/generateKey` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaTrustFrameworkKeySetKey |
| GET | `/trustFramework/keySets/{id}/getActiveKey` | beta | Application, Delegated |  | TrustFrameworkKeySet.Read.All (Application) | Get-MgBetaTrustFrameworkKeySetActiveKey |
| PUT | `/trustframework/keysets/{id}/keys_v2/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/trustframework/keysets/{id}/keys_v2/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/trustFramework/keySets/{id}/keys_v2/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTrustFrameworkKeySetKeyV2 |
| PATCH | `/trustFramework/keySets/{id}/keys_v2/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/trustFramework/keySets/{id}/uploadCertificate` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaUploadTrustFrameworkKeySetCertificate |
| POST | `/trustFramework/keySets/{id}/uploadPkcs12` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaUploadTrustFrameworkKeySetPkcs12 |
| POST | `/trustFramework/keySets/{id}/uploadSecret` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaUploadTrustFrameworkKeySetSecret |

## Data it exposes

- [trustFrameworkKey](https://learn.microsoft.com/graph/api/resources/trustframeworkkey?view=graph-rest-1.0)
- [trustFrameworkKeySet](https://learn.microsoft.com/graph/api/resources/trustframeworkkeyset?view=graph-rest-1.0)
