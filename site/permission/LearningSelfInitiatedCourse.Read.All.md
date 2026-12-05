# LearningSelfInitiatedCourse.Read.All

> Allows the app to read data for all self-initiated courses in the organization's directory, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/LearningSelfInitiatedCourse.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read all self-initiated courses
- Description: Allows the app to read data for all self-initiated courses in the organization's directory, without a signed-in user.
- ID: 467524fc-ed22-4356-a910-af61191e3503
- Admin consent required: Yes
- Microsoft privilege level: unknown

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
| GET | `/employeeExperience/learningCourseActivities/{id}` | v1.0, beta | Application |  | LearningAssignedCourse.Read.All (Application) |  |
| GET | `/employeeexperience/learningproviders/{id}/learningcourseactivities` | v1.0, beta | Application |  | LearningAssignedCourse.Read.All (Application) |  |
| GET | `/employeeexperience/learningproviders/{id}/learningcourseactivities(externalcourseactivityid={id})` | v1.0, beta | Application |  | LearningAssignedCourse.Read.All (Application) |  |
| GET | `/me/employeeExperience/learningCourseActivities` | v1.0, beta | Delegated |  | LearningAssignedCourse.Read.All (Delegated) |  |
| GET | `/users/{id}/employeeexperience/learningcourseactivities/{id}` | v1.0, beta | Application |  | LearningAssignedCourse.Read.All (Application) |  |

## Data it exposes

- [learningCourseActivity](https://learn.microsoft.com/graph/api/resources/learningcourseactivity?view=graph-rest-1.0)
