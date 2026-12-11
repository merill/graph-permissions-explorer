# WorkforceIntegration.Read.All

> Allows the app to read workforce integrations, to synchronize data from Microsoft Teams Shifts, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/WorkforceIntegration.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read workforce integrations
- Description: Allows the app to read workforce integrations without a signed-in user.
- ID: f10b94b9-37d1-4c88-8b7e-bf75a1152d39
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read workforce integrations
- Description: Allows the app to read workforce integrations, to synchronize data from Microsoft Teams Shifts, on behalf of the signed-in user.
- ID: f1ccd5a7-6383-466a-8db8-1a656f7d06fa
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teamwork/workforceIntegrations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamworkWorkforceIntegration, Get-MgBetaTeamworkWorkforceIntegration |
| GET | `/teamwork/workforceIntegrations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamworkWorkforceIntegration, Get-MgBetaTeamworkWorkforceIntegration |

## Data it exposes

- [workforceIntegration](https://learn.microsoft.com/graph/api/resources/workforceintegration?view=graph-rest-1.0)
