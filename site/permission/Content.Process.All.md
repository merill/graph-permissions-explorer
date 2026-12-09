# Content.Process.All

> Allows the app to process and evaluate content for data security, governance and compliance outcomes at tenant scope.

Source: https://graphpermissions.merill.net/permission/Content.Process.All.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Process content for data security, governance and compliance
- Description: Allows the app to process and evaluate content for data security, governance and compliance outcomes at tenant scope.
- ID: 5ad511bf-571c-4ef6-8c3c-85b94b85df98
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Process content for data security, governance and compliance
- Description: Allows the app to process and evaluate content for data security, governance and compliance outcomes at tenant scope.
- ID: 7e2467d1-f874-46bb-828e-24cb06b29d3f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/me/dataSecurityAndGovernance/contentUploadSession` | v1.0, beta | Application, Delegated |  | Content.Process.User (Application) |  |
| POST | `/me/dataSecurityAndGovernance/processContent` | v1.0, beta | Application, Delegated |  | Content.Process.User (Application) |  |
| POST | `/security/dataSecurityAndGovernance/processContent` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaProcessSecurityDataSecurityAndGovernanceContent |
| POST | `/security/dataSecurityAndGovernance/processContentAsync` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgProcessSecurityDataSecurityAndGovernanceContentAsync, Invoke-MgBetaProcessSecurityDataSecurityAndGovernanceContentAsync |
| POST | `/users/{id}/dataSecurityAndGovernance/contentUploadSession` | v1.0, beta | Application, Delegated |  | Content.Process.User (Application) |  |
| POST | `/users/{id}/dataSecurityAndGovernance/processContent` | v1.0, beta | Application, Delegated |  | Content.Process.User (Application) |  |

## Data it exposes

- [currentLabel](https://learn.microsoft.com/graph/api/resources/currentlabel?view=graph-rest-1.0)
- [policyLocationAgent](https://learn.microsoft.com/graph/api/resources/policylocationagent?view=graph-rest-1.0)
- [processContentBatchRequest](https://learn.microsoft.com/graph/api/resources/processcontentbatchrequest?view=graph-rest-1.0)
- [processContentRequest](https://learn.microsoft.com/graph/api/resources/processcontentrequest?view=graph-rest-1.0)
- [processContentResponse](https://learn.microsoft.com/graph/api/resources/processcontentresponse?view=graph-rest-1.0)
- [processContentResponses](https://learn.microsoft.com/graph/api/resources/processcontentresponses?view=graph-rest-1.0)
- [processFileMetadata](https://learn.microsoft.com/graph/api/resources/processfilemetadata?view=graph-rest-1.0)
