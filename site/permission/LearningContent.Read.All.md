# LearningContent.Read.All

> Allows the app to read learning content in the organization's directory, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/LearningContent.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read all learning content
- Description: Allows the app to read all learning content in the organization's directory, without a signed-in user.
- ID: 8740813e-d8aa-4204-860e-2a0f8f84dbc8
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read learning content
- Description: Allows the app to read learning content in the organization's directory, on behalf of the signed-in user.
- ID: ea4c1fd9-6a9f-4432-8e5d-86e06cc0da77
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/employeeExperience/learningProviders/{id}/learningContents` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/employeeexperience/learningproviders/{id}/learningcontents(externalid={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/employeeExperience/learningProviders/{id}/learningContents/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [learningContent](https://learn.microsoft.com/graph/api/resources/learningcontent?view=graph-rest-1.0)
