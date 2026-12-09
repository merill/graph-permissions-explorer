# IdentityNotifications.Read.All

> Allows the app to read identity notification settings, email templates, and prerequisites on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IdentityNotifications.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all identity notification settings and templates
- Description: Allows the app to read identity notification settings, email templates, and prerequisites without a signed-in user.
- ID: 52ced3dd-dbb6-41a0-9ce5-61a056be97b8
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read identity notification settings and templates
- Description: Allows the app to read identity notification settings, email templates, and prerequisites on behalf of the signed-in user.
- ID: 59cd3e28-aa9c-4f72-a734-1b592eb06853
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/identityAdminNotifications` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/identityAdminNotifications/emailTemplates` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/identityAdminNotifications/emailTemplates/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/identityAdminNotifications/emailTemplates/{id}/localizations` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/identityAdminNotifications/emailTemplates/{id}/localizations/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/admin/identityAdminNotifications/emailTemplates/{id}/preview` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/admin/identityAdminNotifications/getPrerequisites` | beta | Application, Delegated | Application, Delegated |  |  |
