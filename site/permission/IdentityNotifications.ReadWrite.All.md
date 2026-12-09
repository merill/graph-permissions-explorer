# IdentityNotifications.ReadWrite.All

> Allows the app to read and write identity notification settings, customize email templates, and send test emails on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IdentityNotifications.ReadWrite.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read and write all identity notification settings and templates
- Description: Allows the app to read and write identity notification settings, customize email templates, and send test emails without a signed-in user.
- ID: d9fe7b9f-cb27-4289-9cb4-54debd9d3c25
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write identity notification settings and templates
- Description: Allows the app to read and write identity notification settings, customize email templates, and send test emails on behalf of the signed-in user.
- ID: c9c9fdea-4ecc-4d82-a2ea-3feff3489275
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (14)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/identityAdminNotifications` | beta | Application, Delegated |  | IdentityNotifications.Read.All (Application) |  |
| PATCH | `/admin/identityAdminNotifications` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/identityAdminNotifications/emailTemplates` | beta | Application, Delegated |  | IdentityNotifications.Read.All (Application) |  |
| GET | `/admin/identityAdminNotifications/emailTemplates/{id}` | beta | Application, Delegated |  | IdentityNotifications.Read.All (Application) |  |
| PATCH | `/admin/identityAdminNotifications/emailTemplates/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/identityAdminNotifications/emailTemplates/{id}/localizations` | beta | Application, Delegated |  | IdentityNotifications.Read.All (Application) |  |
| GET | `/admin/identityAdminNotifications/emailTemplates/{id}/localizations/{id}` | beta | Application, Delegated |  | IdentityNotifications.Read.All (Application) |  |
| PUT | `/admin/identityAdminNotifications/emailTemplates/{id}/localizations/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/admin/identityAdminNotifications/emailTemplates/{id}/localizations/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/admin/identityAdminNotifications/emailTemplates/{id}/preview` | beta | Application, Delegated |  | IdentityNotifications.Read.All (Application) |  |
| POST | `/admin/identityAdminNotifications/emailTemplates/{id}/resetToDefault` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/admin/identityAdminNotifications/emailTemplates/{id}/sendTest` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/admin/identityAdminNotifications/getPrerequisites` | beta | Application, Delegated |  | IdentityNotifications.Read.All (Application) |  |
| POST | `/admin/identityAdminNotifications/sendTestEmail` | beta | Application, Delegated | Application, Delegated |  |  |
