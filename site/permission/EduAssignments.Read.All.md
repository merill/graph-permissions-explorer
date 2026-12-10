# EduAssignments.Read.All

> Allows the app to read all class assignments with grades for all users without a signed-in user.

Source: https://graphpermissions.merill.net/permission/EduAssignments.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all class assignments with grades
- Description: Allows the app to read all class assignments with grades for all users without a signed-in user.
- ID: 4c37e1b6-35a1-43bf-926a-6f30f2cdf585
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (27)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/education/classes/{id}/assignmentCategories` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentCategory, Get-MgBetaEducationClassAssignmentCategory |
| GET | `/education/classes/{id}/assignmentCategories/{id}` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentCategory, Get-MgBetaEducationClassAssignmentCategory |
| GET | `/education/classes/{id}/assignmentCategories/delta` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentCategoryDelta, Get-MgBetaEducationClassAssignmentCategoryDelta |
| GET | `/education/classes/{id}/assignmentDefaults` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentDefault, Get-MgBetaEducationClassAssignmentDefault |
| GET | `/education/classes/{id}/assignments` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignment, Get-MgBetaEducationClassAssignment |
| GET | `/education/classes/{id}/assignments/{id}` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignment, Get-MgBetaEducationClassAssignment |
| GET | `/education/classes/{id}/assignments/{id}/categories` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) |  |
| GET | `/education/classes/{id}/assignments/{id}/categories/delta` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) |  |
| GET | `/education/classes/{id}/assignments/{id}/resources` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentResource, Get-MgBetaEducationClassAssignmentResource |
| GET | `/education/classes/{id}/assignments/{id}/resources/{id}` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentResource, Get-MgBetaEducationClassAssignmentResource |
| GET | `/education/classes/{id}/assignments/{id}/resources/{id}/dependentResources` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentResourceDependentResource, Get-MgBetaEducationClassAssignmentResourceDependentResource |
| GET | `/education/classes/{id}/assignments/{id}/rubric` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentRubric, Get-MgBetaEducationClassAssignmentRubric |
| GET | `/education/classes/{id}/assignments/{id}/submissions` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgBetaEducationClassAssignmentSubmission, Get-MgEducationClassAssignmentSubmission |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentSubmission, Get-MgBetaEducationClassAssignmentSubmission |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/outcomes` | v1.0, beta | Application | Application |  | Get-MgEducationClassAssignmentSubmissionOutcome, Get-MgBetaEducationClassAssignmentSubmissionOutcome |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/resources` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentSubmissionResource, Get-MgBetaEducationClassAssignmentSubmissionResource |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/resources/{id}` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentSubmissionResource, Get-MgBetaEducationClassAssignmentSubmissionResource |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/resources/{id}/dependentResources` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentSubmissionResourceDependentResource, Get-MgBetaEducationClassAssignmentSubmissionResourceDependentResource |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/submittedResources` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentSubmissionSubmittedResource, Get-MgBetaEducationClassAssignmentSubmissionSubmittedResource |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/submittedResources/{id}` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentSubmissionSubmittedResource, Get-MgBetaEducationClassAssignmentSubmissionSubmittedResource |
| GET | `/education/classes/{id}/assignments/{id}/submissions/{id}/submittedresources/{id}/dependentresources` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentSubmissionSubmittedResourceDependentResource, Get-MgBetaEducationClassAssignmentSubmissionSubmittedResourceDependentResource |
| GET | `/education/classes/{id}/assignments/delta` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentDelta, Get-MgBetaEducationClassAssignmentDelta |
| GET | `/education/classes/{id}/assignmentSettings` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationClassAssignmentSetting, Get-MgBetaEducationClassAssignmentSetting |
| GET | `/education/classes/{id}/getRecentlyModifiedSubmissions` | v1.0, beta | Application | Application |  | Get-MgEducationClassRecentlyModifiedSubmission, Get-MgBetaEducationClassRecentlyModifiedSubmission |
| GET | `/education/classes/{id}/members/{id}/assignments/delta` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) |  |
| GET | `/education/me/assignments` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationMeAssignment, Get-MgBetaEducationMeAssignment |
| GET | `/education/users/{id}/assignments` | v1.0, beta | Application |  | EduAssignments.ReadBasic.All (Application) | Get-MgEducationUserAssignment, Get-MgBetaEducationUserAssignment |

## Data it exposes

- [educationAssignment](https://learn.microsoft.com/graph/api/resources/educationassignment?view=graph-rest-1.0)
- [educationAssignmentDefaults](https://learn.microsoft.com/graph/api/resources/educationassignmentdefaults?view=graph-rest-1.0)
- [educationAssignmentResource](https://learn.microsoft.com/graph/api/resources/educationassignmentresource?view=graph-rest-1.0)
- [educationAssignmentSettings](https://learn.microsoft.com/graph/api/resources/educationassignmentsettings?view=graph-rest-1.0)
- [educationCategory](https://learn.microsoft.com/graph/api/resources/educationcategory?view=graph-rest-1.0)
- [educationClass](https://learn.microsoft.com/graph/api/resources/educationclass?view=graph-rest-1.0)
- [educationFeedbackResourceOutcome](https://learn.microsoft.com/graph/api/resources/educationfeedbackresourceoutcome?view=graph-rest-1.0)
- [educationOutcome](https://learn.microsoft.com/graph/api/resources/educationoutcome?view=graph-rest-1.0)
- [educationPointsOutcome](https://learn.microsoft.com/graph/api/resources/educationpointsoutcome?view=graph-rest-1.0)
- [educationResource](https://learn.microsoft.com/graph/api/resources/educationresource?view=graph-rest-1.0)
- [educationRubric](https://learn.microsoft.com/graph/api/resources/educationrubric?view=graph-rest-1.0)
- [educationRubricOutcome](https://learn.microsoft.com/graph/api/resources/educationrubricoutcome?view=graph-rest-1.0)
- [educationSpeakerProgressResource](https://learn.microsoft.com/graph/api/resources/educationspeakerprogressresource?view=graph-rest-1.0)
- [educationSubmission](https://learn.microsoft.com/graph/api/resources/educationsubmission?view=graph-rest-1.0)
- [educationSubmissionResource](https://learn.microsoft.com/graph/api/resources/educationsubmissionresource?view=graph-rest-1.0)
- [educationUser](https://learn.microsoft.com/graph/api/resources/educationuser?view=graph-rest-1.0)
