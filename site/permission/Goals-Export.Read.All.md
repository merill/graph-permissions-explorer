# Goals-Export.Read.All

> Allows the app to read all goals and export jobs that the signed-in user can access.

Source: https://graphpermissions.merill.net/permission/Goals-Export.Read.All.html
Data checked: 2026-12-05

## Permission types


### Delegated

- Display name: Read all goals and export jobs that a user can access
- Description: Allows the app to read all goals and export jobs that the signed-in user can access.
- ID: 092211d9-ca1a-427b-813e-b79c7653fe71
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/employeeExperience/goals/exportJobs` | beta | Delegated | Delegated |  |  |
| GET | `/employeeExperience/goals/exportJobs/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/employeeexperience/goals/exportJobs/{id}/content` | beta | Delegated | Delegated |  |  |

## Data it exposes

- [goalsExportJob](https://learn.microsoft.com/graph/api/resources/goalsexportjob?view=graph-rest-1.0)
