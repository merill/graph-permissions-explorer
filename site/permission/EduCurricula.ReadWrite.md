# EduCurricula.ReadWrite

> Allows the app to read and write user's modules and resources on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/EduCurricula.ReadWrite.html
Data checked: 2026-12-09

## Permission types


### Delegated

- Display name: Read and write the user's class modules and resources
- Description: Allows the app to read and write user's modules and resources on behalf of the signed-in user.
- ID: 4793c53b-df34-44fd-8d26-d15c517732f5
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (14)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/education/classes/{id}/modules` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassModule, Get-MgBetaEducationClassModule |
| POST | `/education/classes/{id}/modules` | v1.0, beta | Delegated | Delegated |  | New-MgEducationClassModule, New-MgBetaEducationClassModule |
| GET | `/education/classes/{id}/modules/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassModule, Get-MgBetaEducationClassModule |
| PATCH | `/education/classes/{id}/modules/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgEducationClassModule, Update-MgBetaEducationClassModule |
| DELETE | `/education/classes/{id}/modules/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgEducationClassModule, Remove-MgBetaEducationClassModule |
| POST | `/education/classes/{id}/modules/{id}/pin` | v1.0, beta | Delegated | Delegated |  | Invoke-MgPinEducationClassModule, Invoke-MgBetaPinEducationClassModule |
| POST | `/education/classes/{id}/modules/{id}/publish` | v1.0, beta | Delegated | Delegated |  | Publish-MgEducationClassModule, Publish-MgBetaEducationClassModule |
| GET | `/education/classes/{id}/modules/{id}/resources` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassModuleResource, Get-MgBetaEducationClassModuleResource |
| POST | `/education/classes/{id}/modules/{id}/resources` | v1.0, beta | Delegated | Delegated |  | New-MgEducationClassModuleResource, New-MgBetaEducationClassModuleResource |
| GET | `/education/classes/{id}/modules/{id}/resources/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassModuleResource, Get-MgBetaEducationClassModuleResource |
| PATCH | `/education/classes/{id}/modules/{id}/resources/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgEducationClassModuleResource, Update-MgBetaEducationClassModuleResource |
| DELETE | `/education/classes/{id}/modules/{id}/resources/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgEducationClassModuleResource, Remove-MgBetaEducationClassModuleResource |
| POST | `/education/classes/{id}/modules/{id}/setUpResourcesFolder` | v1.0, beta | Delegated | Delegated |  | Set-MgEducationClassModuleUpResourceFolder, Set-MgBetaEducationClassModuleUpResourceFolder |
| POST | `/education/classes/{id}/modules/{id}/unpin` | v1.0, beta | Delegated | Delegated |  | Invoke-MgUnpinEducationClassModule, Invoke-MgBetaUnpinEducationClassModule |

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
