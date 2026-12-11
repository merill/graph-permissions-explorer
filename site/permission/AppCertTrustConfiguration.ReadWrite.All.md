# AppCertTrustConfiguration.ReadWrite.All

> Allows the app to create, read, update and delete the trusted certificate authority configuration which can be used to restrict application certificates based on their issuing authority, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AppCertTrustConfiguration.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write all trusted certificate authority configurations for applications
- Description: Allows the app to create, read, update and delete all trusted certificate authority configurations which can be used to restrict application certificates based on their issuing authority, without a signed-in user.
- ID: e508b0bc-7b1a-4b59-8646-d12066f4a72f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write the trusted certificate authority configuration for applications
- Description: Allows the app to create, read, update and delete the trusted certificate authority configuration which can be used to restrict application certificates based on their issuing authority, on behalf of the signed-in user.
- ID: 4bae2ed4-473e-4841-a493-9829cfd51d48
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/certificateAuthorities/certificateBasedApplicationConfigurations` | beta | Application, Delegated |  | AppCertTrustConfiguration.Read.All (Application) | Get-MgBetaDirectoryCertificateAuthorityCertificateBasedApplicationConfiguration |
| POST | `/directory/certificateAuthorities/certificateBasedApplicationConfigurations` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDirectoryCertificateAuthorityCertificateBasedApplicationConfiguration |
| GET | `/directory/certificateAuthorities/certificateBasedApplicationConfigurations/{id}` | beta | Application, Delegated |  | AppCertTrustConfiguration.Read.All (Application) | Get-MgBetaDirectoryCertificateAuthorityCertificateBasedApplicationConfiguration |
| PATCH | `/directory/certificateAuthorities/certificateBasedApplicationConfigurations/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDirectoryCertificateAuthorityCertificateBasedApplicationConfiguration |
| DELETE | `/directory/certificateAuthorities/certificateBasedApplicationConfigurations/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDirectoryCertificateAuthorityCertificateBasedApplicationConfiguration |
| GET | `/directory/certificateAuthorities/certificateBasedApplicationConfigurations/{id}/trustedCertificateAuthorities` | beta | Application, Delegated |  | AppCertTrustConfiguration.Read.All (Application) | Get-MgBetaDirectoryCertificateAuthorityCertificateBasedApplicationConfigurationTrustedCertificateAuthority |
| POST | `/directory/certificateAuthorities/certificateBasedApplicationConfigurations/{id}/trustedCertificateAuthorities` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDirectoryCertificateAuthorityCertificateBasedApplicationConfigurationTrustedCertificateAuthority |
| GET | `/directory/certificateAuthorities/certificateBasedApplicationConfigurations/{id}/trustedCertificateAuthorities/{id}` | beta | Application, Delegated |  | AppCertTrustConfiguration.Read.All (Application) | Get-MgBetaDirectoryCertificateAuthorityCertificateBasedApplicationConfigurationTrustedCertificateAuthority |
| PATCH | `/directory/certificateAuthorities/certificateBasedApplicationConfigurations/{id}/trustedCertificateAuthorities/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDirectoryCertificateAuthorityCertificateBasedApplicationConfigurationTrustedCertificateAuthority |
| DELETE | `/directory/certificateAuthorities/certificateBasedApplicationConfigurations/{id}/trustedCertificateAuthorities/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDirectoryCertificateAuthorityCertificateBasedApplicationConfigurationTrustedCertificateAuthority |

## Data it exposes

- [certificateAuthorityAsEntity](https://learn.microsoft.com/graph/api/resources/certificateauthorityasentity?view=graph-rest-1.0)
- [certificateBasedApplicationConfiguration](https://learn.microsoft.com/graph/api/resources/certificatebasedapplicationconfiguration?view=graph-rest-1.0)
