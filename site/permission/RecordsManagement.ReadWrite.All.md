# RecordsManagement.ReadWrite.All

> Allow the application to create, update and delete any data from Records Management, such as configuration, labels, and policies on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/RecordsManagement.ReadWrite.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read and write Records Management configuration, labels and policies
- Description: Allow the application to create, update and delete any data from Records Management, such as configuration, labels, and policies without the signed in user.
- ID: eb158f57-df43-4751-8b21-b8932adb3d34
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write Records Management configuration, labels, and policies
- Description: Allow the application to create, update and delete any data from Records Management, such as configuration, labels, and policies on behalf of the signed-in user.
- ID: f2833d75-a4e6-40ab-86d4-6dfe73c97605
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (68)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/labels/authorities` | v1.0, beta | Application, Delegated |  | RecordsManagement.Read.All (Application) | Get-MgSecurityLabelAuthority, Get-MgBetaSecurityLabelAuthority |
| POST | `/security/labels/authorities` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSecurityLabelAuthority, New-MgBetaSecurityLabelAuthority |
| GET | `/security/labels/authorities/{id}` | v1.0, beta | Application, Delegated |  | RecordsManagement.Read.All (Application) | Get-MgSecurityLabelAuthority, Get-MgBetaSecurityLabelAuthority |
| DELETE | `/security/labels/authorities/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaSecurityLabelAuthority |
| DELETE | `/security/labels/authorities/{id}/$ref` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/labels/categories` | v1.0, beta | Application, Delegated |  | RecordsManagement.Read.All (Application) | Get-MgSecurityLabelCategory, Get-MgBetaSecurityLabelCategory |
| POST | `/security/labels/categories` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSecurityLabelCategory, New-MgBetaSecurityLabelCategory |
| GET | `/security/labels/categories/{id}` | v1.0, beta | Application, Delegated |  | RecordsManagement.Read.All (Application) | Get-MgSecurityLabelCategory, Get-MgBetaSecurityLabelCategory |
| DELETE | `/security/labels/categories/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaSecurityLabelCategory |
| DELETE | `/security/labels/categories/{id}/$ref` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/labels/categories/{id}/subcategories` | v1.0, beta | Application, Delegated |  | RecordsManagement.Read.All (Application) | Get-MgSecurityLabelCategorySubcategory, Get-MgBetaSecurityLabelCategorySubcategory |
| POST | `/security/labels/categories/{id}/subcategories` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSecurityLabelCategorySubcategory, New-MgBetaSecurityLabelCategorySubcategory |
| GET | `/security/labels/categories/{id}/subcategories/{id}` | v1.0, beta | Application, Delegated |  | RecordsManagement.Read.All (Application) | Get-MgSecurityLabelCategorySubcategory, Get-MgBetaSecurityLabelCategorySubcategory |
| DELETE | `/security/labels/categories/{id}/subcategories/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/labels/citations` | v1.0, beta | Application, Delegated |  | RecordsManagement.Read.All (Application) | Get-MgSecurityLabelCitation, Get-MgBetaSecurityLabelCitation |
| POST | `/security/labels/citations` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSecurityLabelCitation, New-MgBetaSecurityLabelCitation |
| GET | `/security/labels/citations/{id}` | v1.0, beta | Application, Delegated |  | RecordsManagement.Read.All (Application) | Get-MgSecurityLabelCitation, Get-MgBetaSecurityLabelCitation |
| DELETE | `/security/labels/citations/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaSecurityLabelCitation |
| DELETE | `/security/labels/citations/{id}/$ref` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/labels/departments` | v1.0, beta | Application, Delegated |  | RecordsManagement.Read.All (Application) | Get-MgSecurityLabelDepartment, Get-MgBetaSecurityLabelDepartment |
| POST | `/security/labels/departments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSecurityLabelDepartment, New-MgBetaSecurityLabelDepartment |
| GET | `/security/labels/departments/{id}` | v1.0, beta | Application, Delegated |  | RecordsManagement.Read.All (Application) | Get-MgSecurityLabelDepartment, Get-MgBetaSecurityLabelDepartment |
| DELETE | `/security/labels/departments/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaSecurityLabelDepartment |
| DELETE | `/security/labels/departments/{id}/$ref` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/labels/filePlanReferences` | v1.0, beta | Application, Delegated |  | RecordsManagement.Read.All (Application) | Get-MgSecurityLabelFilePlanReference, Get-MgBetaSecurityLabelFilePlanReference |
| POST | `/security/labels/filePlanReferences` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSecurityLabelFilePlanReference, New-MgBetaSecurityLabelFilePlanReference |
| GET | `/security/labels/filePlanReferences/{id}` | v1.0, beta | Application, Delegated |  | RecordsManagement.Read.All (Application) | Get-MgSecurityLabelFilePlanReference, Get-MgBetaSecurityLabelFilePlanReference |
| DELETE | `/security/labels/filePlanReferences/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaSecurityLabelFilePlanReference |
| DELETE | `/security/labels/filePlanReferences/{id}/$ref` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/labels/retentionLabels` | v1.0, beta | Delegated | Delegated |  | Get-MgSecurityLabelRetentionLabel, Get-MgBetaSecurityLabelRetentionLabel |
| POST | `/security/labels/retentionLabels` | v1.0, beta | Delegated | Delegated |  | New-MgSecurityLabelRetentionLabel, New-MgBetaSecurityLabelRetentionLabel |
| GET | `/security/labels/retentionLabels/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgSecurityLabelRetentionLabel, Get-MgBetaSecurityLabelRetentionLabel |
| PATCH | `/security/labels/retentionLabels/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgSecurityLabelRetentionLabel, Update-MgBetaSecurityLabelRetentionLabel |
| DELETE | `/security/labels/retentionLabels/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgSecurityLabelRetentionLabel, Remove-MgBetaSecurityLabelRetentionLabel |
| GET | `/security/labels/retentionLabels/{id}/descriptors/authorityTemplate` | v1.0, beta | Application, Delegated |  | RecordsManagement.Read.All (Application) | Get-MgSecurityLabelRetentionLabelDescriptorAuthorityTemplate, Get-MgBetaSecurityLabelRetentionLabelDescriptorAuthorityTemplate |
| DELETE | `/security/labels/retentionLabels/{id}/descriptors/authorityTemplate` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/security/labels/retentionLabels/{id}/descriptors/authorityTemplate/$ref` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/labels/retentionLabels/{id}/descriptors/categoryTemplate` | v1.0, beta | Application, Delegated |  | RecordsManagement.Read.All (Application) | Get-MgSecurityLabelRetentionLabelDescriptorCategoryTemplate, Get-MgBetaSecurityLabelRetentionLabelDescriptorCategoryTemplate |
| DELETE | `/security/labels/retentionLabels/{id}/descriptors/categoryTemplate` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/security/labels/retentionLabels/{id}/descriptors/categoryTemplate/$ref` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/labels/retentionLabels/{id}/descriptors/citationTemplate` | v1.0, beta | Application, Delegated |  | RecordsManagement.Read.All (Application) | Get-MgSecurityLabelRetentionLabelDescriptorCitationTemplate, Get-MgBetaSecurityLabelRetentionLabelDescriptorCitationTemplate |
| DELETE | `/security/labels/retentionLabels/{id}/descriptors/citationTemplate` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/security/labels/retentionLabels/{id}/descriptors/citationTemplate/$ref` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/labels/retentionLabels/{id}/descriptors/departmentTemplate` | v1.0, beta | Application, Delegated |  | RecordsManagement.Read.All (Application) | Get-MgSecurityLabelRetentionLabelDescriptorDepartmentTemplate, Get-MgBetaSecurityLabelRetentionLabelDescriptorDepartmentTemplate |
| DELETE | `/security/labels/retentionLabels/{id}/descriptors/departmentTemplate` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/security/labels/retentionLabels/{id}/descriptors/departmentTemplate/$ref` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/labels/retentionLabels/{id}/descriptors/filePlanReferenceTemplate` | v1.0, beta | Application, Delegated |  | RecordsManagement.Read.All (Application) | Get-MgSecurityLabelRetentionLabelDescriptorFilePlanReferenceTemplate, Get-MgBetaSecurityLabelRetentionLabelDescriptorFilePlanReferenceTemplate |
| DELETE | `/security/labels/retentionLabels/{id}/descriptors/filePlanReferenceTemplate` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/security/labels/retentionLabels/{id}/descriptors/filePlanReferenceTemplate/$ref` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/security/labels/retentionlabels/{id}/eventtype` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/labels/retentionLabels/{id}/eventType` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/security/labels/retentionLabels/{id}/eventType` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/security/labels/retentionLabels/{id}/eventType/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/triggers/retentionEvents` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityTriggerRetentionEvent, Get-MgBetaSecurityTriggerRetentionEvent |
| POST | `/security/triggers/retentionEvents` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSecurityTriggerRetentionEvent, New-MgBetaSecurityTriggerRetentionEvent |
| GET | `/security/triggers/retentionEvents/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityTriggerRetentionEvent, Get-MgBetaSecurityTriggerRetentionEvent |
| DELETE | `/security/triggers/retentionEvents/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSecurityTriggerRetentionEvent, Remove-MgBetaSecurityTriggerRetentionEvent |
| GET | `/security/triggers/retentionEvents/{id}/labels/{id}` | v1.0, beta | Delegated |  | RecordsManagement.Read.All (Delegated) |  |
| DELETE | `/security/triggers/retentionevents/{id}/retentioneventtype` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/triggers/retentionEvents/{id}/retentionEventType` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityTriggerRetentionEventType, Get-MgBetaSecurityTriggerRetentionEventType |
| PATCH | `/security/triggers/retentionEvents/{id}/retentionEventType` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/security/triggers/retentionEvents/{id}/retentionEventType/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/triggerTypes/retentionEventTypes` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityTriggerTypeRetentionEventType, Get-MgBetaSecurityTriggerTypeRetentionEventType |
| POST | `/security/triggerTypes/retentionEventTypes` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSecurityTriggerTypeRetentionEventType, New-MgBetaSecurityTriggerTypeRetentionEventType |
| DELETE | `/security/triggertypes/retentioneventtypes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSecurityTriggerTypeRetentionEventType, Remove-MgBetaSecurityTriggerTypeRetentionEventType |
| GET | `/security/triggerTypes/retentionEventTypes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityTriggerTypeRetentionEventType, Get-MgBetaSecurityTriggerTypeRetentionEventType |
| PATCH | `/security/triggerTypes/retentionEventTypes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSecurityTriggerTypeRetentionEventType, Update-MgBetaSecurityTriggerTypeRetentionEventType |
| DELETE | `/security/triggerTypes/retentionEventTypes/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [authorityTemplate](https://learn.microsoft.com/graph/api/resources/security-authoritytemplate?view=graph-rest-1.0)
- [categoryTemplate](https://learn.microsoft.com/graph/api/resources/security-categorytemplate?view=graph-rest-1.0)
- [citationTemplate](https://learn.microsoft.com/graph/api/resources/security-citationtemplate?view=graph-rest-1.0)
- [departmentTemplate](https://learn.microsoft.com/graph/api/resources/security-departmenttemplate?view=graph-rest-1.0)
- [dispositionReviewStage](https://learn.microsoft.com/graph/api/resources/security-dispositionreviewstage?view=graph-rest-1.0)
- [eventQuery](https://learn.microsoft.com/graph/api/resources/security-eventquery?view=graph-rest-1.0)
- [filePlanDescriptor](https://learn.microsoft.com/graph/api/resources/security-fileplandescriptor?view=graph-rest-1.0)
- [filePlanReferenceTemplate](https://learn.microsoft.com/graph/api/resources/security-fileplanreferencetemplate?view=graph-rest-1.0)
- [retentionDuration](https://learn.microsoft.com/graph/api/resources/security-retentionduration?view=graph-rest-1.0)
- [retentionEvent](https://learn.microsoft.com/graph/api/resources/security-retentionevent?view=graph-rest-1.0)
- [retentionEventType](https://learn.microsoft.com/graph/api/resources/security-retentioneventtype?view=graph-rest-1.0)
- [retentionLabel](https://learn.microsoft.com/graph/api/resources/security-retentionlabel?view=graph-rest-1.0)
- [subcategoryTemplate](https://learn.microsoft.com/graph/api/resources/security-subcategorytemplate?view=graph-rest-1.0)
