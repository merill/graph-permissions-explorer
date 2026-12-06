# MutualTlsOauthConfiguration.Read.All

> Allows the app to read configuration used for OAuth 2.0 mutual-TLS client authentication, on behalf of the signed-in user. This includes reading trusted certificate authorities.

Source: https://graphpermissions.merill.net/permission/MutualTlsOauthConfiguration.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read all configurations used for mutual-TLS client authentication.
- Description: Allows the app to read configuration used for OAuth 2.0 mutual-TLS client authentication, without a signed-in user. This includes reading trusted certificate authorities.
- ID: 6daaff82-2880-496d-9d80-57e8e31195e2
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read all configurations used for mutual-TLS client authentication.
- Description: Allows the app to read configuration used for OAuth 2.0 mutual-TLS client authentication, on behalf of the signed-in user. This includes reading trusted certificate authorities.
- ID: 51ae584e-e736-4718-897b-10af70f8e3cc
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/certificateAuthorities/mutualTlsOauthConfigurations` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/directory/certificateAuthorities/mutualTlsOauthConfigurations` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectoryCertificateAuthorityMutualTlOauthConfiguration |
| GET | `/directory/certificateAuthorities/mutualTlsOauthConfigurations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectoryCertificateAuthorityMutualTlOauthConfiguration |

## Data it exposes

- [deviceTemplate](https://learn.microsoft.com/graph/api/resources/devicetemplate?view=graph-rest-1.0)
- [mutualTlsOauthConfiguration](https://learn.microsoft.com/graph/api/resources/mutualtlsoauthconfiguration?view=graph-rest-1.0)
