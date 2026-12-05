# OrganizationalBranding.Read.All

> Allows the app to read the organizational branding information, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/OrganizationalBranding.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read organizational branding information
- Description: Allows the app to read the organizational branding information, without a signed-in user.
- ID: eb76ac34-0d62-4454-b97c-185e4250dc20
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read organizational branding information
- Description: Allows the app to read the organizational branding information, on behalf of the signed-in user.
- ID: 9082f138-6f02-4f3a-9f4d-5f3c2ce5c688
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/organization/{id}/branding` | v1.0, beta | Application, Delegated | Application | User.Read (Delegated) | Get-MgOrganizationBranding, Get-MgBetaOrganizationBranding |
| GET | `/organization/{id}/branding/localizations` | v1.0, beta | Application, Delegated | Application | User.Read (Delegated) | Get-MgOrganizationBrandingLocalization, Get-MgBetaOrganizationBrandingLocalization |
| GET | `/organization/{id}/branding/localizations/{id}` | v1.0, beta | Application, Delegated | Application | User.Read (Delegated) | Get-MgOrganizationBrandingLocalization, Get-MgBetaOrganizationBrandingLocalization |
| GET | `/organization/{id}/branding/localizations/{id}/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/organization/{id}/branding/themes` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaOrganizationBrandingTheme |
| GET | `/organization/{id}/branding/themes/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaOrganizationBrandingTheme |
| GET | `/organization/{id}/branding/themes/{id}/localizations` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaOrganizationBrandingThemeLocalization |
| GET | `/organization/{id}/branding/themes/{id}/localizations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaOrganizationBrandingThemeLocalization |
| GET | `/organization/{id}/branding/themes/{id}/localizations/{id}/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [organizationalBranding](https://learn.microsoft.com/graph/api/resources/organizationalbranding?view=graph-rest-1.0)
- [organizationalBrandingLocalization](https://learn.microsoft.com/graph/api/resources/organizationalbrandinglocalization?view=graph-rest-1.0)
- [organizationalBrandingTheme](https://learn.microsoft.com/graph/api/resources/organizationalbrandingtheme?view=graph-rest-1.0)
- [organizationalBrandingThemeLocalization](https://learn.microsoft.com/graph/api/resources/organizationalbrandingthemelocalization?view=graph-rest-1.0)
