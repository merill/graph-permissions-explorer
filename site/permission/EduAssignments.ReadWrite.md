# EduAssignments.ReadWrite

> Allows the app to read and write assignments and their grades on behalf of the user.

Source: https://graphpermissions.merill.net/permission/EduAssignments.ReadWrite.html
Data checked: 2026-12-09

## Permission types


### Delegated

- Display name: Read and write users' class assignments and their grades
- Description: Allows the app to read and write assignments and their grades on behalf of the user.
- ID: 2f233e90-164b-4501-8bce-31af2559a2d3
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (80)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/education/classes/{id}/assignmentCategories` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) | Get-MgEducationClassAssignmentCategory, Get-MgBetaEducationClassAssignmentCategory |
| POST | `/education/classes/{id}/assignmentCategories` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | New-MgEducationClassAssignmentCategory, New-MgBetaEducationClassAssignmentCategory |
| GET | `/education/classes/{id}/assignmentCategories/{id}` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) | Get-MgEducationClassAssignmentCategory, Get-MgBetaEducationClassAssignmentCategory |
| DELETE | `/education/classes/{id}/assignmentCategories/{id}` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | Remove-MgEducationClassAssignmentCategory, Remove-MgBetaEducationClassAssignmentCategory |
| GET | `/education/classes/{id}/assignmentCategories/delta` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) | Get-MgEducationClassAssignmentCategoryDelta, Get-MgBetaEducationClassAssignmentCategoryDelta |
| GET | `/education/classes/{id}/assignmentDefaults` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) | Get-MgEducationClassAssignmentDefault, Get-MgBetaEducationClassAssignmentDefault |
| PATCH | `/education/classes/{id}/assignmentDefaults` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | Update-MgEducationClassAssignmentDefault, Update-MgBetaEducationClassAssignmentDefault |
| GET | `/education/classes/{id}/assignments` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) | Get-MgEducationClassAssignment, Get-MgBetaEducationClassAssignment |
| POST | `/education/classes/{id}/assignments` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | New-MgEducationClassAssignment, New-MgBetaEducationClassAssignment |
| GET | `/education/classes/{id}/assignments/{id}` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) | Get-MgEducationClassAssignment, Get-MgBetaEducationClassAssignment |
| PATCH | `/education/classes/{id}/assignments/{id}` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | Update-MgEducationClassAssignment, Update-MgBetaEducationClassAssignment |
| DELETE | `/education/classes/{id}/assignments/{id}` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | Remove-MgEducationClassAssignment, Remove-MgBetaEducationClassAssignment |
| POST | `/education/classes/{id}/assignments/{id}/activate` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | Initialize-MgEducationClassAssignment, Initialize-MgBetaEducationClassAssignment |
| GET | `/education/classes/{id}/assignments/{id}/categories` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) |  |
| POST | `/education/classes/{id}/assignments/{id}/categories` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) |  |
| DELETE | `/education/classes/{id}/assignments/{id}/categories/{id}` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) |  |
| DELETE | `/education/classes/{id}/assignments/{id}/categories/{id}/$ref` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | Remove-MgEducationClassAssignmentCategoryEducationCategoryByRef, Remove-MgBetaEducationClassAssignmentCategoryEducationCategoryByRef |
| POST | `/education/classes/{id}/assignments/{id}/categories/$ref` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | New-MgEducationClassAssignmentCategoryByRef, New-MgBetaEducationClassAssignmentCategoryByRef |
| GET | `/education/classes/{id}/assignments/{id}/categories/delta` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) |  |
| POST | `/education/classes/{id}/assignments/{id}/deactivate` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | Invoke-MgDeactivateEducationClassAssignment, Invoke-MgBetaDeactivateEducationClassAssignment |
| PUT | `/education/classes/{id}/assignments/{id}/gradingCategory/$ref` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) |  |
| DELETE | `/education/classes/{id}/assignments/{id}/gradingCategory/$ref` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) |  |
| PUT | `/education/classes/{id}/assignments/{id}/gradingScheme/$ref` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) |  |
| POST | `/education/classes/{id}/assignments/{id}/publish` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | Publish-MgEducationClassAssignment, Publish-MgBetaEducationClassAssignment |
| GET | `/education/classes/{id}/assignments/{id}/resources` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) | Get-MgEducationClassAssignmentResource, Get-MgBetaEducationClassAssignmentResource |
| POST | `/education/classes/{id}/assignments/{id}/resources` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | New-MgEducationClassAssignmentResource, New-MgBetaEducationClassAssignmentResource |
| GET | `/education/classes/{id}/assignments/{id}/resources/{id}` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) | Get-MgEducationClassAssignmentResource, Get-MgBetaEducationClassAssignmentResource |
| DELETE | `/education/classes/{id}/assignments/{id}/resources/{id}` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | Remove-MgEducationClassAssignmentResource, Remove-MgBetaEducationClassAssignmentResource |
| POST | `/education/classes/{id}/assignments/{id}/resources/{id}/dependentresources` | v1.0, beta | Delegated | Delegated |  | New-MgEducationClassAssignmentResourceDependentResource, New-MgBetaEducationClassAssignmentResourceDependentResource |
| GET | `/education/classes/{id}/assignments/{id}/resources/{id}/dependentResources` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassAssignmentResourceDependentResource, Get-MgBetaEducationClassAssignmentResourceDependentResource |
| DELETE | `/education/classes/{id}/assignments/{id}/resources/{id}/dependentresources/{id}` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | Remove-MgEducationClassAssignmentResourceDependentResource, Remove-MgBetaEducationClassAssignmentResourceDependentResource |
| GET | `/education/classes/{id}/assignments/{id}/rubric` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) | Get-MgEducationClassAssignmentRubric, Get-MgBetaEducationClassAssignmentRubric |
| PUT | `/education/classes/{id}/assignments/{id}/rubric` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) |  |
| PATCH | `/education/classes/{id}/assignments/{id}/rubric` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | Update-MgEducationClassAssignmentRubric, Update-MgBetaEducationClassAssignmentRubric |
| DELETE | `/education/classes/{id}/assignments/{id}/rubric` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | Remove-MgEducationClassAssignmentRubric, Remove-MgBetaEducationClassAssignmentRubric |
| PUT | `/education/classes/{id}/assignments/{id}/rubric/$ref` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | Set-MgEducationClassAssignmentRubricByRef, Set-MgBetaEducationClassAssignmentRubricByRef |
| DELETE | `/education/classes/{id}/assignments/{id}/rubric/$ref` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | Remove-MgEducationClassAssignmentRubricByRef, Remove-MgBetaEducationClassAssignmentRubricByRef |
| POST | `/education/classes/{id}/assignments/{id}/setUpFeedbackResourcesFolder` | v1.0, beta | Delegated | Delegated |  | Set-MgEducationClassAssignmentUpFeedbackResourceFolder, Set-MgBetaEducationClassAssignmentUpFeedbackResourceFolder |
| POST | `/education/classes/{id}/assignments/{id}/setUpResourcesFolder` | v1.0, beta | Delegated | Delegated |  | Set-MgEducationClassAssignmentUpResourceFolder, Set-MgBetaEducationClassAssignmentUpResourceFolder |
| GET | `/education/classes/{id}/assignments/{id}/submissions` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) | Get-MgBetaEducationClassAssignmentSubmission, Get-MgEducationClassAssignmentSubmission |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) | Get-MgEducationClassAssignmentSubmission, Get-MgBetaEducationClassAssignmentSubmission |
| POST | `/education/classes/{id}/assignments/{id}/submissions/{id}/excuse` | v1.0, beta | Delegated | Delegated |  | Invoke-MgExcuseEducationClassAssignmentSubmission, Invoke-MgBetaExcuseEducationClassAssignmentSubmission |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/outcomes` | v1.0, beta | Delegated |  | EduAssignments.Read (Delegated) | Get-MgEducationClassAssignmentSubmissionOutcome, Get-MgBetaEducationClassAssignmentSubmissionOutcome |
| POST | `/education/classes/{id}/assignments/{id}/submissions/{id}/outcomes` | v1.0, beta | Delegated | Delegated |  | New-MgEducationClassAssignmentSubmissionOutcome, New-MgBetaEducationClassAssignmentSubmissionOutcome |
| PATCH | `/education/classes/{id}/assignments/{id}/submissions/{id}/outcomes/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgEducationClassAssignmentSubmissionOutcome, Update-MgBetaEducationClassAssignmentSubmissionOutcome |
| DELETE | `/education/classes/{id}/assignments/{id}/submissions/{id}/outcomes/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgEducationClassAssignmentSubmissionOutcome, Remove-MgBetaEducationClassAssignmentSubmissionOutcome |
| POST | `/education/classes/{id}/assignments/{id}/submissions/{id}/reassign` | v1.0, beta | Delegated | Delegated |  | Invoke-MgReassignEducationClassAssignmentSubmission, Invoke-MgBetaReassignEducationClassAssignmentSubmission |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/resources` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) | Get-MgEducationClassAssignmentSubmissionResource, Get-MgBetaEducationClassAssignmentSubmissionResource |
| POST | `/education/classes/{id}/assignments/{id}/submissions/{id}/resources` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | New-MgEducationClassAssignmentSubmissionResource, New-MgBetaEducationClassAssignmentSubmissionResource |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/resources/{id}` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) | Get-MgEducationClassAssignmentSubmissionResource, Get-MgBetaEducationClassAssignmentSubmissionResource |
| DELETE | `/education/classes/{id}/assignments/{id}/submissions/{id}/resources/{id}` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | Remove-MgEducationClassAssignmentSubmissionResource, Remove-MgBetaEducationClassAssignmentSubmissionResource |
| POST | `/education/classes/{id}/assignments/{id}/submissions/{id}/resources/{id}/dependentresources` | v1.0, beta | Delegated | Delegated |  | New-MgEducationClassAssignmentSubmissionResourceDependentResource, New-MgBetaEducationClassAssignmentSubmissionResourceDependentResource |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/resources/{id}/dependentResources` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassAssignmentSubmissionResourceDependentResource, Get-MgBetaEducationClassAssignmentSubmissionResourceDependentResource |
| DELETE | `/education/classes/{id}/assignments/{id}/submissions/{id}/resources/{id}/dependentresources/{id}` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | Remove-MgEducationClassAssignmentSubmissionResourceDependentResource, Remove-MgBetaEducationClassAssignmentSubmissionResourceDependentResource |
| POST | `/education/classes/{id}/assignments/{id}/submissions/{id}/return` | v1.0, beta | Delegated | Delegated |  | Invoke-MgReturnEducationClassAssignmentSubmission, Invoke-MgBetaReturnEducationClassAssignmentSubmission |
| POST | `/education/classes/{id}/assignments/{id}/submissions/{id}/setUpResourcesFolder` | v1.0, beta | Delegated | Delegated |  | Set-MgEducationClassAssignmentSubmissionUpResourceFolder, Set-MgBetaEducationClassAssignmentSubmissionUpResourceFolder |
| POST | `/education/classes/{id}/assignments/{id}/submissions/{id}/submit` | v1.0, beta | Delegated | Delegated |  | Submit-MgEducationClassAssignmentSubmission, Submit-MgBetaEducationClassAssignmentSubmission |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/submittedResources` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) | Get-MgEducationClassAssignmentSubmissionSubmittedResource, Get-MgBetaEducationClassAssignmentSubmissionSubmittedResource |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/submittedResources/{id}` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) | Get-MgEducationClassAssignmentSubmissionSubmittedResource, Get-MgBetaEducationClassAssignmentSubmissionSubmittedResource |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/submittedresources/{id}/dependentresources` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) | Get-MgEducationClassAssignmentSubmissionSubmittedResourceDependentResource, Get-MgBetaEducationClassAssignmentSubmissionSubmittedResourceDependentResource |
| POST | `/education/classes/{id}/assignments/{id}/submissions/{id}/unsubmit` | v1.0, beta | Delegated | Delegated |  | Invoke-MgUnsubmitEducationClassAssignmentSubmission, Invoke-MgBetaUnsubmitEducationClassAssignmentSubmission |
| GET | `/education/classes/{id}/assignments/delta` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) | Get-MgEducationClassAssignmentDelta, Get-MgBetaEducationClassAssignmentDelta |
| GET | `/education/classes/{id}/assignmentSettings` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) | Get-MgEducationClassAssignmentSetting, Get-MgBetaEducationClassAssignmentSetting |
| PATCH | `/education/classes/{id}/assignmentSettings` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | Update-MgEducationClassAssignmentSetting, Update-MgBetaEducationClassAssignmentSetting |
| PUT | `/education/classes/{id}/assignmentSettings/defaultGradingScheme/$ref` | v1.0 | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) |  |
| PATCH | `/education/classes/{id}/assignmentSettings/gradingCategories/{id}` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | Update-MgEducationClassAssignmentSettingGradingCategory, Update-MgBetaEducationClassAssignmentSettingGradingCategory |
| PATCH | `/education/classes/{id}/assignmentsettings/gradingschemes` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) |  |
| POST | `/education/classes/{id}/assignmentSettings/gradingSchemes` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | New-MgEducationClassAssignmentSettingGradingScheme, New-MgBetaEducationClassAssignmentSettingGradingScheme |
| GET | `/education/classes/{id}/assignmentSettings/gradingSchemes/{id}` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) | Get-MgEducationClassAssignmentSettingGradingScheme, Get-MgBetaEducationClassAssignmentSettingGradingScheme |
| PATCH | `/education/classes/{id}/assignmentSettings/gradingSchemes/{id}` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | Update-MgEducationClassAssignmentSettingGradingScheme, Update-MgBetaEducationClassAssignmentSettingGradingScheme |
| DELETE | `/education/classes/{id}/assignmentSettings/gradingSchemes/{id}` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | Remove-MgEducationClassAssignmentSettingGradingScheme, Remove-MgBetaEducationClassAssignmentSettingGradingScheme |
| GET | `/education/classes/{id}/getRecentlyModifiedSubmissions` | v1.0, beta | Delegated |  | EduAssignments.Read (Delegated) | Get-MgEducationClassRecentlyModifiedSubmission, Get-MgBetaEducationClassRecentlyModifiedSubmission |
| GET | `/education/classes/{id}/members/{id}/assignments/delta` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) |  |
| GET | `/education/me/assignments` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) | Get-MgEducationMeAssignment, Get-MgBetaEducationMeAssignment |
| GET | `/education/me/rubrics` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) | Get-MgEducationMeRubric, Get-MgBetaEducationMeRubric |
| POST | `/education/me/rubrics` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | New-MgEducationMeRubric, New-MgBetaEducationMeRubric |
| GET | `/education/me/rubrics/{id}` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) | Get-MgEducationMeRubric, Get-MgBetaEducationMeRubric |
| PATCH | `/education/me/rubrics/{id}` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | Update-MgEducationMeRubric, Update-MgBetaEducationMeRubric |
| DELETE | `/education/me/rubrics/{id}` | v1.0, beta | Delegated |  | EduAssignments.ReadWriteBasic (Delegated) | Remove-MgEducationMeRubric, Remove-MgBetaEducationMeRubric |
| GET | `/education/users/{id}/assignments` | v1.0, beta | Delegated |  | EduAssignments.ReadBasic (Delegated) | Get-MgEducationUserAssignment, Get-MgBetaEducationUserAssignment |

