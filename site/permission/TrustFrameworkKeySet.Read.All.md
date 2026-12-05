# TrustFrameworkKeySet.Read.All

> Allows the app to read trust framework key set properties on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TrustFrameworkKeySet.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read trust framework key sets
- Description: Allows the app to read trust framework key set properties without a signed-in user.
- ID: fff194f1-7dce-4428-8301-1badb5518201
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read trust framework key sets
- Description: Allows the app to read trust framework key set properties on behalf of the signed-in user.
- ID: 7ad34336-f5b1-44ce-8682-31d7dfcd9ab9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/trustFramework/keySets` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTrustFrameworkKeySet |
| GET | `/trustFramework/keySets/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTrustFrameworkKeySet |
| GET | `/trustFramework/keySets/{id}/getActiveKey` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTrustFrameworkKeySetActiveKey |

## Data it exposes

- [trustFrameworkKey](https://learn.microsoft.com/graph/api/resources/trustframeworkkey?view=graph-rest-1.0)
- [trustFrameworkKeySet](https://learn.microsoft.com/graph/api/resources/trustframeworkkeyset?view=graph-rest-1.0)
