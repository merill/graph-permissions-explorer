# EduCurricula.ReadWrite.All

> Allows the app to read and write all modules and resources, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/EduCurricula.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write all class modules and resources
- Description: Allows the app to read and write all modules and resources, without a signed-in user.
- ID: 6a0c2318-d59d-4c7d-bf2e-5f3902dc2593
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (14)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/education/classes/{id}/modules` | v1.0, beta | Application | Application |  | Get-MgEducationClassModule, Get-MgBetaEducationClassModule |
| POST | `/education/classes/{id}/modules` | v1.0, beta | Application | Application |  | New-MgEducationClassModule, New-MgBetaEducationClassModule |
| GET | `/education/classes/{id}/modules/{id}` | v1.0, beta | Application | Application |  | Get-MgEducationClassModule, Get-MgBetaEducationClassModule |
| PATCH | `/education/classes/{id}/modules/{id}` | v1.0, beta | Application | Application |  | Update-MgEducationClassModule, Update-MgBetaEducationClassModule |
| DELETE | `/education/classes/{id}/modules/{id}` | v1.0, beta | Application | Application |  | Remove-MgEducationClassModule, Remove-MgBetaEducationClassModule |
| POST | `/education/classes/{id}/modules/{id}/pin` | v1.0, beta | Application | Application |  | Invoke-MgPinEducationClassModule, Invoke-MgBetaPinEducationClassModule |
| POST | `/education/classes/{id}/modules/{id}/publish` | v1.0, beta | Application | Application |  | Publish-MgEducationClassModule, Publish-MgBetaEducationClassModule |
| GET | `/education/classes/{id}/modules/{id}/resources` | v1.0, beta | Application | Application |  | Get-MgEducationClassModuleResource, Get-MgBetaEducationClassModuleResource |
| POST | `/education/classes/{id}/modules/{id}/resources` | v1.0, beta | Application | Application |  | New-MgEducationClassModuleResource, New-MgBetaEducationClassModuleResource |
| GET | `/education/classes/{id}/modules/{id}/resources/{id}` | v1.0, beta | Application | Application |  | Get-MgEducationClassModuleResource, Get-MgBetaEducationClassModuleResource |
| PATCH | `/education/classes/{id}/modules/{id}/resources/{id}` | v1.0, beta | Application | Application |  | Update-MgEducationClassModuleResource, Update-MgBetaEducationClassModuleResource |
| DELETE | `/education/classes/{id}/modules/{id}/resources/{id}` | v1.0, beta | Application | Application |  | Remove-MgEducationClassModuleResource, Remove-MgBetaEducationClassModuleResource |
| POST | `/education/classes/{id}/modules/{id}/setUpResourcesFolder` | v1.0, beta | Application | Application |  | Set-MgEducationClassModuleUpResourceFolder, Set-MgBetaEducationClassModuleUpResourceFolder |
| POST | `/education/classes/{id}/modules/{id}/unpin` | v1.0, beta | Application | Application |  | Invoke-MgUnpinEducationClassModule, Invoke-MgBetaUnpinEducationClassModule |

## Data it exposes

- [educationChannelResource](https://learn.microsoft.com/graph/api/resources/educationchannelresource?view=graph-rest-1.0)
- [educationClass](https://learn.microsoft.com/graph/api/resources/educationclass?view=graph-rest-1.0)
- [educationExcelResource](https://learn.microsoft.com/graph/api/resources/educationexcelresource?view=graph-rest-1.0)
- [educationExternalResource](https://learn.microsoft.com/graph/api/resources/educationexternalresource?view=graph-rest-1.0)
- [educationFileResource](https://learn.microsoft.com/graph/api/resources/educationfileresource?view=graph-rest-1.0)
- [educationLinkedAssignmentResource](https://learn.microsoft.com/graph/api/resources/educationlinkedassignmentresource?view=graph-rest-1.0)
- [educationLinkResource](https://learn.microsoft.com/graph/api/resources/educationlinkresource?view=graph-rest-1.0)
- [educationMediaResource](https://learn.microsoft.com/graph/api/resources/educationmediaresource?view=graph-rest-1.0)
- [educationModule](https://learn.microsoft.com/graph/api/resources/educationmodule?view=graph-rest-1.0)
- [educationModuleResource](https://learn.microsoft.com/graph/api/resources/educationmoduleresource?view=graph-rest-1.0)
- [educationPowerPointResource](https://learn.microsoft.com/graph/api/resources/educationpowerpointresource?view=graph-rest-1.0)
- [educationWordResource](https://learn.microsoft.com/graph/api/resources/educationwordresource?view=graph-rest-1.0)
