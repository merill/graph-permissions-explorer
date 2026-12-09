# AppCatalog.ReadWrite.All

> Allows the app to create, read, update, and delete apps in the app catalogs.

Source: https://graphpermissions.merill.net/permission/AppCatalog.ReadWrite.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read and write to all app catalogs
- Description: Allows the app to create, read, update, and delete apps in the app catalogs without a signed-in user.
- ID: dc149144-f292-421e-b185-5953f2e98d7f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write to all app catalogs
- Description: Allows the app to create, read, update, and delete apps in the app catalogs.
- ID: 1ca167d5-1655-44a1-8adf-1414072e1ef9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (12)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/appCatalogs/teamsApps` | v1.0, beta | Application, Delegated |  | AppCatalog.Read.All (Application), AppCatalog.Submit (Delegated) | Get-MgAppCatalogTeamApp, Get-MgBetaAppCatalogTeamApp |
| POST | `/appCatalogs/teamsApps` | v1.0, beta | Delegated |  | AppCatalog.Submit (Delegated) | New-MgAppCatalogTeamApp, New-MgBetaAppCatalogTeamApp |
| DELETE | `/appCatalogs/teamsApps/{id}` | v1.0, beta | Delegated |  | AppCatalog.Submit (Delegated) | Remove-MgAppCatalogTeamApp, Remove-MgBetaAppCatalogTeamApp |
| POST | `/appCatalogs/teamsApps/{id}/appDefinitions` | v1.0, beta | Delegated |  | AppCatalog.Submit (Delegated) | New-MgAppCatalogTeamAppDefinition, New-MgBetaAppCatalogTeamAppDefinition |
| DELETE | `/appcatalogs/teamsapps/{id}/appdefinitions/{id}` | v1.0, beta | Delegated |  | AppCatalog.Submit (Delegated) | Remove-MgAppCatalogTeamAppDefinition, Remove-MgBetaAppCatalogTeamAppDefinition |
| GET | `/appCatalogs/teamsApps/{id}/appDefinitions/{id}/bot` | v1.0, beta | Application, Delegated |  | AppCatalog.Read.All (Application) | Get-MgAppCatalogTeamAppDefinitionBot, Get-MgBetaAppCatalogTeamAppDefinitionBot |
| GET | `/appCatalogs/teamsApps/{id}/appDefinitions/{id}/colorIcon` | beta | Application, Delegated |  | AppCatalog.Read.All (Application) | Get-MgBetaAppCatalogTeamAppDefinitionColorIcon |
| GET | `/appCatalogs/teamsApps/{id}/appDefinitions/{id}/colorIcon/hostedContent/` | beta | Application, Delegated |  | AppCatalog.Read.All (Application) | Get-MgBetaAppCatalogTeamAppDefinitionColorIconHostedContent |
| GET | `/appCatalogs/teamsApps/{id}/appDefinitions/{id}/colorIcon/hostedContent/$value` | beta | Application, Delegated |  | AppCatalog.Read.All (Application) |  |
| GET | `/appcatalogs/teamsapps/{id}/appdefinitions/{id}/outlineicon` | beta | Application, Delegated |  | AppCatalog.Read.All (Application) | Get-MgBetaAppCatalogTeamAppDefinitionOutlineIcon |
| GET | `/appCatalogs/teamsApps/{id}/appDefinitions/{id}/outlineIcon/hostedContent/` | beta | Application, Delegated |  | AppCatalog.Read.All (Application) | Get-MgBetaAppCatalogTeamAppDefinitionOutlineIconHostedContent |
| GET | `/appCatalogs/teamsApps/{id}/appDefinitions/{id}/outlineIcon/hostedContent/$value` | beta | Application, Delegated |  | AppCatalog.Read.All (Application) |  |

## Data it exposes

- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppDefinition](https://learn.microsoft.com/graph/api/resources/teamsappdefinition?view=graph-rest-1.0)
- [teamsAppIcon](https://learn.microsoft.com/graph/api/resources/teamsappicon?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
- [teamworkHostedContent](https://learn.microsoft.com/graph/api/resources/teamworkhostedcontent?view=graph-rest-1.0)
