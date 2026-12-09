# Content.Process.User

> Allows the app to process and evaluate content for data security, governance and compliance outcomes for a user.

Source: https://graphpermissions.merill.net/permission/Content.Process.User.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Process content for data security, governance and compliance
- Description: Allows the app to process and evaluate content for data security, governance and compliance outcomes for a user.
- ID: 24ceb246-ad29-4680-90b4-3e91ffad15eb
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

### Delegated

- Display name: Process content for data security, governance and compliance
- Description: Allows the app to process and evaluate content for data security, governance and compliance outcomes for a user.
- ID: 1d787a13-f750-4ad6-875a-fcbd2725596b
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/me/dataSecurityAndGovernance/contentUploadSession` | v1.0, beta | Application, Delegated |  |  |  |
| POST | `/me/dataSecurityAndGovernance/processContent` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/dataSecurityAndGovernance/contentUploadSession` | v1.0, beta | Application, Delegated |  |  |  |
| POST | `/users/{id}/dataSecurityAndGovernance/processContent` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [currentLabel](https://learn.microsoft.com/graph/api/resources/currentlabel?view=graph-rest-1.0)
- [processContentRequest](https://learn.microsoft.com/graph/api/resources/processcontentrequest?view=graph-rest-1.0)
- [processContentResponse](https://learn.microsoft.com/graph/api/resources/processcontentresponse?view=graph-rest-1.0)
- [processFileMetadata](https://learn.microsoft.com/graph/api/resources/processfilemetadata?view=graph-rest-1.0)
