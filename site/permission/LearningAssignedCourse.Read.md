# LearningAssignedCourse.Read

> Allows the app to read data for the learner's assignments in the organization's directory, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/LearningAssignedCourse.Read.html
Last changed: 2026-12-05 (1 API added)
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: Read user's assignments
- Description: Allows the app to read data for the learner's assignments in the organization's directory, on behalf of the signed-in user.
- ID: ac08cdae-e845-41db-adf9-5899a0ec9ef6
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/employeeExperience/learningCourseActivities/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/employeeexperience/learningproviders/{id}/learningcourseactivities(externalcourseactivityid={id})` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/employeeexperience/learningcourseactivities/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/employeeexperience/learningcourseactivities/{id}` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [learningCourseActivity](https://learn.microsoft.com/graph/api/resources/learningcourseactivity?view=graph-rest-1.0)
