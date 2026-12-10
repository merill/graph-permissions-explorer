# WorkforceIntegration.ReadWrite.All

> Allows the app to manage workforce integrations, to synchronize data from Microsoft Teams Shifts, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/WorkforceIntegration.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write workforce integrations
- Description: Allows the app to manage workforce integrations to synchronize data from Microsoft Teams Shifts, without a signed-in user.
- ID: 202bf709-e8e6-478e-bcfd-5d63c50b68e3
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write workforce integrations
- Description: Allows the app to manage workforce integrations, to synchronize data from Microsoft Teams Shifts, on behalf of the signed-in user.
- ID: 08c4b377-0d23-4a8b-be2a-23c1c1d88545
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teamwork/workforceIntegrations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamworkWorkforceIntegration, Get-MgBetaTeamworkWorkforceIntegration |
| POST | `/teamwork/workforceIntegrations` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgTeamworkWorkforceIntegration, New-MgBetaTeamworkWorkforceIntegration |
| GET | `/teamwork/workforceIntegrations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamworkWorkforceIntegration, Get-MgBetaTeamworkWorkforceIntegration |
| PATCH | `/teamwork/workforceIntegrations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgTeamworkWorkforceIntegration, Update-MgBetaTeamworkWorkforceIntegration |
| DELETE | `/teamwork/workforceIntegrations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgTeamworkWorkforceIntegration, Remove-MgBetaTeamworkWorkforceIntegration |

## Data it exposes

- [workforceIntegration](https://learn.microsoft.com/graph/api/resources/workforceintegration?view=graph-rest-1.0)
- [workforceIntegrationEncryption](https://learn.microsoft.com/graph/api/resources/workforceintegrationencryption?view=graph-rest-1.0)
