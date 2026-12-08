# CaseManagement.ReadWrite.All

> Allows the app to read and write to all cases, relations, tasks, attachments and activities, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CaseManagement.ReadWrite.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read and write to all cases, relations, tasks, attachments and activities
- Description: Allows the app to read and write to all cases, relations, tasks, attachments and activities, without a signed-in user.
- ID: 57ac77a0-bb98-4ba8-bf9a-7af06dcdcc1f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write to all cases, relations, tasks, attachments and activities
- Description: Allows the app to read and write to all cases, relations, tasks, attachments and activities, on behalf of the signed-in user.
- ID: 363a0763-d7eb-40bc-9457-6be55acd81e2
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (43)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/caseManagement/cases` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) | Get-MgBetaSecurityCaseManagementCase |
| POST | `/security/caseManagement/cases` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaSecurityCaseManagementCase |
| GET | `/security/caseManagement/cases/{id}` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) | Get-MgBetaSecurityCaseManagementCase |
| PATCH | `/security/caseManagement/cases/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaSecurityCaseManagementCase |
| DELETE | `/security/caseManagement/cases/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaSecurityCaseManagementCase |
| GET | `/security/caseManagement/cases/{id}/activities` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) | Get-MgBetaSecurityCaseManagementCaseActivity |
| POST | `/security/caseManagement/cases/{id}/activities` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaSecurityCaseManagementCaseActivity |
| GET | `/security/caseManagement/cases/{id}/activities/{id}` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) | Get-MgBetaSecurityCaseManagementCaseActivity |
| PATCH | `/security/caseManagement/cases/{id}/activities/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaSecurityCaseManagementCaseActivity |
| DELETE | `/security/caseManagement/cases/{id}/activities/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaSecurityCaseManagementCaseActivity |
| GET | `/security/caseManagement/cases/{id}/activities/microsoft.graph.security.caseManagement.auditLog` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) |  |
| GET | `/security/caseManagement/cases/{id}/activities/microsoft.graph.security.caseManagement.comment` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) |  |
| GET | `/security/caseManagement/cases/{id}/attachments` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) | Get-MgBetaSecurityCaseManagementCaseAttachment |
| POST | `/security/caseManagement/cases/{id}/attachments` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaSecurityCaseManagementCaseAttachment |
| GET | `/security/caseManagement/cases/{id}/attachments/{id}` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) | Get-MgBetaSecurityCaseManagementCaseAttachment |
| PATCH | `/security/caseManagement/cases/{id}/attachments/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaSecurityCaseManagementCaseAttachment |
| DELETE | `/security/caseManagement/cases/{id}/attachments/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaSecurityCaseManagementCaseAttachment |
| GET | `/security/caseManagement/cases/{id}/attachments/{id}/content` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) | Get-MgBetaSecurityCaseManagementCaseAttachmentContent |
| PUT | `/security/caseManagement/cases/{id}/attachments/{id}/content` | beta | Application, Delegated | Application, Delegated |  | Set-MgBetaSecurityCaseManagementCaseAttachmentContent |
| GET | `/security/caseManagement/cases/{id}/relations` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) | Get-MgBetaSecurityCaseManagementCaseRelation |
| POST | `/security/caseManagement/cases/{id}/relations` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaSecurityCaseManagementCaseRelation |
| GET | `/security/caseManagement/cases/{id}/relations/{id}` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) | Get-MgBetaSecurityCaseManagementCaseRelation |
| PATCH | `/security/caseManagement/cases/{id}/relations/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaSecurityCaseManagementCaseRelation |
| DELETE | `/security/caseManagement/cases/{id}/relations/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaSecurityCaseManagementCaseRelation |
| GET | `/security/caseManagement/cases/{id}/relations/microsoft.graph.security.caseManagement.incidentRelation` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) |  |
| GET | `/security/caseManagement/cases/{id}/relations/microsoft.graph.security.caseManagement.recommendationRelation` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) |  |
| GET | `/security/caseManagement/cases/{id}/relations/microsoft.graph.security.caseManagement.workspaceIndicatorRelation` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) |  |
| GET | `/security/caseManagement/cases/{id}/tasks` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) | Get-MgBetaSecurityCaseManagementCaseTask |
| POST | `/security/caseManagement/cases/{id}/tasks` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaSecurityCaseManagementCaseTask |
| GET | `/security/caseManagement/cases/{id}/tasks/{id}` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) | Get-MgBetaSecurityCaseManagementCaseTask |
| PATCH | `/security/caseManagement/cases/{id}/tasks/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaSecurityCaseManagementCaseTask |
| DELETE | `/security/caseManagement/cases/{id}/tasks/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaSecurityCaseManagementCaseTask |
| GET | `/security/caseManagement/cases/microsoft.graph.security.caseManagement.exposureCase` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) |  |
| GET | `/security/caseManagement/cases/microsoft.graph.security.caseManagement.genericCase` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) |  |
| GET | `/security/caseManagement/cases/microsoft.graph.security.caseManagement.incidentCase` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) |  |
| GET | `/security/caseManagement/caseTypeConfigurations` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) | Get-MgBetaSecurityCaseManagementCaseTypeConfiguration |
| GET | `/security/caseManagement/caseTypeConfigurations/{id}` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) | Get-MgBetaSecurityCaseManagementCaseTypeConfiguration |
| GET | `/security/caseManagement/caseTypeConfigurations/{id}/customFields` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) | Get-MgBetaSecurityCaseManagementCaseTypeConfigurationCustomField |
| GET | `/security/caseManagement/caseTypeConfigurations/{id}/customFields/{id}` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) | Get-MgBetaSecurityCaseManagementCaseTypeConfigurationCustomField |
| GET | `/security/caseManagement/caseTypeConfigurations/{id}/slaPolicies` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) |  |
| GET | `/security/caseManagement/caseTypeConfigurations/{id}/slaPolicies/{id}` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) |  |
| GET | `/security/caseManagement/caseTypeConfigurations/{id}/statuses` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) | Get-MgBetaSecurityCaseManagementCaseTypeConfigurationStatus |
| GET | `/security/caseManagement/caseTypeConfigurations/{id}/statuses/{id}` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) | Get-MgBetaSecurityCaseManagementCaseTypeConfigurationStatus |

## Data it exposes

- [activity](https://learn.microsoft.com/graph/api/resources/security-casemanagement-activity?view=graph-rest-1.0)
- [attachment](https://learn.microsoft.com/graph/api/resources/security-casemanagement-attachment?view=graph-rest-1.0)
- [auditLog](https://learn.microsoft.com/graph/api/resources/security-casemanagement-auditlog?view=graph-rest-1.0)
- [security-casemanagement-case](https://learn.microsoft.com/graph/api/resources/security-casemanagement-case?view=graph-rest-1.0)
- [caseManagementEntity](https://learn.microsoft.com/graph/api/resources/security-casemanagement-casemanagemententity?view=graph-rest-1.0)
- [caseTypeConfiguration](https://learn.microsoft.com/graph/api/resources/security-casemanagement-casetypeconfiguration?view=graph-rest-1.0)
- [comment](https://learn.microsoft.com/graph/api/resources/security-casemanagement-comment?view=graph-rest-1.0)
- [customFieldDefinition](https://learn.microsoft.com/graph/api/resources/security-casemanagement-customfielddefinition?view=graph-rest-1.0)
- [customFieldValues](https://learn.microsoft.com/graph/api/resources/security-casemanagement-customfieldvalues?view=graph-rest-1.0)
- [dateTimeCustomFieldDefinition](https://learn.microsoft.com/graph/api/resources/security-casemanagement-datetimecustomfielddefinition?view=graph-rest-1.0)
- [genericCase](https://learn.microsoft.com/graph/api/resources/security-casemanagement-genericcase?view=graph-rest-1.0)
- [incidentCase](https://learn.microsoft.com/graph/api/resources/security-casemanagement-incidentcase?view=graph-rest-1.0)
- [incidentRelation](https://learn.microsoft.com/graph/api/resources/security-casemanagement-incidentrelation?view=graph-rest-1.0)
- [numberCustomFieldDefinition](https://learn.microsoft.com/graph/api/resources/security-casemanagement-numbercustomfielddefinition?view=graph-rest-1.0)
- [optionsCustomFieldDefinition](https://learn.microsoft.com/graph/api/resources/security-casemanagement-optionscustomfielddefinition?view=graph-rest-1.0)
- [recommendationRelation](https://learn.microsoft.com/graph/api/resources/security-casemanagement-recommendationrelation?view=graph-rest-1.0)
- [relation](https://learn.microsoft.com/graph/api/resources/security-casemanagement-relation?view=graph-rest-1.0)
- [slaPolicyDefinition](https://learn.microsoft.com/graph/api/resources/security-casemanagement-slapolicydefinition?view=graph-rest-1.0)
- [statusDefinition](https://learn.microsoft.com/graph/api/resources/security-casemanagement-statusdefinition?view=graph-rest-1.0)
- [stringCustomFieldDefinition](https://learn.microsoft.com/graph/api/resources/security-casemanagement-stringcustomfielddefinition?view=graph-rest-1.0)
- [security-casemanagement-task](https://learn.microsoft.com/graph/api/resources/security-casemanagement-task?view=graph-rest-1.0)
- [workspaceIndicatorRelation](https://learn.microsoft.com/graph/api/resources/security-casemanagement-workspaceindicatorrelation?view=graph-rest-1.0)
