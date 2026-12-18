# ThreatHunting.Read.All

> Allows the app to run hunting queries and read hunting schema tables, saved hunting queries, and built-in and saved hunting functions, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ThreatHunting.Read.All.html
Data checked: 2026-12-18

## Permission types

### Application

- Display name: Run hunting queries and read schemas, shared queries, and functions
- Description: Allows the app to run hunting queries and read hunting schema tables, shared saved hunting queries, and built-in and shared saved hunting functions, without a signed-in user.
- ID: dd98c7f5-2d42-42d3-a0e4-633161547251
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Run hunting queries and read schemas, saved queries, and functions
- Description: Allows the app to run hunting queries and read hunting schema tables, saved hunting queries, and built-in and saved hunting functions, on behalf of the signed-in user.
- ID: b152eca8-ea73-4a48-8c98-1a6742673d99
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (11)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/getHuntingSchema` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityHuntingSchema |
| GET | `/security/gethuntingschema()` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/getHuntingSchemaTables` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/getHuntingSchemaTables(workspaceId={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityHuntingSchemaTable |
| GET | `/security/getrunhuntingquery` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/getRunHuntingQuery(query='{id}',timespan='{id}',workspaceId={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityRunHuntingQuery |
| GET | `/security/huntingSavedFunctions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/huntingSavedFunctions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/security/runHuntingQuery` | v1.0, beta | Application, Delegated | Application, Delegated |  | Start-MgSecurityHuntingQuery, Start-MgBetaSecurityHuntingQuery |
| GET | `/security/threathunting/queries` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/threathunting/queries/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [huntingQueryResults](https://learn.microsoft.com/graph/api/resources/security-huntingqueryresults?view=graph-rest-1.0)
- [huntingSavedFunction](https://learn.microsoft.com/graph/api/resources/security-huntingsavedfunction?view=graph-rest-1.0)
- [huntingSchemaResult](https://learn.microsoft.com/graph/api/resources/security-huntingschemaresult?view=graph-rest-1.0)
- [huntingSchemaTable](https://learn.microsoft.com/graph/api/resources/security-huntingschematable?view=graph-rest-1.0)