## Data it exposes

- [educationAssignment](https://learn.microsoft.com/graph/api/resources/educationassignment?view=graph-rest-1.0)
- [educationAssignmentClassRecipient](https://learn.microsoft.com/graph/api/resources/educationassignmentclassrecipient?view=graph-rest-1.0)
- [educationAssignmentDefaults](https://learn.microsoft.com/graph/api/resources/educationassignmentdefaults?view=graph-rest-1.0)
- [educationAssignmentGradeType](https://learn.microsoft.com/graph/api/resources/educationassignmentgradetype?view=graph-rest-1.0)
- [educationAssignmentPointsGradeType](https://learn.microsoft.com/graph/api/resources/educationassignmentpointsgradetype?view=graph-rest-1.0)
- [educationAssignmentRecipient](https://learn.microsoft.com/graph/api/resources/educationassignmentrecipient?view=graph-rest-1.0)
- [educationAssignmentResource](https://learn.microsoft.com/graph/api/resources/educationassignmentresource?view=graph-rest-1.0)
- [educationAssignmentSettings](https://learn.microsoft.com/graph/api/resources/educationassignmentsettings?view=graph-rest-1.0)
- [educationCategory](https://learn.microsoft.com/graph/api/resources/educationcategory?view=graph-rest-1.0)
- [educationClass](https://learn.microsoft.com/graph/api/resources/educationclass?view=graph-rest-1.0)
- [educationExcelResource](https://learn.microsoft.com/graph/api/resources/educationexcelresource?view=graph-rest-1.0)
- [educationExternalResource](https://learn.microsoft.com/graph/api/resources/educationexternalresource?view=graph-rest-1.0)
- [educationFeedbackResourceOutcome](https://learn.microsoft.com/graph/api/resources/educationfeedbackresourceoutcome?view=graph-rest-1.0)
- [educationFileResource](https://learn.microsoft.com/graph/api/resources/educationfileresource?view=graph-rest-1.0)
- [educationGradingCategory](https://learn.microsoft.com/graph/api/resources/educationgradingcategory?view=graph-rest-1.0)
- [educationGradingScheme](https://learn.microsoft.com/graph/api/resources/educationgradingscheme?view=graph-rest-1.0)
- [educationGradingSchemeGrade](https://learn.microsoft.com/graph/api/resources/educationgradingschemegrade?view=graph-rest-1.0)
- [educationLinkResource](https://learn.microsoft.com/graph/api/resources/educationlinkresource?view=graph-rest-1.0)
- [educationMediaResource](https://learn.microsoft.com/graph/api/resources/educationmediaresource?view=graph-rest-1.0)
- [educationOutcome](https://learn.microsoft.com/graph/api/resources/educationoutcome?view=graph-rest-1.0)
- [educationPointsOutcome](https://learn.microsoft.com/graph/api/resources/educationpointsoutcome?view=graph-rest-1.0)
- [educationPowerPointResource](https://learn.microsoft.com/graph/api/resources/educationpowerpointresource?view=graph-rest-1.0)
- [educationResource](https://learn.microsoft.com/graph/api/resources/educationresource?view=graph-rest-1.0)
- [educationRubric](https://learn.microsoft.com/graph/api/resources/educationrubric?view=graph-rest-1.0)
- [educationRubricOutcome](https://learn.microsoft.com/graph/api/resources/educationrubricoutcome?view=graph-rest-1.0)
- [educationSpeakerProgressResource](https://learn.microsoft.com/graph/api/resources/educationspeakerprogressresource?view=graph-rest-1.0)
- [educationSubmission](https://learn.microsoft.com/graph/api/resources/educationsubmission?view=graph-rest-1.0)
- [educationSubmissionResource](https://learn.microsoft.com/graph/api/resources/educationsubmissionresource?view=graph-rest-1.0)
- [educationTeamsAppResource](https://learn.microsoft.com/graph/api/resources/educationteamsappresource?view=graph-rest-1.0)
- [educationUser](https://learn.microsoft.com/graph/api/resources/educationuser?view=graph-rest-1.0)
- [educationWordResource](https://learn.microsoft.com/graph/api/resources/educationwordresource?view=graph-rest-1.0)
