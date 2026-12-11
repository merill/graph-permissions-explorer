# Goals-Export.ReadWrite.All

> Allows the app to read goals, create and read export jobs that the signed-in user can access.

Source: https://graphpermissions.merill.net/permission/Goals-Export.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types


### Delegated

- Display name: Have full access to all goals and export jobs a user can access
- Description: Allows the app to read goals, create and read export jobs that the signed-in user can access.
- ID: 2edeb9fd-4228-480c-a26d-2ed52011cf3d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/employeeExperience/goals/exportJobs` | beta | Delegated | Delegated |  |  |

## Data it exposes

- [goalsExportJob](https://learn.microsoft.com/graph/api/resources/goalsexportjob?view=graph-rest-1.0)
