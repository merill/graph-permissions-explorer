# ThreatHunting.ReadWrite.All

> Allows the app to run hunting queries, read, create, update, and delete the signed-in user's private and the organization's shared Defender saved hunting queries, and read and write hunting functions, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ThreatHunting.ReadWrite.All.html
Last changed: 2026-12-16 (5 APIs added)
Data checked: 2026-12-19

## Permission types

### Application

- Display name: Run hunting queries and manage shared saved queries and functions
- Description: Allows the app to run hunting queries, read, create, update, and delete the organization's shared Defender saved hunting queries, and read and write shared hunting functions, without a signed-in user.
- ID: 6e251752-0d87-4158-b87b-b60e768fa657
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Run queries and manage saved queries and functions
- Description: Allows the app to run hunting queries, read, create, update, and delete the signed-in user's private and the organization's shared Defender saved hunting queries, and read and write hunting functions, on behalf of the signed-in user.
- ID: a2e55068-32fd-4091-a37c-120338337abd
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (17)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/getHuntingSchemaTables` | beta | Application, Delegated |  | ThreatHunting.Read.All (Application) |  |
| GET | `/security/getHuntingSchemaTables(workspaceId={id})` | beta | Application, Delegated |  | ThreatHunting.Read.All (Application) | Get-MgBetaSecurityHuntingSchemaTable |
| GET | `/security/getrunhuntingquery` | beta | Application, Delegated |  | ThreatHunting.Read.All (Application) |  |
| PATCH | `/security/huntingsavedfunctions` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/security/huntingsavedfunctions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/huntingSavedFunctions` | beta | Application, Delegated |  | ThreatHunting.Read.All (Application) |  |
| POST | `/security/huntingSavedFunctions` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/security/huntingsavedfunctions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/huntingSavedFunctions/{id}` | beta | Application, Delegated |  | ThreatHunting.Read.All (Application) |  |
| PATCH | `/security/huntingSavedFunctions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/security/huntingSavedFunctions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/security/runHuntingQuery` | v1.0, beta | Application, Delegated |  | ThreatHunting.Read.All (Application) | Start-MgSecurityHuntingQuery, Start-MgBetaSecurityHuntingQuery |
| GET | `/security/threathunting/queries` | beta | Application, Delegated |  | ThreatHunting.Read.All (Application) |  |
| POST | `/security/threathunting/queries` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/threathunting/queries/{id}` | beta | Application, Delegated |  | ThreatHunting.Read.All (Application) |  |
| PATCH | `/security/threathunting/queries/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/security/threathunting/queries/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [huntingQueryResults](https://learn.microsoft.com/graph/api/resources/security-huntingqueryresults?view=graph-rest-1.0)
- [huntingSavedFunction](https://learn.microsoft.com/graph/api/resources/security-huntingsavedfunction?view=graph-rest-1.0)
- [huntingSchemaFunctionParameter](https://learn.microsoft.com/graph/api/resources/security-huntingschemafunctionparameter?view=graph-rest-1.0)
- [huntingSchemaResult](https://learn.microsoft.com/graph/api/resources/security-huntingschemaresult?view=graph-rest-1.0)
- [huntingSchemaTable](https://learn.microsoft.com/graph/api/resources/security-huntingschematable?view=graph-rest-1.0)
