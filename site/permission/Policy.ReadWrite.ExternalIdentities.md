# Policy.ReadWrite.ExternalIdentities

> Allows the application to read and update the organization's external identities policy on behalf of the signed-in user.  For example, external identities policy controls if users invited to access resources in your organization via B2B collaboration or B2B direct connect are allowed to self-service leave.

Source: https://graphpermissions.merill.net/permission/Policy.ReadWrite.ExternalIdentities.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read and write your organization's external identities policy
- Description: Allows the application to read and update the organization's external identities policy without a signed-in user.  For example, external identities policy controls if users invited to access resources in your organization via B2B collaboration or B2B direct connect are allowed to self-service leave.
- ID: 03cc4f92-788e-4ede-b93f-199424d144a5
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write your organization's external identities policy
- Description: Allows the application to read and update the organization's external identities policy on behalf of the signed-in user.  For example, external identities policy controls if users invited to access resources in your organization via B2B collaboration or B2B direct connect are allowed to self-service leave.
- ID: b5219784-1215-45b5-b3f1-88fe1081f9c0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/policies/externalIdentitiesPolicy` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaPolicyExternalIdentityPolicy |
| PATCH | `/policies/externalIdentitiesPolicy` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaPolicyExternalIdentityPolicy |

## Data it exposes

- [externalIdentitiesPolicy](https://learn.microsoft.com/graph/api/resources/externalidentitiespolicy?view=graph-rest-1.0)
