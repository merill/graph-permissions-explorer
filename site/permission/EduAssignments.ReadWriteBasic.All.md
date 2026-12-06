# EduAssignments.ReadWriteBasic.All

> Allows the app to create, read, update and delete all class assignments without grades for all users without a signed-in user.

Source: https://graphpermissions.merill.net/permission/EduAssignments.ReadWriteBasic.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Create, read, update and delete all class assignments without grades
- Description: Allows the app to create, read, update and delete all class assignments without grades for all users without a signed-in user.
- ID: f431cc63-a2de-48c4-8054-a34bc093af84
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (31)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/education/classes/{id}/assignmentCategories` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentCategory, Get-MgBetaEducationClassAssignmentCategory |
| GET | `/education/classes/{id}/assignmentCategories/{id}` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentCategory, Get-MgBetaEducationClassAssignmentCategory |
| GET | `/education/classes/{id}/assignmentCategories/delta` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentCategoryDelta, Get-MgBetaEducationClassAssignmentCategoryDelta |
| GET | `/education/classes/{id}/assignmentDefaults` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentDefault, Get-MgBetaEducationClassAssignmentDefault |
| GET | `/education/classes/{id}/assignments` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignment, Get-MgBetaEducationClassAssignment |
| POST | `/education/classes/{id}/assignments` | v1.0, beta | Application | Application |  | New-MgEducationClassAssignment, New-MgBetaEducationClassAssignment |
| GET | `/education/classes/{id}/assignments/{id}` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignment, Get-MgBetaEducationClassAssignment |
| PATCH | `/education/classes/{id}/assignments/{id}` | v1.0, beta | Application | Application |  | Update-MgEducationClassAssignment, Update-MgBetaEducationClassAssignment |
| DELETE | `/education/classes/{id}/assignments/{id}` | v1.0, beta | Application | Application |  | Remove-MgEducationClassAssignment, Remove-MgBetaEducationClassAssignment |
| GET | `/education/classes/{id}/assignments/{id}/categories` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) |  |
| GET | `/education/classes/{id}/assignments/{id}/categories/delta` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) |  |
| POST | `/education/classes/{id}/assignments/{id}/publish` | v1.0, beta | Application | Application |  | Publish-MgEducationClassAssignment, Publish-MgBetaEducationClassAssignment |
| GET | `/education/classes/{id}/assignments/{id}/resources` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentResource, Get-MgBetaEducationClassAssignmentResource |
| POST | `/education/classes/{id}/assignments/{id}/resources` | v1.0, beta | Application | Application |  | New-MgEducationClassAssignmentResource, New-MgBetaEducationClassAssignmentResource |
| GET | `/education/classes/{id}/assignments/{id}/resources/{id}` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentResource, Get-MgBetaEducationClassAssignmentResource |
| DELETE | `/education/classes/{id}/assignments/{id}/resources/{id}` | v1.0, beta | Application | Application |  | Remove-MgEducationClassAssignmentResource, Remove-MgBetaEducationClassAssignmentResource |
| GET | `/education/classes/{id}/assignments/{id}/resources/{id}/dependentResources` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentResourceDependentResource, Get-MgBetaEducationClassAssignmentResourceDependentResource |
| GET | `/education/classes/{id}/assignments/{id}/rubric` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentRubric, Get-MgBetaEducationClassAssignmentRubric |
| GET | `/education/classes/{id}/assignments/{id}/submissions` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgBetaEducationClassAssignmentSubmission, Get-MgEducationClassAssignmentSubmission |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentSubmission, Get-MgBetaEducationClassAssignmentSubmission |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/resources` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentSubmissionResource, Get-MgBetaEducationClassAssignmentSubmissionResource |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/resources/{id}` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentSubmissionResource, Get-MgBetaEducationClassAssignmentSubmissionResource |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/resources/{id}/dependentResources` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentSubmissionResourceDependentResource, Get-MgBetaEducationClassAssignmentSubmissionResourceDependentResource |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/submittedResources` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentSubmissionSubmittedResource, Get-MgBetaEducationClassAssignmentSubmissionSubmittedResource |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/submittedResources/{id}` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentSubmissionSubmittedResource, Get-MgBetaEducationClassAssignmentSubmissionSubmittedResource |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/submittedresources/{id}/dependentresources` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentSubmissionSubmittedResourceDependentResource, Get-MgBetaEducationClassAssignmentSubmissionSubmittedResourceDependentResource |
| GET | `/education/classes/{id}/assignments/delta` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentDelta, Get-MgBetaEducationClassAssignmentDelta |
| GET | `/education/classes/{id}/assignmentSettings` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentSetting, Get-MgBetaEducationClassAssignmentSetting |
| GET | `/education/classes/{id}/members/{id}/assignments/delta` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) |  |
| GET | `/education/me/assignments` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationMeAssignment, Get-MgBetaEducationMeAssignment |
| GET | `/education/users/{id}/assignments` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationUserAssignment, Get-MgBetaEducationUserAssignment |

## Data it exposes

- [educationAssignment](https://learn.microsoft.com/graph/api/resources/educationassignment?view=graph-rest-1.0)
- [educationAssignmentClassRecipient](https://learn.microsoft.com/graph/api/resources/educationassignmentclassrecipient?view=graph-rest-1.0)
- [educationAssignmentDefaults](https://learn.microsoft.com/graph/api/resources/educationassignmentdefaults?view=graph-rest-1.0)
- [educationAssignmentGradeType](https://learn.microsoft.com/graph/api/resources/educationassignmentgradetype?view=graph-rest-1.0)
- [educationAssignmentRecipient](https://learn.microsoft.com/graph/api/resources/educationassignmentrecipient?view=graph-rest-1.0)
- [educationAssignmentResource](https://learn.microsoft.com/graph/api/resources/educationassignmentresource?view=graph-rest-1.0)
- [educationAssignmentSettings](https://learn.microsoft.com/graph/api/resources/educationassignmentsettings?view=graph-rest-1.0)
- [educationCategory](https://learn.microsoft.com/graph/api/resources/educationcategory?view=graph-rest-1.0)
- [educationClass](https://learn.microsoft.com/graph/api/resources/educationclass?view=graph-rest-1.0)
- [educationExcelResource](https://learn.microsoft.com/graph/api/resources/educationexcelresource?view=graph-rest-1.0)
- [educationExternalResource](https://learn.microsoft.com/graph/api/resources/educationexternalresource?view=graph-rest-1.0)
- [educationFileResource](https://learn.microsoft.com/graph/api/resources/educationfileresource?view=graph-rest-1.0)
- [educationLinkResource](https://learn.microsoft.com/graph/api/resources/educationlinkresource?view=graph-rest-1.0)
- [educationMediaResource](https://learn.microsoft.com/graph/api/resources/educationmediaresource?view=graph-rest-1.0)
- [educationOutcome](https://learn.microsoft.com/graph/api/resources/educationoutcome?view=graph-rest-1.0)
- [educationPowerPointResource](https://learn.microsoft.com/graph/api/resources/educationpowerpointresource?view=graph-rest-1.0)
- [educationResource](https://learn.microsoft.com/graph/api/resources/educationresource?view=graph-rest-1.0)
- [educationRubric](https://learn.microsoft.com/graph/api/resources/educationrubric?view=graph-rest-1.0)
- [educationSpeakerProgressResource](https://learn.microsoft.com/graph/api/resources/educationspeakerprogressresource?view=graph-rest-1.0)
- [educationSubmission](https://learn.microsoft.com/graph/api/resources/educationsubmission?view=graph-rest-1.0)
- [educationSubmissionResource](https://learn.microsoft.com/graph/api/resources/educationsubmissionresource?view=graph-rest-1.0)
- [educationTeamsAppResource](https://learn.microsoft.com/graph/api/resources/educationteamsappresource?view=graph-rest-1.0)
- [educationUser](https://learn.microsoft.com/graph/api/resources/educationuser?view=graph-rest-1.0)
- [educationWordResource](https://learn.microsoft.com/graph/api/resources/educationwordresource?view=graph-rest-1.0)
