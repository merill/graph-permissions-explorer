# AppCertTrustConfiguration.Read.All

> Allows the app to read the trusted certificate authority configuration which can be used to restrict application certificates based on their issuing authority, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AppCertTrustConfiguration.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read all trusted certificate authority configurations for applications
- Description: Allows the app to read all trusted certificate authority configurations which can be used to restrict application certificates based on their issuing authority, without a signed-in user.
- ID: f0d7f93b-6fce-4221-a197-ace5848da396
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read the trusted certificate authority configuration for applications
- Description: Allows the app to read the trusted certificate authority configuration which can be used to restrict application certificates based on their issuing authority, on behalf of the signed-in user.
- ID: af281d3a-030d-4122-886e-146fb30a0413
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/certificateAuthorities/certificateBasedApplicationConfigurations` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectoryCertificateAuthorityCertificateBasedApplicationConfiguration |
| GET | `/directory/certificateAuthorities/certificateBasedApplicationConfigurations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectoryCertificateAuthorityCertificateBasedApplicationConfiguration |
| GET | `/directory/certificateAuthorities/certificateBasedApplicationConfigurations/{id}/trustedCertificateAuthorities` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectoryCertificateAuthorityCertificateBasedApplicationConfigurationTrustedCertificateAuthority |
| GET | `/directory/certificateAuthorities/certificateBasedApplicationConfigurations/{id}/trustedCertificateAuthorities/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectoryCertificateAuthorityCertificateBasedApplicationConfigurationTrustedCertificateAuthority |

## Data it exposes

- [certificateAuthorityAsEntity](https://learn.microsoft.com/graph/api/resources/certificateauthorityasentity?view=graph-rest-1.0)
- [certificateBasedApplicationConfiguration](https://learn.microsoft.com/graph/api/resources/certificatebasedapplicationconfiguration?view=graph-rest-1.0)
