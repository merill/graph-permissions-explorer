# ProgramControl.Read.All

> Allows the app to read programs and program controls that the signed-in user has access to in the organization.

Source: https://graphpermissions.merill.net/permission/ProgramControl.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all programs
- Description: Allows the app to read programs and program controls in the organization, without a signed-in user.
- ID: eedb7fdd-7539-4345-a38b-4839e4a84cbd
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all programs that user can access
- Description: Allows the app to read programs and program controls that the signed-in user has access to in the organization.
- ID: c492a2e1-2f8f-4caa-b076-99bbf6e40fe4
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/programControls` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaProgramControl |
| GET | `/programControlTypes` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaProgramControlType |
| GET | `/programs` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaProgram |
| GET | `/programs/{id}/controls` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [accessreviews-root](https://learn.microsoft.com/graph/api/resources/accessreviews-root?view=graph-rest-1.0)
- [program](https://learn.microsoft.com/graph/api/resources/program?view=graph-rest-1.0)
- [programcontrol](https://learn.microsoft.com/graph/api/resources/programcontrol?view=graph-rest-1.0)
- [programcontroltype](https://learn.microsoft.com/graph/api/resources/programcontroltype?view=graph-rest-1.0)
