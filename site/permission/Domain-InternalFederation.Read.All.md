# Domain-InternalFederation.Read.All

> Allows the app to read internal federation configuration for a domain.

Source: https://graphpermissions.merill.net/permission/Domain-InternalFederation.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read internal federation configuration for a domain.
- Description: Allows the app to read internal federation configuration for a domain.
- ID: c0e5a7b0-e8b7-40a7-b8e0-8249e6ea81d5
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read internal federation configuration for a domain.
- Description: Allows the app to read internal federation configuration for a domain.
- ID: 33203a2a-a761-40f0-8a7c-a7e74a9f8ac6
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/domains/{id}/federationConfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDomainFederationConfiguration, Get-MgBetaDomainFederationConfiguration |
| GET | `/domains/{id}/federationConfiguration/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDomainFederationConfiguration, Get-MgBetaDomainFederationConfiguration |

## Data it exposes

- [internalDomainFederation](https://learn.microsoft.com/graph/api/resources/internaldomainfederation?view=graph-rest-1.0)
