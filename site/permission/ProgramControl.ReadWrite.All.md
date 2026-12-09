# ProgramControl.ReadWrite.All

> Allows the app to read, update, delete and perform actions on programs and program controls that the signed-in user has access to in the organization.

Source: https://graphpermissions.merill.net/permission/ProgramControl.ReadWrite.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Manage all programs
- Description: Allows the app to read, update, delete and perform actions on programs and program controls in the organization, without a signed-in user.
- ID: 60a901ed-09f7-4aa5-a16e-7dd3d6f9de36
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Manage all programs that user can access
- Description: Allows the app to read, update, delete and perform actions on programs and program controls that the signed-in user has access to in the organization.
- ID: 50fd364f-9d93-4ae1-b170-300e87cccf84
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/programControls` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaProgramControl |
| POST | `/programControls` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaProgramControl |
| DELETE | `/programControls/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaProgramControl |
| GET | `/programControlTypes` | beta | Application, Delegated |  | ProgramControl.Read.All (Application) | Get-MgBetaProgramControlType |
| GET | `/programs` | beta | Application, Delegated |  | ProgramControl.Read.All (Application) | Get-MgBetaProgram |
| POST | `/programs` | beta | Delegated | Delegated |  | New-MgBetaProgram |
| PATCH | `/programs/{id}` | beta | Delegated | Delegated |  | Update-MgBetaProgram |
| DELETE | `/programs/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaProgram |
| GET | `/programs/{id}/controls` | beta | Application, Delegated |  | ProgramControl.Read.All (Application) |  |

## Data it exposes

- [accessreviews-root](https://learn.microsoft.com/graph/api/resources/accessreviews-root?view=graph-rest-1.0)
- [program](https://learn.microsoft.com/graph/api/resources/program?view=graph-rest-1.0)
- [programcontrol](https://learn.microsoft.com/graph/api/resources/programcontrol?view=graph-rest-1.0)
- [programcontroltype](https://learn.microsoft.com/graph/api/resources/programcontroltype?view=graph-rest-1.0)
