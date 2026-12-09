# CustomSecAttributeProvisioning.Read.All

> Allows the app to read the provisioning configuration of all active custom security attributes on behalf of a signed in user.

Source: https://graphpermissions.merill.net/permission/CustomSecAttributeProvisioning.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read the provisioning configuration of all active custom security attributes
- Description: Allows the app to read the provisioning configuration of all active custom security attributes without a signed-in user.
- ID: 9fd1f8bf-a443-4df6-bc2a-5d00c5ec7828
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read the provisioning configuration of all active custom security attributes
- Description: Allows the app to read the provisioning configuration of all active custom security attributes on behalf of a signed in user.
- ID: 9ddd870d-077c-49e7-b3e3-6b3012a8a880
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/applications/{id}/synchronization/templates/{id}/schema` | v1.0, beta | Application, Delegated | Application | Synchronization.Read.All (Delegated) | Get-MgApplicationSynchronizationTemplateSchema, Get-MgBetaApplicationSynchronizationTemplateSchema |
| GET | `/servicePrincipals/{id}/synchronization/jobs/{id}/schema` | v1.0, beta | Application, Delegated | Application | Synchronization.Read.All (Delegated) | Get-MgServicePrincipalSynchronizationJobSchema, Get-MgBetaServicePrincipalSynchronizationJobSchema |
| GET | `/servicePrincipals/{id}/synchronization/templates/{id}/schema` | v1.0, beta | Application, Delegated | Application | Synchronization.Read.All (Delegated) | Get-MgServicePrincipalSynchronizationTemplateSchema, Get-MgBetaServicePrincipalSynchronizationTemplateSchema |

## Data it exposes

- [synchronizationSchema](https://learn.microsoft.com/graph/api/resources/synchronization-synchronizationschema?view=graph-rest-1.0)
