# SpiffeTrustDomain.ReadWrite.All

> Allows the app to read and write your organization's SPIFFE trust domains and child resources on behalf of the user.

Source: https://graphpermissions.merill.net/permission/SpiffeTrustDomain.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write SPIFFE trust domains and child resources
- Description: Allows the app to read and write your organization's SPIFFE trust domains and child resources without a signed in user.
- ID: 17b78cfd-eeff-447d-8bab-2795af00055a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write SPIFFE trust domains and child resources
- Description: Allows the app to read and write your organization's SPIFFE trust domains and child resources on behalf of the user.
- ID: 8ba47079-8c47-4bfe-b2ce-13f28ef37247
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (55)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identity/spiffeTrustDomains` | beta | Application, Delegated |  | SpiffeTrustDomain.Read.All (Application) |  |
| POST | `/identity/spiffeTrustDomains` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/identity/spiffeTrustDomains` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}` | beta | Application, Delegated |  | SpiffeTrustDomain.Read.All (Application) |  |
| PATCH | `/identity/spiffeTrustDomains/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identity/spiffeTrustDomains/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/agents` | beta | Application, Delegated |  | SpiffeTrustDomain.Read.All (Application) |  |
| POST | `/identity/spiffeTrustDomains/{id}/agents` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/identity/spiffeTrustDomains/{id}/agents` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/agents/{id}` | beta | Application, Delegated |  | SpiffeTrustDomain.Read.All (Application) |  |
| PATCH | `/identity/spiffeTrustDomains/{id}/agents/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identity/spiffeTrustDomains/{id}/agents/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/agents/{id}/selectors` | beta | Application, Delegated |  | SpiffeTrustDomain.Read.All (Application) |  |
| GET | `/identity/spiffeTrustDomains/{id}/agents/{id}/workloads` | beta | Application, Delegated |  | SpiffeTrustDomain.Read.All (Application) |  |
| GET | `/identity/spiffeTrustDomains/{id}/federationRelationships` | beta | Application, Delegated |  | SpiffeTrustDomain.Read.All (Application) |  |
| POST | `/identity/spiffeTrustDomains/{id}/federationRelationships` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/federationRelationships/{id}` | beta | Application, Delegated |  | SpiffeTrustDomain.Read.All (Application) |  |
| DELETE | `/identity/spiffeTrustDomains/{id}/federationRelationships/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/localAuthorities` | beta | Application, Delegated |  | SpiffeTrustDomain.Read.All (Application) |  |
| POST | `/identity/spiffeTrustDomains/{id}/localAuthorities` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/identity/spiffeTrustDomains/{id}/localAuthorities` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/localAuthorities/{id}` | beta | Application, Delegated |  | SpiffeTrustDomain.Read.All (Application) |  |
| PATCH | `/identity/spiffeTrustDomains/{id}/localAuthorities/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identity/spiffeTrustDomains/{id}/localAuthorities/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/localAuthorities/{id}/attestationMethods` | beta | Application, Delegated |  | SpiffeTrustDomain.Read.All (Application) |  |
| POST | `/identity/spiffeTrustDomains/{id}/localAuthorities/{id}/attestationMethods` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/identity/spiffeTrustDomains/{id}/localAuthorities/{id}/attestationMethods` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/localAuthorities/{id}/attestationMethods/{id}` | beta | Application, Delegated |  | SpiffeTrustDomain.Read.All (Application) |  |
| PATCH | `/identity/spiffeTrustDomains/{id}/localAuthorities/{id}/attestationMethods/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identity/spiffeTrustDomains/{id}/localAuthorities/{id}/attestationMethods/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/rootRotations` | beta | Application, Delegated |  | SpiffeTrustDomain.Read.All (Application) |  |
| POST | `/identity/spiffeTrustDomains/{id}/rootRotations` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/rootRotations/{id}` | beta | Application, Delegated |  | SpiffeTrustDomain.Read.All (Application) |  |
| GET | `/identity/spiffeTrustDomains/{id}/workloadAuthorizationPolicies` | beta | Application, Delegated |  | SpiffeTrustDomain.Read.All (Application) |  |
| POST | `/identity/spiffeTrustDomains/{id}/workloadAuthorizationPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/identity/spiffeTrustDomains/{id}/workloadAuthorizationPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/workloadAuthorizationPolicies/{id}` | beta | Application, Delegated |  | SpiffeTrustDomain.Read.All (Application) |  |
| PATCH | `/identity/spiffeTrustDomains/{id}/workloadAuthorizationPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identity/spiffeTrustDomains/{id}/workloadAuthorizationPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/workloads` | beta | Application, Delegated |  | SpiffeTrustDomain.Read.All (Application) |  |
| POST | `/identity/spiffeTrustDomains/{id}/workloads` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/identity/spiffeTrustDomains/{id}/workloads` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/workloads/{id}` | beta | Application, Delegated |  | SpiffeTrustDomain.Read.All (Application) |  |
| PATCH | `/identity/spiffeTrustDomains/{id}/workloads/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identity/spiffeTrustDomains/{id}/workloads/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/workloads/{id}/agents` | beta | Application, Delegated |  | SpiffeTrustDomain.Read.All (Application) |  |
| POST | `/identity/spiffeTrustDomains/{id}/workloads/{id}/agents` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/identity/spiffeTrustDomains/{id}/workloads/{id}/agents` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/workloads/{id}/linkedIdentities` | beta | Application, Delegated |  | SpiffeTrustDomain.Read.All (Application) |  |
| POST | `/identity/spiffeTrustDomains/{id}/workloads/{id}/linkedIdentities` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/identity/spiffeTrustDomains/{id}/workloads/{id}/linkedIdentities` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/workloads/{id}/linkedIdentities/{id}` | beta | Application, Delegated |  | SpiffeTrustDomain.Read.All (Application) |  |
| PATCH | `/identity/spiffeTrustDomains/{id}/workloads/{id}/linkedIdentities/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identity/spiffeTrustDomains/{id}/workloads/{id}/linkedIdentities/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/workloads/{id}/selectors` | beta | Application, Delegated |  | SpiffeTrustDomain.Read.All (Application) |  |
