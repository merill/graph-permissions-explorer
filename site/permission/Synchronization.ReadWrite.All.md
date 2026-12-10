# Synchronization.ReadWrite.All

> Allows the app to configure the Azure AD synchronization service, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Synchronization.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write all Azure AD synchronization data.
- Description: Allows the application to configure the Azure AD synchronization service, without a signed-in user.
- ID: 9b50c33d-700f-43b1-b2eb-87e89b703581
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write all Azure AD synchronization data
- Description: Allows the app to configure the Azure AD synchronization service, on behalf of the signed-in user.
- ID: 7bb27fa3-ea8f-4d67-a916-87715b6188bd
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (44)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/applications/{id}/synchronization/acquireAccessToken` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Get-MgApplicationSynchronizationAccessToken, Get-MgBetaApplicationSynchronizationAccessToken |
| GET | `/applications/{id}/synchronization/templates` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Get-MgBetaApplicationSynchronizationTemplate |
| GET | `/applications/{id}/synchronization/templates/{id}` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Get-MgBetaApplicationSynchronizationTemplate |
| PATCH | `/applications/{id}/synchronization/templates/{id}` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Update-MgBetaApplicationSynchronizationTemplate |
| GET | `/applications/{id}/synchronization/templates/{id}/schema` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Get-MgApplicationSynchronizationTemplateSchema, Get-MgBetaApplicationSynchronizationTemplateSchema |
| PUT | `/applications/{id}/synchronization/templates/{id}/schema` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/applications/{id}/synchronization/templates/{id}/schema` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Remove-MgApplicationSynchronizationTemplateSchema, Remove-MgBetaApplicationSynchronizationTemplateSchema |
| GET | `/applications/{id}/synchronization/templates/{id}/schema/filterOperators` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Invoke-MgFilterApplicationSynchronizationTemplateSchemaOperator, Invoke-MgBetaFilterApplicationSynchronizationTemplateSchemaOperator |
| GET | `/applications/{id}/synchronization/templates/{id}/schema/functions` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Invoke-MgFunctionApplicationSynchronizationTemplateSchema, Invoke-MgBetaFunctionApplicationSynchronizationTemplateSchema |
| GET | `/reports/reconciliations/provisioning` | beta | Application, Delegated |  | AuditLog.Read.All (Application) |  |
| GET | `/reports/reconciliations/provisioning/{id}` | beta | Application, Delegated |  | AuditLog.Read.All (Application) |  |
| GET | `/reports/reconciliations/provisioning/{id}/identities` | beta | Application, Delegated |  | AuditLog.Read.All (Application) |  |
| GET | `/reports/reconciliations/provisioning/{id}/identities/{id}` | beta | Application, Delegated |  | AuditLog.Read.All (Application) |  |
| POST | `/servicePrincipals/{id}/synchronization/acquireAccessToken` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Get-MgServicePrincipalSynchronizationAccessToken, Get-MgBetaServicePrincipalSynchronizationAccessToken |
| PATCH | `/serviceprincipals/{id}/synchronization/connectivityparameters` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/servicePrincipals/{id}/synchronization/jobs/` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Get-MgServicePrincipalSynchronizationJob, Get-MgBetaServicePrincipalSynchronizationJob |
| POST | `/servicePrincipals/{id}/synchronization/jobs/` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | New-MgServicePrincipalSynchronizationJob, New-MgBetaServicePrincipalSynchronizationJob |
| PATCH | `/serviceprincipals/{id}/synchronization/jobs/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgServicePrincipalSynchronizationJob, Update-MgBetaServicePrincipalSynchronizationJob |
| GET | `/servicePrincipals/{id}/synchronization/jobs/{id}/` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Get-MgServicePrincipalSynchronizationJob, Get-MgBetaServicePrincipalSynchronizationJob |
| DELETE | `/servicePrincipals/{id}/synchronization/jobs/{id}/` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Remove-MgServicePrincipalSynchronizationJob, Remove-MgBetaServicePrincipalSynchronizationJob |
| POST | `/servicePrincipals/{id}/synchronization/jobs/{id}/pause` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Suspend-MgServicePrincipalSynchronizationJob, Suspend-MgBetaServicePrincipalSynchronizationJob |
| POST | `/servicePrincipals/{id}/synchronization/jobs/{id}/provisionOnDemand` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | New-MgServicePrincipalSynchronizationJobOnDemand, New-MgBetaServicePrincipalSynchronizationJobOnDemand |
| POST | `/servicePrincipals/{id}/synchronization/jobs/{id}/restart` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Restart-MgServicePrincipalSynchronizationJob, Restart-MgBetaServicePrincipalSynchronizationJob |
| GET | `/servicePrincipals/{id}/synchronization/jobs/{id}/schema` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Get-MgServicePrincipalSynchronizationJobSchema, Get-MgBetaServicePrincipalSynchronizationJobSchema |
| PUT | `/servicePrincipals/{id}/synchronization/jobs/{id}/schema` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/servicePrincipals/{id}/synchronization/jobs/{id}/schema` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Remove-MgServicePrincipalSynchronizationJobSchema, Remove-MgBetaServicePrincipalSynchronizationJobSchema |
| GET | `/servicePrincipals/{id}/synchronization/jobs/{id}/schema/filterOperators` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Invoke-MgFilterServicePrincipalSynchronizationJobSchemaOperator, Invoke-MgBetaFilterServicePrincipalSynchronizationJobSchemaOperator |
| GET | `/servicePrincipals/{id}/synchronization/jobs/{id}/schema/functions` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Invoke-MgFunctionServicePrincipalSynchronizationJobSchema, Invoke-MgBetaFunctionServicePrincipalSynchronizationJobSchema |
| POST | `/servicePrincipals/{id}/synchronization/jobs/{id}/schema/parseExpression` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Invoke-MgParseServicePrincipalSynchronizationJobSchemaExpression, Invoke-MgBetaParseServicePrincipalSynchronizationJobSchemaExpression |
| POST | `/servicePrincipals/{id}/synchronization/jobs/{id}/start` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Start-MgServicePrincipalSynchronizationJob, Start-MgBetaServicePrincipalSynchronizationJob |
| POST | `/serviceprincipals/{id}/synchronization/jobs/{id}/validateconnectivity` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/servicePrincipals/{id}/synchronization/jobs/{id}/validateCredentials` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Test-MgServicePrincipalSynchronizationJobCredential, Test-MgBetaServicePrincipalSynchronizationJobCredential |
| PUT | `/servicePrincipals/{id}/synchronization/secrets` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Set-MgServicePrincipalSynchronizationSecret, Set-MgBetaServicePrincipalSynchronizationSecret |
| GET | `/servicePrincipals/{id}/synchronization/templates` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Get-MgBetaServicePrincipalSynchronizationTemplate |
| GET | `/servicePrincipals/{id}/synchronization/templates/{id}` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Get-MgBetaServicePrincipalSynchronizationTemplate |
| GET | `/servicePrincipals/{id}/synchronization/templates/{id}/schema` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Get-MgServicePrincipalSynchronizationTemplateSchema, Get-MgBetaServicePrincipalSynchronizationTemplateSchema |
| GET | `/servicePrincipals/{id}/synchronization/templates/{id}/schema/filterOperators` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Invoke-MgFilterServicePrincipalSynchronizationTemplateSchemaOperator, Invoke-MgBetaFilterServicePrincipalSynchronizationTemplateSchemaOperator |
| GET | `/servicePrincipals/{id}/synchronization/templates/{id}/schema/functions` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Invoke-MgFunctionServicePrincipalSynchronizationTemplateSchema, Invoke-MgBetaFunctionServicePrincipalSynchronizationTemplateSchema |
| POST | `/servicePrincipals/{id}/synchronization/templates/{id}/schema/parseExpression` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Invoke-MgParseServicePrincipalSynchronizationTemplateSchemaExpression, Invoke-MgBetaParseServicePrincipalSynchronizationTemplateSchemaExpression |
| GET | `applications/{id}/synchronization/templates` | v1.0 | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Synchronization.Read.All (Delegated) |  |
| GET | `applications/{id}/synchronization/templates/{id}` | v1.0 | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Synchronization.Read.All (Delegated) |  |
| PATCH | `applications/{id}/synchronization/templates/{id}` | v1.0 | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `servicePrincipals/{id}/synchronization/templates` | v1.0 | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Synchronization.Read.All (Delegated) |  |
| GET | `servicePrincipals/{id}/synchronization/templates/{id}` | v1.0 | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Synchronization.Read.All (Delegated) |  |

