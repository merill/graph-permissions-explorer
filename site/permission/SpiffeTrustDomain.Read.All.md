# SpiffeTrustDomain.Read.All

> Allows the app to read your organization's SPIFFE trust domains and child resources on behalf of the user.

Source: https://graphpermissions.merill.net/permission/SpiffeTrustDomain.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read SPIFFE trust domains and child resources
- Description: Allows the app to read your organization's SPIFFE trust domains and child resources without a signed in user.
- ID: dcdfc277-41fd-4d68-ad0c-c3057235bd8e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read SPIFFE trust domains and child resources
- Description: Allows the app to read your organization's SPIFFE trust domains and child resources on behalf of the user.
- ID: 9b4aa4b1-aaf3-41b7-b743-698b27e77ff6
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (22)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identity/spiffeTrustDomains` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/agents` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/agents/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/agents/{id}/selectors` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/agents/{id}/workloads` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/federationRelationships` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/federationRelationships/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/localAuthorities` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/localAuthorities/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/localAuthorities/{id}/attestationMethods` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/localAuthorities/{id}/attestationMethods/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/rootRotations` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/rootRotations/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/workloadAuthorizationPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/workloadAuthorizationPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/workloads` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/workloads/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/workloads/{id}/agents` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/workloads/{id}/linkedIdentities` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/workloads/{id}/linkedIdentities/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/spiffeTrustDomains/{id}/workloads/{id}/selectors` | beta | Application, Delegated | Application, Delegated |  |  |
