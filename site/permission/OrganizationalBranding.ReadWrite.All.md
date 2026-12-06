# OrganizationalBranding.ReadWrite.All

> Allows the app to read and write the organizational branding information, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/OrganizationalBranding.ReadWrite.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read and write organizational branding information
- Description: Allows the app to read and write the organizational branding information, without a signed-in user.
- ID: d2ebfbc1-a5f8-424b-83a6-56ab5927a73c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write organizational branding information
- Description: Allows the app to read and write the organizational branding information, on behalf of the signed-in user.
- ID: 15ce63de-b141-4c9a-a9a5-241bf27c6aaf
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (20)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/organization/{id}/branding` | v1.0, beta | Application, Delegated |  | OrganizationalBranding.Read.All (Application), User.Read (Delegated) | Get-MgOrganizationBranding, Get-MgBetaOrganizationBranding |
| PATCH | `/organization/{id}/branding` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgOrganizationBranding, Update-MgBetaOrganizationBranding |
| DELETE | `/organization/{id}/branding` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgOrganizationBranding, Remove-MgBetaOrganizationBranding |
| GET | `/organization/{id}/branding/localizations` | v1.0, beta | Application, Delegated |  | OrganizationalBranding.Read.All (Application), User.Read (Delegated) | Get-MgOrganizationBrandingLocalization, Get-MgBetaOrganizationBrandingLocalization |
| POST | `/organization/{id}/branding/localizations` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgOrganizationBrandingLocalization, New-MgBetaOrganizationBrandingLocalization |
| GET | `/organization/{id}/branding/localizations/{id}` | v1.0, beta | Application, Delegated |  | OrganizationalBranding.Read.All (Application), User.Read (Delegated) | Get-MgOrganizationBrandingLocalization, Get-MgBetaOrganizationBrandingLocalization |
| PATCH | `/organization/{id}/branding/localizations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgOrganizationBrandingLocalization, Update-MgBetaOrganizationBrandingLocalization |
| DELETE | `/organization/{id}/branding/localizations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgOrganizationBrandingLocalization, Remove-MgBetaOrganizationBrandingLocalization |
| GET | `/organization/{id}/branding/localizations/{id}/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PUT | `/organization/{id}/branding/localizations/{id}/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/organization/{id}/branding/themes` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaOrganizationBrandingTheme |
| GET | `/organization/{id}/branding/themes/{id}` | beta | Application, Delegated |  | OrganizationalBranding.Read.All (Application) | Get-MgBetaOrganizationBrandingTheme |
| PATCH | `/organization/{id}/branding/themes/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaOrganizationBrandingTheme |
| DELETE | `/organization/{id}/branding/themes/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaOrganizationBrandingTheme |
| POST | `/organization/{id}/branding/themes/{id}/localizations` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaOrganizationBrandingThemeLocalization |
| GET | `/organization/{id}/branding/themes/{id}/localizations/{id}` | beta | Application, Delegated |  | OrganizationalBranding.Read.All (Application) | Get-MgBetaOrganizationBrandingThemeLocalization |
| PATCH | `/organization/{id}/branding/themes/{id}/localizations/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaOrganizationBrandingThemeLocalization |
| DELETE | `/organization/{id}/branding/themes/{id}/localizations/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaOrganizationBrandingThemeLocalization |
| GET | `/organization/{id}/branding/themes/{id}/localizations/{id}/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PUT | `/organization/{id}/branding/themes/{id}/localizations/{id}/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [contentCustomization](https://learn.microsoft.com/graph/api/resources/contentcustomization?view=graph-rest-1.0)
- [loginPageBrandingVisualElement](https://learn.microsoft.com/graph/api/resources/loginpagebrandingvisualelement?view=graph-rest-1.0)
- [organizationalBranding](https://learn.microsoft.com/graph/api/resources/organizationalbranding?view=graph-rest-1.0)
- [organizationalBrandingLocalization](https://learn.microsoft.com/graph/api/resources/organizationalbrandinglocalization?view=graph-rest-1.0)
- [organizationalBrandingTheme](https://learn.microsoft.com/graph/api/resources/organizationalbrandingtheme?view=graph-rest-1.0)
- [organizationalBrandingThemeLocalization](https://learn.microsoft.com/graph/api/resources/organizationalbrandingthemelocalization?view=graph-rest-1.0)
