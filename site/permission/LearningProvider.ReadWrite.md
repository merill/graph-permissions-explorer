# LearningProvider.ReadWrite

> Allows the app to create, update, read, and delete data for the learning provider in the organization's directory, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/LearningProvider.ReadWrite.html
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: Manage learning provider
- Description: Allows the app to create, update, read, and delete data for the learning provider in the organization's directory, on behalf of the signed-in user.
- ID: 40c2eb57-abaf-49f5-9331-e90fd01f7130
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/employeeExperience/learningProviders` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/employeeExperience/learningProviders` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/employeeexperience/learningproviders/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/employeeExperience/learningProviders/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/employeeExperience/learningProviders/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/employeeExperience/learningProviders/{id}/$ref` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [learningCourseActivity](https://learn.microsoft.com/graph/api/resources/learningcourseactivity?view=graph-rest-1.0)
- [learningProvider](https://learn.microsoft.com/graph/api/resources/learningprovider?view=graph-rest-1.0)
