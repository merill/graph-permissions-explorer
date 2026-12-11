# EduAssignments.ReadBasic

> Allows the app to read assignments without grades on behalf of the user.

Source: https://graphpermissions.merill.net/permission/EduAssignments.ReadBasic.html
Data checked: 2026-12-11

## Permission types


### Delegated

- Display name: Read users' class assignments without grades
- Description: Allows the app to read assignments without grades on behalf of the user.
- ID: c0b0103b-c053-4b2e-9973-9f3a544ec9b8
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (28)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/education/classes/{id}/assignmentCategories` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassAssignmentCategory, Get-MgBetaEducationClassAssignmentCategory |
| GET | `/education/classes/{id}/assignmentCategories/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassAssignmentCategory, Get-MgBetaEducationClassAssignmentCategory |
| GET | `/education/classes/{id}/assignmentCategories/delta` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassAssignmentCategoryDelta, Get-MgBetaEducationClassAssignmentCategoryDelta |
| GET | `/education/classes/{id}/assignmentDefaults` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassAssignmentDefault, Get-MgBetaEducationClassAssignmentDefault |
| GET | `/education/classes/{id}/assignments` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassAssignment, Get-MgBetaEducationClassAssignment |
| GET | `/education/classes/{id}/assignments/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassAssignment, Get-MgBetaEducationClassAssignment |
| GET | `/education/classes/{id}/assignments/{id}/categories` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/education/classes/{id}/assignments/{id}/categories/delta` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/education/classes/{id}/assignments/{id}/resources` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassAssignmentResource, Get-MgBetaEducationClassAssignmentResource |
| GET | `/education/classes/{id}/assignments/{id}/resources/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassAssignmentResource, Get-MgBetaEducationClassAssignmentResource |
| GET | `/education/classes/{id}/assignments/{id}/resources/{id}/dependentResources` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassAssignmentResourceDependentResource, Get-MgBetaEducationClassAssignmentResourceDependentResource |
| GET | `/education/classes/{id}/assignments/{id}/rubric` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassAssignmentRubric, Get-MgBetaEducationClassAssignmentRubric |
| GET | `/education/classes/{id}/assignments/{id}/submissions` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaEducationClassAssignmentSubmission, Get-MgEducationClassAssignmentSubmission |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassAssignmentSubmission, Get-MgBetaEducationClassAssignmentSubmission |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/resources` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassAssignmentSubmissionResource, Get-MgBetaEducationClassAssignmentSubmissionResource |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/resources/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassAssignmentSubmissionResource, Get-MgBetaEducationClassAssignmentSubmissionResource |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/resources/{id}/dependentResources` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassAssignmentSubmissionResourceDependentResource, Get-MgBetaEducationClassAssignmentSubmissionResourceDependentResource |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/submittedResources` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassAssignmentSubmissionSubmittedResource, Get-MgBetaEducationClassAssignmentSubmissionSubmittedResource |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/submittedResources/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassAssignmentSubmissionSubmittedResource, Get-MgBetaEducationClassAssignmentSubmissionSubmittedResource |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/submittedresources/{id}/dependentresources` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassAssignmentSubmissionSubmittedResourceDependentResource, Get-MgBetaEducationClassAssignmentSubmissionSubmittedResourceDependentResource |
| GET | `/education/classes/{id}/assignments/delta` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassAssignmentDelta, Get-MgBetaEducationClassAssignmentDelta |
| GET | `/education/classes/{id}/assignmentSettings` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassAssignmentSetting, Get-MgBetaEducationClassAssignmentSetting |
| GET | `/education/classes/{id}/assignmentSettings/gradingSchemes/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassAssignmentSettingGradingScheme, Get-MgBetaEducationClassAssignmentSettingGradingScheme |
| GET | `/education/classes/{id}/members/{id}/assignments/delta` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/education/me/assignments` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationMeAssignment, Get-MgBetaEducationMeAssignment |
| GET | `/education/me/rubrics` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationMeRubric, Get-MgBetaEducationMeRubric |
| GET | `/education/me/rubrics/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationMeRubric, Get-MgBetaEducationMeRubric |
| GET | `/education/users/{id}/assignments` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationUserAssignment, Get-MgBetaEducationUserAssignment |

## Data it exposes

- [educationAssignment](https://learn.microsoft.com/graph/api/resources/educationassignment?view=graph-rest-1.0)
- [educationAssignmentDefaults](https://learn.microsoft.com/graph/api/resources/educationassignmentdefaults?view=graph-rest-1.0)
- [educationAssignmentResource](https://learn.microsoft.com/graph/api/resources/educationassignmentresource?view=graph-rest-1.0)
- [educationAssignmentSettings](https://learn.microsoft.com/graph/api/resources/educationassignmentsettings?view=graph-rest-1.0)
- [educationCategory](https://learn.microsoft.com/graph/api/resources/educationcategory?view=graph-rest-1.0)
- [educationClass](https://learn.microsoft.com/graph/api/resources/educationclass?view=graph-rest-1.0)
- [educationGradingScheme](https://learn.microsoft.com/graph/api/resources/educationgradingscheme?view=graph-rest-1.0)
- [educationOutcome](https://learn.microsoft.com/graph/api/resources/educationoutcome?view=graph-rest-1.0)
- [educationResource](https://learn.microsoft.com/graph/api/resources/educationresource?view=graph-rest-1.0)
- [educationRubric](https://learn.microsoft.com/graph/api/resources/educationrubric?view=graph-rest-1.0)
- [educationSpeakerProgressResource](https://learn.microsoft.com/graph/api/resources/educationspeakerprogressresource?view=graph-rest-1.0)
- [educationSubmission](https://learn.microsoft.com/graph/api/resources/educationsubmission?view=graph-rest-1.0)
- [educationSubmissionResource](https://learn.microsoft.com/graph/api/resources/educationsubmissionresource?view=graph-rest-1.0)
- [educationUser](https://learn.microsoft.com/graph/api/resources/educationuser?view=graph-rest-1.0)
