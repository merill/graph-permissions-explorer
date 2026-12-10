# Synchronization.Read.All

> Allows the app to read Azure AD synchronization information, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Synchronization.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all Azure AD synchronization data.
- Description: Allows the application to read Azure AD synchronization information, without a signed-in user.
- ID: 5ba43d2f-fa88-4db2-bd1c-a67c5f0fb1ce
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all Azure AD synchronization data
- Description: Allows the app to read Azure AD synchronization information, on behalf of the signed-in user.
- ID: 7aa02aeb-824f-4fbe-a3f7-611f751f5b55
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (13)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/applications/{id}/synchronization/templates` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Get-MgBetaApplicationSynchronizationTemplate |
| GET | `/applications/{id}/synchronization/templates/{id}` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Get-MgBetaApplicationSynchronizationTemplate |
| GET | `/applications/{id}/synchronization/templates/{id}/schema` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Get-MgApplicationSynchronizationTemplateSchema, Get-MgBetaApplicationSynchronizationTemplateSchema |
| GET | `/servicePrincipals/{id}/synchronization/jobs/` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Get-MgServicePrincipalSynchronizationJob, Get-MgBetaServicePrincipalSynchronizationJob |
| GET | `/servicePrincipals/{id}/synchronization/jobs/{id}/` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Get-MgServicePrincipalSynchronizationJob, Get-MgBetaServicePrincipalSynchronizationJob |
| GET | `/servicePrincipals/{id}/synchronization/jobs/{id}/schema` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Get-MgServicePrincipalSynchronizationJobSchema, Get-MgBetaServicePrincipalSynchronizationJobSchema |
| GET | `/servicePrincipals/{id}/synchronization/templates` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Get-MgBetaServicePrincipalSynchronizationTemplate |
| GET | `/servicePrincipals/{id}/synchronization/templates/{id}` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Get-MgBetaServicePrincipalSynchronizationTemplate |
| GET | `/servicePrincipals/{id}/synchronization/templates/{id}/schema` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Get-MgServicePrincipalSynchronizationTemplateSchema, Get-MgBetaServicePrincipalSynchronizationTemplateSchema |
| GET | `applications/{id}/synchronization/templates` | v1.0 | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `applications/{id}/synchronization/templates/{id}` | v1.0 | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `servicePrincipals/{id}/synchronization/templates` | v1.0 | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `servicePrincipals/{id}/synchronization/templates/{id}` | v1.0 | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |

## Data it exposes

- [synchronizationJob](https://learn.microsoft.com/graph/api/resources/synchronization-synchronizationjob?view=graph-rest-1.0)
- [synchronizationSchema](https://learn.microsoft.com/graph/api/resources/synchronization-synchronizationschema?view=graph-rest-1.0)
- [synchronizationTemplate](https://learn.microsoft.com/graph/api/resources/synchronization-synchronizationtemplate?view=graph-rest-1.0)
