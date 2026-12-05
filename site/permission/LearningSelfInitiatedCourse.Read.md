# LearningSelfInitiatedCourse.Read

> Allows the app to read data for the learner's self-initiated courses in the organization's directory, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/LearningSelfInitiatedCourse.Read.html
Last changed: 2026-12-05 (1 API added)
Data checked: 2026-12-05

## Permission types


### Delegated

- Display name: Read user's self-initiated courses
- Description: Allows the app to read data for the learner's self-initiated courses in the organization's directory, on behalf of the signed-in user.
- ID: f6403ef7-4a96-47be-a190-69ba274c3f11
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/employeeExperience/learningCourseActivities/{id}` | v1.0, beta | Delegated |  | LearningAssignedCourse.Read (Delegated) |  |
| GET | `/employeeexperience/learningproviders/{id}/learningcourseactivities(externalcourseactivityid={id})` | v1.0, beta | Delegated |  | LearningAssignedCourse.Read (Delegated) |  |
| GET | `/me/employeeexperience/learningcourseactivities/{id}` | v1.0, beta | Delegated |  | LearningAssignedCourse.Read (Delegated) |  |
| GET | `/users/{id}/employeeexperience/learningcourseactivities/{id}` | v1.0, beta | Delegated |  | LearningAssignedCourse.Read (Delegated) |  |

## Data it exposes

- [learningCourseActivity](https://learn.microsoft.com/graph/api/resources/learningcourseactivity?view=graph-rest-1.0)
