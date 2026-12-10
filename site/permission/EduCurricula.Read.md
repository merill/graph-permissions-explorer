# EduCurricula.Read

> Allows the app to read the user's modules and resources on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/EduCurricula.Read.html
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Read the user's class modules and resources
- Description: Allows the app to read the user's modules and resources on behalf of the signed-in user.
- ID: 484859e8-b9e2-4e92-b910-84db35dadd29
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/education/classes/{id}/modules` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassModule, Get-MgBetaEducationClassModule |
| GET | `/education/classes/{id}/modules/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassModule, Get-MgBetaEducationClassModule |
| GET | `/education/classes/{id}/modules/{id}/resources` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassModuleResource, Get-MgBetaEducationClassModuleResource |
| GET | `/education/classes/{id}/modules/{id}/resources/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassModuleResource, Get-MgBetaEducationClassModuleResource |

## Data it exposes

- [educationModule](https://learn.microsoft.com/graph/api/resources/educationmodule?view=graph-rest-1.0)
- [educationModuleResource](https://learn.microsoft.com/graph/api/resources/educationmoduleresource?view=graph-rest-1.0)
