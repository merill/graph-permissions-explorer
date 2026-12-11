# Notifications.ReadWrite.CreatedByApp

> Allows the app to deliver its notifications on behalf of signed-in users. Also allows the app to read, update, and delete the user's notification items for this app.

Source: https://graphpermissions.merill.net/permission/Notifications.ReadWrite.CreatedByApp.html
Last changed: 2026-12-05 (1 API added)
Data checked: 2026-12-11

## Permission types


### Delegated

- Display name: Deliver and manage user notifications for this app
- Description: Allows the app to deliver its notifications on behalf of signed-in users. Also allows the app to read, update, and delete the user's notification items for this app.
- ID: 89497502-6e42-46a2-8cb2-427fd3df970a
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/me/notifications/` | beta | Delegated | Delegated |  | New-MgBetaUserNotification |
| POST | `/users/{id}/notifications` | beta | Delegated | Delegated |  | New-MgBetaUserNotification |

## Data it exposes

- [projectrome-notification](https://learn.microsoft.com/graph/api/resources/projectrome-notification?view=graph-rest-1.0)
