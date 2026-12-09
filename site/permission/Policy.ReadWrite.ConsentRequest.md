# Policy.ReadWrite.ConsentRequest

> Allows the app to read and write your organization's consent requests policy on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Policy.ReadWrite.ConsentRequest.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read and write your organization's consent request policy
- Description: Allows the app to read and write your organization's consent requests policy without a signed-in user.
- ID: 999f8c63-0a38-4f1b-91fd-ed1947bdd1a9
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write consent request policy
- Description: Allows the app to read and write your organization's consent requests policy on behalf of the signed-in user.
- ID: 4d135e65-66b8-41a8-9f8b-081452c91774
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/policies/adminConsentRequestPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyAdminConsentRequestPolicy, Get-MgBetaPolicyAdminConsentRequestPolicy |
| PUT | `/policies/adminConsentRequestPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [accessReviewReviewerScope](https://learn.microsoft.com/graph/api/resources/accessreviewreviewerscope?view=graph-rest-1.0)
- [adminConsentRequestPolicy](https://learn.microsoft.com/graph/api/resources/adminconsentrequestpolicy?view=graph-rest-1.0)
