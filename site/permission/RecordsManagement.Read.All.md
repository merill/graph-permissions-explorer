# RecordsManagement.Read.All

> Allows the application to read any data from Records Management, such as configuration, labels, and policies on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/RecordsManagement.Read.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read Records Management configuration, labels and policies
- Description: Allows the application to read any data from Records Management, such as configuration, labels, and policies without the signed in user.
- ID: ac3a2b8e-03a3-4da9-9ce0-cbe28bf1accd
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Records Management configuration, labels, and policies
- Description: Allows the application to read any data from Records Management, such as configuration, labels, and policies on behalf of the signed-in user.
- ID: 07f995eb-fc67-4522-ad66-2b8ca8ea3efd
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (26)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/labels/authorities` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityLabelAuthority, Get-MgBetaSecurityLabelAuthority |
| GET | `/security/labels/authorities/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityLabelAuthority, Get-MgBetaSecurityLabelAuthority |
| GET | `/security/labels/categories` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityLabelCategory, Get-MgBetaSecurityLabelCategory |
| GET | `/security/labels/categories/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityLabelCategory, Get-MgBetaSecurityLabelCategory |
| GET | `/security/labels/categories/{id}/subcategories` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityLabelCategorySubcategory, Get-MgBetaSecurityLabelCategorySubcategory |
| GET | `/security/labels/categories/{id}/subcategories/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityLabelCategorySubcategory, Get-MgBetaSecurityLabelCategorySubcategory |
| GET | `/security/labels/citations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityLabelCitation, Get-MgBetaSecurityLabelCitation |
| GET | `/security/labels/citations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityLabelCitation, Get-MgBetaSecurityLabelCitation |
| GET | `/security/labels/departments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityLabelDepartment, Get-MgBetaSecurityLabelDepartment |
| GET | `/security/labels/departments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityLabelDepartment, Get-MgBetaSecurityLabelDepartment |
| GET | `/security/labels/filePlanReferences` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityLabelFilePlanReference, Get-MgBetaSecurityLabelFilePlanReference |
| GET | `/security/labels/filePlanReferences/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityLabelFilePlanReference, Get-MgBetaSecurityLabelFilePlanReference |
| GET | `/security/labels/retentionLabels` | v1.0, beta | Delegated | Delegated |  | Get-MgSecurityLabelRetentionLabel, Get-MgBetaSecurityLabelRetentionLabel |
| GET | `/security/labels/retentionLabels/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgSecurityLabelRetentionLabel, Get-MgBetaSecurityLabelRetentionLabel |
| GET | `/security/labels/retentionLabels/{id}/descriptors/authorityTemplate` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityLabelRetentionLabelDescriptorAuthorityTemplate, Get-MgBetaSecurityLabelRetentionLabelDescriptorAuthorityTemplate |
| GET | `/security/labels/retentionLabels/{id}/descriptors/categoryTemplate` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityLabelRetentionLabelDescriptorCategoryTemplate, Get-MgBetaSecurityLabelRetentionLabelDescriptorCategoryTemplate |
| GET | `/security/labels/retentionLabels/{id}/descriptors/citationTemplate` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityLabelRetentionLabelDescriptorCitationTemplate, Get-MgBetaSecurityLabelRetentionLabelDescriptorCitationTemplate |
| GET | `/security/labels/retentionLabels/{id}/descriptors/departmentTemplate` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityLabelRetentionLabelDescriptorDepartmentTemplate, Get-MgBetaSecurityLabelRetentionLabelDescriptorDepartmentTemplate |
| GET | `/security/labels/retentionLabels/{id}/descriptors/filePlanReferenceTemplate` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityLabelRetentionLabelDescriptorFilePlanReferenceTemplate, Get-MgBetaSecurityLabelRetentionLabelDescriptorFilePlanReferenceTemplate |
| GET | `/security/labels/retentionLabels/{id}/eventType` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/triggers/retentionEvents` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityTriggerRetentionEvent, Get-MgBetaSecurityTriggerRetentionEvent |
| GET | `/security/triggers/retentionEvents/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityTriggerRetentionEvent, Get-MgBetaSecurityTriggerRetentionEvent |
| GET | `/security/triggers/retentionEvents/{id}/labels/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/security/triggers/retentionEvents/{id}/retentionEventType` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityTriggerRetentionEventType, Get-MgBetaSecurityTriggerRetentionEventType |
| GET | `/security/triggerTypes/retentionEventTypes` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityTriggerTypeRetentionEventType, Get-MgBetaSecurityTriggerTypeRetentionEventType |
| GET | `/security/triggerTypes/retentionEventTypes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityTriggerTypeRetentionEventType, Get-MgBetaSecurityTriggerTypeRetentionEventType |

## Data it exposes

- [authorityTemplate](https://learn.microsoft.com/graph/api/resources/security-authoritytemplate?view=graph-rest-1.0)
- [categoryTemplate](https://learn.microsoft.com/graph/api/resources/security-categorytemplate?view=graph-rest-1.0)
- [citationTemplate](https://learn.microsoft.com/graph/api/resources/security-citationtemplate?view=graph-rest-1.0)
- [departmentTemplate](https://learn.microsoft.com/graph/api/resources/security-departmenttemplate?view=graph-rest-1.0)
- [filePlanReferenceTemplate](https://learn.microsoft.com/graph/api/resources/security-fileplanreferencetemplate?view=graph-rest-1.0)
- [retentionEvent](https://learn.microsoft.com/graph/api/resources/security-retentionevent?view=graph-rest-1.0)
- [retentionEventType](https://learn.microsoft.com/graph/api/resources/security-retentioneventtype?view=graph-rest-1.0)
- [retentionLabel](https://learn.microsoft.com/graph/api/resources/security-retentionlabel?view=graph-rest-1.0)
- [subcategoryTemplate](https://learn.microsoft.com/graph/api/resources/security-subcategorytemplate?view=graph-rest-1.0)
