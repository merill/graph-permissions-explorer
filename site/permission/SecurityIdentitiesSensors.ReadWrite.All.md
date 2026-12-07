# SecurityIdentitiesSensors.ReadWrite.All

> Allows the app to read and write identity security sensors on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/SecurityIdentitiesSensors.ReadWrite.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read and write all identity security sensors
- Description: Allows the app to read and write identity security sensors without a signed-in user.
- ID: d4dcee6d-0774-412a-b06c-aeabbd99e816
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write identity security sensors
- Description: Allows the app to read and write identity security sensors on behalf of the signed-in user.
- ID: 087c3ad9-c2ca-4b82-9885-d5e25ce9e183
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/identities/sensorCandidateActivationConfiguration` | v1.0, beta | Application, Delegated |  | SecurityIdentitiesSensors.Read.All (Application) | Get-MgSecurityIdentitySensorCandidateActivationConfiguration, Get-MgBetaSecurityIdentitySensorCandidateActivationConfiguration |
| POST | `/security/identities/sensorCandidateActivationConfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/security/identities/sensorCandidateActivationConfigurations` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/identities/sensorCandidates` | v1.0, beta | Application, Delegated |  | SecurityIdentitiesSensors.Read.All (Application) | Get-MgSecurityIdentitySensorCandidate, Get-MgBetaSecurityIdentitySensorCandidate |
| POST | `/security/identities/sensorCandidates/activate` | v1.0, beta | Application, Delegated | Application, Delegated |  | Initialize-MgSecurityIdentitySensorCandidate, Initialize-MgBetaSecurityIdentitySensorCandidate |
| PATCH | `/security/identities/sensors/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSecurityIdentitySensor, Update-MgBetaSecurityIdentitySensor |
| DELETE | `/security/identities/sensors/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSecurityIdentitySensor, Remove-MgBetaSecurityIdentitySensor |
| GET | `/security/identities/sensors/getDeploymentAccessKey` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityIdentitySensorDeploymentAccessKey, Get-MgBetaSecurityIdentitySensorDeploymentAccessKey |
| POST | `/security/identities/sensors/regenerateDeploymentAccessKey` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSecurityIdentitySensorDeploymentAccessKey, New-MgBetaSecurityIdentitySensorDeploymentAccessKey |

## Data it exposes

- [deploymentAccessKeyType](https://learn.microsoft.com/graph/api/resources/security-deploymentaccesskeytype?view=graph-rest-1.0)
- [sensor](https://learn.microsoft.com/graph/api/resources/security-sensor?view=graph-rest-1.0)
- [sensorCandidate](https://learn.microsoft.com/graph/api/resources/security-sensorcandidate?view=graph-rest-1.0)
- [sensorCandidateActivationConfiguration](https://learn.microsoft.com/graph/api/resources/security-sensorcandidateactivationconfiguration?view=graph-rest-1.0)
- [sensorSettings](https://learn.microsoft.com/graph/api/resources/security-sensorsettings?view=graph-rest-1.0)
