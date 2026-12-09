# LearningAssignedCourse.Read.All

> Allows the app to read data for all assignments in the organization's directory, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/LearningAssignedCourse.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all assignments
- Description: Allows the app to read data for all assignments in the organization's directory, without a signed-in user.
- ID: 535e6066-2894-49ef-ab33-e2c6d064bb81
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/employeeExperience/learningCourseActivities/{id}` | v1.0, beta | Application | Application |  |  |
| GET | `/employeeexperience/learningproviders/{id}/learningcourseactivities` | v1.0, beta | Application | Application |  |  |
| GET | `/employeeexperience/learningproviders/{id}/learningcourseactivities(externalcourseactivityid={id})` | v1.0, beta | Application | Application |  |  |
| GET | `/me/employeeExperience/learningCourseActivities` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/employeeexperience/learningcourseactivities/{id}` | v1.0, beta | Application | Application |  |  |

## Data it exposes

- [learningCourseActivity](https://learn.microsoft.com/graph/api/resources/learningcourseactivity?view=graph-rest-1.0)