## Data it exposes

- [attributeDefinition](https://learn.microsoft.com/graph/api/resources/synchronization-attributedefinition?view=graph-rest-1.0)
- [attributeMappingFunctionSchema](https://learn.microsoft.com/graph/api/resources/synchronization-attributemappingfunctionschema?view=graph-rest-1.0)
- [attributeMappingSource](https://learn.microsoft.com/graph/api/resources/synchronization-attributemappingsource?view=graph-rest-1.0)
- [expressionInputObject](https://learn.microsoft.com/graph/api/resources/synchronization-expressioninputobject?view=graph-rest-1.0)
- [filter](https://learn.microsoft.com/graph/api/resources/synchronization-filter?view=graph-rest-1.0)
- [filterOperatorSchema](https://learn.microsoft.com/graph/api/resources/synchronization-filteroperatorschema?view=graph-rest-1.0)
- [parseExpressionResponse](https://learn.microsoft.com/graph/api/resources/synchronization-parseexpressionresponse?view=graph-rest-1.0)
- [synchronization](https://learn.microsoft.com/graph/api/resources/synchronization-synchronization?view=graph-rest-1.0)
- [synchronizationJob](https://learn.microsoft.com/graph/api/resources/synchronization-synchronizationjob?view=graph-rest-1.0)
- [synchronizationJobApplicationParameters](https://learn.microsoft.com/graph/api/resources/synchronization-synchronizationjobapplicationparameters?view=graph-rest-1.0)
- [synchronizationJobRestartCriteria](https://learn.microsoft.com/graph/api/resources/synchronization-synchronizationjobrestartcriteria?view=graph-rest-1.0)
- [synchronizationSchema](https://learn.microsoft.com/graph/api/resources/synchronization-synchronizationschema?view=graph-rest-1.0)
- [synchronizationSecretKeyStringValuePair](https://learn.microsoft.com/graph/api/resources/synchronization-synchronizationsecretkeystringvaluepair?view=graph-rest-1.0)
- [synchronizationTemplate](https://learn.microsoft.com/graph/api/resources/synchronization-synchronizationtemplate?view=graph-rest-1.0)
