# LearningSelfInitiatedCourse.ReadWrite.All

> Allows the app to create, update, read and delete all self-initiated courses in the organization's directory, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/LearningSelfInitiatedCourse.ReadWrite.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read and write all self-initiated courses
- Description: Allows the app to create, update, read and delete all self-initiated courses in the organization's directory, without a signed-in user.
- ID: 7654ed61-8965-4025-846a-0856ec02b5b0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/employeeexperience/learningcourseactivities/{id}` | v1.0, beta | Application |  | LearningAssignedCourse.ReadWrite.All (Application) |  |
| GET | `/employeeExperience/learningCourseActivities/{id}` | v1.0, beta | Application |  | LearningAssignedCourse.Read.All (Application) |  |
| GET | `/employeeexperience/learningproviders/{id}/learningcourseactivities` | v1.0, beta | Application |  | LearningAssignedCourse.Read.All (Application) |  |
| POST | `/employeeExperience/learningProviders/{id}/learningCourseActivities` | v1.0, beta | Application |  | LearningAssignedCourse.ReadWrite.All (Application) |  |
| PATCH | `/employeeExperience/learningProviders/{id}/learningCourseActivities/{id}` | v1.0, beta | Application |  | LearningAssignedCourse.ReadWrite.All (Application) |  |
| DELETE | `/employeeExperience/learningProviders/{id}/learningCourseActivities/{id}` | v1.0, beta | Application |  | LearningAssignedCourse.ReadWrite.All (Application) |  |
| GET | `/users/{id}/employeeExperience/learningCourseActivities/{id}` | v1.0, beta | Application |  | LearningAssignedCourse.Read.All (Application) |  |

## Data it exposes

- [learningAssignment](https://learn.microsoft.com/graph/api/resources/learningassignment?view=graph-rest-1.0)
- [learningCourseActivity](https://learn.microsoft.com/graph/api/resources/learningcourseactivity?view=graph-rest-1.0)
- [learningSelfInitiatedCourse](https://learn.microsoft.com/graph/api/resources/learningselfinitiatedcourse?view=graph-rest-1.0)
