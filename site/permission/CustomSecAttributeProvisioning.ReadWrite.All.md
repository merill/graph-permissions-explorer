# CustomSecAttributeProvisioning.ReadWrite.All

> Allows the app to read and edit the provisioning configuration of all active custom security attributes on behalf of a signed in user.

Source: https://graphpermissions.merill.net/permission/CustomSecAttributeProvisioning.ReadWrite.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read and edit the provisioning configuration of all active custom security attributes
- Description: Allows the app to read and edit the provisioning configuration of all active custom security attributes without a signed-in user.
- ID: 1db69e9c-8d0a-498d-a5df-11fd0b68ceab
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and edit the provisioning configuration of all active custom security attributes
- Description: Allows the app to read and edit the provisioning configuration of all active custom security attributes on behalf of a signed in user.
- ID: 1140d9e4-6776-433e-a9e4-b9831adbb2e0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/applications/{id}/synchronization/templates/{id}/schema` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Synchronization.Read.All (Delegated) | Get-MgApplicationSynchronizationTemplateSchema, Get-MgBetaApplicationSynchronizationTemplateSchema |
| PUT | `/applications/{id}/synchronization/templates/{id}/schema` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Synchronization.ReadWrite.All (Delegated) |  |
| DELETE | `/applications/{id}/synchronization/templates/{id}/schema` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Synchronization.ReadWrite.All (Delegated) | Remove-MgApplicationSynchronizationTemplateSchema, Remove-MgBetaApplicationSynchronizationTemplateSchema |
| GET | `/servicePrincipals/{id}/synchronization/jobs/{id}/schema` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Synchronization.Read.All (Delegated) | Get-MgServicePrincipalSynchronizationJobSchema, Get-MgBetaServicePrincipalSynchronizationJobSchema |
| PUT | `/servicePrincipals/{id}/synchronization/jobs/{id}/schema` | v1.0, beta | Application, Delegated | Application | Synchronization.ReadWrite.All (Delegated) |  |
| DELETE | `/servicePrincipals/{id}/synchronization/jobs/{id}/schema` | v1.0, beta | Application, Delegated | Application | Synchronization.ReadWrite.All (Delegated) | Remove-MgServicePrincipalSynchronizationJobSchema, Remove-MgBetaServicePrincipalSynchronizationJobSchema |
| GET | `/servicePrincipals/{id}/synchronization/templates/{id}/schema` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Synchronization.Read.All (Delegated) | Get-MgServicePrincipalSynchronizationTemplateSchema, Get-MgBetaServicePrincipalSynchronizationTemplateSchema |

## Data it exposes

- [synchronizationSchema](https://learn.microsoft.com/graph/api/resources/synchronization-synchronizationschema?view=graph-rest-1.0)
