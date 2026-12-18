# ResourcePolicyEvaluation.Read.All

> Allows the app to evaluate resource policies, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ResourcePolicyEvaluation.Read.All.html
Data checked: 2026-12-18

## Permission types

### Application

- Display name: Evaluate resource policies
- Description: Allows the app to evaluate resource policies, without a signed-in user.
- ID: 6642843d-a7e1-4fb6-9d68-9f7e75455c2b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Evaluate resource policies
- Description: Allows the app to evaluate resource policies, on behalf of the signed-in user.
- ID: 4df0af95-e674-4791-9c92-47278dacc30f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/admin/resourcePolicy/evaluateAssignedPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/admin/resourcePolicy/evaluatePolicy` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [enums](https://learn.microsoft.com/graph/api/resources/enums?view=graph-rest-1.0)
- [fetchResponse](https://learn.microsoft.com/graph/api/resources/fetchresponse?view=graph-rest-1.0)
- [json](https://learn.microsoft.com/graph/api/resources/json?view=graph-rest-1.0)
- [policiesEvaluationResult](https://learn.microsoft.com/graph/api/resources/policiesevaluationresult?view=graph-rest-1.0)
- [privilegedReadSetting](https://learn.microsoft.com/graph/api/resources/privilegedreadsetting?view=graph-rest-1.0)
- [resourcePolicyRoot](https://learn.microsoft.com/graph/api/resources/resourcepolicyroot?view=graph-rest-1.0)
