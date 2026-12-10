# EduCurricula.Read.All

> Allows the app to read all modules and resources, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/EduCurricula.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all class modules and resources
- Description: Allows the app to read all modules and resources, without a signed-in user.
- ID: 6cdb464c-3a03-40f8-900b-4cb7ea1da9c0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/education/classes/{id}/modules` | v1.0, beta | Application | Application |  | Get-MgEducationClassModule, Get-MgBetaEducationClassModule |
| GET | `/education/classes/{id}/modules/{id}` | v1.0, beta | Application | Application |  | Get-MgEducationClassModule, Get-MgBetaEducationClassModule |
| GET | `/education/classes/{id}/modules/{id}/resources` | v1.0, beta | Application | Application |  | Get-MgEducationClassModuleResource, Get-MgBetaEducationClassModuleResource |
| GET | `/education/classes/{id}/modules/{id}/resources/{id}` | v1.0, beta | Application | Application |  | Get-MgEducationClassModuleResource, Get-MgBetaEducationClassModuleResource |

## Data it exposes

- [educationModule](https://learn.microsoft.com/graph/api/resources/educationmodule?view=graph-rest-1.0)
- [educationModuleResource](https://learn.microsoft.com/graph/api/resources/educationmoduleresource?view=graph-rest-1.0)
