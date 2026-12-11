# APIConnectors.ReadWrite.All

> Allows the app to read, create and manage the API connectors used in user authentication flows, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/APIConnectors.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write API connectors for authentication flows
- Description: Allows the app to read, create and manage the API connectors used in user authentication flows, without a signed-in user.
- ID: 1dfe531a-24a6-4f1b-80f4-7a0dc5a0a171
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write API connectors for authentication flows
- Description: Allows the app to read, create and manage the API connectors used in user authentication flows, on behalf of the signed-in user.
- ID: c67b52c5-7c69-48b6-9d48-7b3af3ded914
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/identity/apiConnectors` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityApiConnector, New-MgBetaIdentityApiConnector |
| GET | `/identity/apiConnectors/` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityApiConnector, Get-MgBetaIdentityApiConnector |
| GET | `/identity/apiConnectors/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityApiConnector, Get-MgBetaIdentityApiConnector |
| PATCH | `/identity/apiConnectors/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgIdentityApiConnector, Update-MgBetaIdentityApiConnector |
| DELETE | `/identity/apiConnectors/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgIdentityApiConnector, Remove-MgBetaIdentityApiConnector |
| POST | `/identity/apiconnectors/{id}/uploadClientCertificate` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgUploadIdentityApiConnectorClientCertificate, Invoke-MgBetaUploadIdentityApiConnectorClientCertificate |

## Data it exposes

- [apiAuthenticationConfigurationBase](https://learn.microsoft.com/graph/api/resources/apiauthenticationconfigurationbase?view=graph-rest-1.0)
- [basicAuthentication](https://learn.microsoft.com/graph/api/resources/basicauthentication?view=graph-rest-1.0)
- [clientCertificateAuthentication](https://learn.microsoft.com/graph/api/resources/clientcertificateauthentication?view=graph-rest-1.0)
- [identityApiConnector](https://learn.microsoft.com/graph/api/resources/identityapiconnector?view=graph-rest-1.0)
- [pkcs12Certificate](https://learn.microsoft.com/graph/api/resources/pkcs12certificate?view=graph-rest-1.0)
