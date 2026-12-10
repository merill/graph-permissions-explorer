# Policy.ReadWrite.AccessReview

> Allows the app to read and write your organization's directory access review default policy on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Policy.ReadWrite.AccessReview.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write your organization's directory access review default policy
- Description: Allows the app to read and write your organization's directory access review default policy without a signed-in user.
- ID: 77c863fd-06c0-47ce-a7eb-49773e89d319
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write your organization's directory access review default policy
- Description: Allows the app to read and write your organization's directory access review default policy on behalf of the signed-in user.
- ID: 4f5bc9c8-ea54-4772-973a-9ca119cb0409
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/accessReviews/policy` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityGovernanceAccessReviewPolicy |
| PATCH | `/identityGovernance/accessReviews/policy` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaIdentityGovernanceAccessReviewPolicy |
| GET | `/policies/accessReviewPolicy` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaPolicyAccessReviewPolicy |
| PATCH | `/policies/accessReviewPolicy` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaPolicyAccessReviewPolicy |

## Data it exposes

- [accessReviewPolicy](https://learn.microsoft.com/graph/api/resources/accessreviewpolicy?view=graph-rest-1.0)
