# LearningProvider.Read

> Allows the app to read data for the learning provider in the organization's directory, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/LearningProvider.Read.html
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Read learning provider
- Description: Allows the app to read data for the learning provider in the organization's directory, on behalf of the signed-in user.
- ID: dd8ce36f-9245-45ea-a99e-8ac398c22861
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/employeeExperience/learningProviders` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/employeeExperience/learningProviders/{id}` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [learningProvider](https://learn.microsoft.com/graph/api/resources/learningprovider?view=graph-rest-1.0)
