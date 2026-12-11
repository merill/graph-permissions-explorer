# Domain-InternalFederation.ReadWrite.All

> Allows the app to create, read, update and delete internal federation configuration for a domain.

Source: https://graphpermissions.merill.net/permission/Domain-InternalFederation.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Create, read, update and delete internal federation configuration for a domain.
- Description: Allows the app to create, read, update and delete internal federation configuration for a domain.
- ID: 64d40371-8d58-4270-bc8a-b4a66de36b9a
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Create, read, update and delete internal federation configuration for a domain.
- Description: Allows the app to create, read, update and delete internal federation configuration for a domain.
- ID: 857bd3ea-490e-4284-88a7-a7de1893b6ee
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/domains/{id}/federationConfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDomainFederationConfiguration, Get-MgBetaDomainFederationConfiguration |
| POST | `/domains/{id}/federationConfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDomainFederationConfiguration, New-MgBetaDomainFederationConfiguration |
| GET | `/domains/{id}/federationConfiguration/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDomainFederationConfiguration, Get-MgBetaDomainFederationConfiguration |
| PATCH | `/domains/{id}/federationConfiguration/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDomainFederationConfiguration, Update-MgBetaDomainFederationConfiguration |
| DELETE | `/domains/{id}/federationConfiguration/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDomainFederationConfiguration, Remove-MgBetaDomainFederationConfiguration |

## Data it exposes

- [internalDomainFederation](https://learn.microsoft.com/graph/api/resources/internaldomainfederation?view=graph-rest-1.0)
- [samlOrWsFedProvider](https://learn.microsoft.com/graph/api/resources/samlorwsfedprovider?view=graph-rest-1.0)
- [signingCertificateUpdateStatus](https://learn.microsoft.com/graph/api/resources/signingcertificateupdatestatus?view=graph-rest-1.0)
