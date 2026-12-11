# SecurityIdentitiesSensors.Read.All

> Allows the app to read all the identity security sensors of signed user

Source: https://graphpermissions.merill.net/permission/SecurityIdentitiesSensors.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read all identity security sensors
- Description: Allows the app to read all the identity security sensors without a signed-in user.
- ID: 5f0ffea2-f474-4cf2-9834-61cda2bcea5c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read identity security sensors
- Description: Allows the app to read all the identity security sensors of signed user
- ID: 2c221239-7c5c-4b30-9355-d84663bfcd96
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/identities/sensorCandidateActivationConfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityIdentitySensorCandidateActivationConfiguration, Get-MgBetaSecurityIdentitySensorCandidateActivationConfiguration |
| GET | `/security/identities/sensorCandidates` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityIdentitySensorCandidate, Get-MgBetaSecurityIdentitySensorCandidate |
| GET | `/security/identities/sensors` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityIdentitySensor, Get-MgBetaSecurityIdentitySensor |
| GET | `/security/identities/sensors/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityIdentitySensor, Get-MgBetaSecurityIdentitySensor |
| GET | `/security/identities/sensors/getDeploymentPackageUri` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityIdentitySensorDeploymentPackageUri, Get-MgBetaSecurityIdentitySensorDeploymentPackageUri |

## Data it exposes

- [sensor](https://learn.microsoft.com/graph/api/resources/security-sensor?view=graph-rest-1.0)
- [sensorCandidate](https://learn.microsoft.com/graph/api/resources/security-sensorcandidate?view=graph-rest-1.0)
- [sensorCandidateActivationConfiguration](https://learn.microsoft.com/graph/api/resources/security-sensorcandidateactivationconfiguration?view=graph-rest-1.0)
- [sensorDeploymentPackage](https://learn.microsoft.com/graph/api/resources/security-sensordeploymentpackage?view=graph-rest-1.0)
