# LearningAssignedCourse.ReadWrite.All

> Allows the app to create, update, read and delete all assignments in the organization's directory, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/LearningAssignedCourse.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write all assignments
- Description: Allows the app to create, update, read and delete all assignments in the organization's directory, without a signed-in user.
- ID: 236c1cbd-1187-427f-b0f5-b1852454973b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/employeeexperience/learningcourseactivities/{id}` | v1.0, beta | Application | Application |  |  |
| GET | `/employeeExperience/learningCourseActivities/{id}` | v1.0, beta | Application | Application |  |  |
| GET | `/employeeexperience/learningproviders/{id}/learningcourseactivities` | v1.0, beta | Application | Application |  |  |
| POST | `/employeeExperience/learningProviders/{id}/learningCourseActivities` | v1.0, beta | Application | Application |  |  |
| PATCH | `/employeeExperience/learningProviders/{id}/learningCourseActivities/{id}` | v1.0, beta | Application | Application |  |  |
| DELETE | `/employeeExperience/learningProviders/{id}/learningCourseActivities/{id}` | v1.0, beta | Application | Application |  |  |

## Data it exposes

- [learningAssignment](https://learn.microsoft.com/graph/api/resources/learningassignment?view=graph-rest-1.0)
- [learningCourseActivity](https://learn.microsoft.com/graph/api/resources/learningcourseactivity?view=graph-rest-1.0)
- [learningSelfInitiatedCourse](https://learn.microsoft.com/graph/api/resources/learningselfinitiatedcourse?view=graph-rest-1.0)
