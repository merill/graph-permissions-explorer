# LearningContent.ReadWrite.All

> Allows the app to manage learning content in the organization's directory, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/LearningContent.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Manage all learning content
- Description: Allows the app to manage all learning content in the organization's directory, without a signed-in user.
- ID: 444d6fcb-b738-41e5-b103-ac4f2a2628a3
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Manage learning content
- Description: Allows the app to manage learning content in the organization's directory, on behalf of the signed-in user.
- ID: 53cec1c4-a65f-4981-9dc1-ad75dbf1c077
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/employeeExperience/learningProviders/{id}/learningContents` | v1.0, beta | Application |  | LearningContent.Read.All (Application) |  |
| GET | `/employeeexperience/learningproviders/{id}/learningcontents(externalid={id})` | v1.0, beta | Application | Application |  |  |
| PATCH | `/employeeexperience/learningproviders/{id}/learningcontents(externalid={id})` | v1.0, beta | Application | Application |  |  |
| DELETE | `/employeeexperience/learningproviders/{id}/learningcontents(externalid={id})` | v1.0, beta | Application | Application |  |  |
| DELETE | `/employeeexperience/learningproviders/{id}/learningcontents/{id}` | v1.0, beta | Application | Application |  |  |
| GET | `/employeeExperience/learningProviders/{id}/learningContents/{id}` | v1.0, beta | Application | Application |  |  |
| PATCH | `/employeeExperience/learningProviders/{id}/learningContents/{id}` | v1.0, beta | Application | Application |  |  |
| DELETE | `/employeeExperience/learningProviders/{id}/learningContents/{id}/$ref` | v1.0, beta | Application | Application |  |  |

## Data it exposes

- [learningContent](https://learn.microsoft.com/graph/api/resources/learningcontent?view=graph-rest-1.0)
- [learningProvider](https://learn.microsoft.com/graph/api/resources/learningprovider?view=graph-rest-1.0)
