# VirtualAppointmentNotification.Send

> Allows an application to send notifications for virtual appointments for the signed-in user.

Source: https://graphpermissions.merill.net/permission/VirtualAppointmentNotification.Send.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Send notification regarding virtual appointments as any user
- Description: Allows the application to send notification regarding virtual appointments as any user, without a signed-in user. The app must also be authorized to access an individual user's data by the online meetings application access policy.
- ID: 97e45b36-1250-48e4-bd70-2df6dab7e94a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Send notification regarding virtual appointments for the signed-in user
- Description: Allows an application to send notifications for virtual appointments for the signed-in user.
- ID: 20d02fff-a0ef-49e7-a46e-019d4a6523b7
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/me/onlineMeetings/{id}/sendVirtualAppointmentReminderSms` | v1.0, beta | Delegated | Delegated |  | Send-MgUserOnlineMeetingVirtualAppointmentReminderSm, Send-MgBetaUserOnlineMeetingVirtualAppointmentReminderSm |
| POST | `/me/onlineMeetings/{id}/sendVirtualAppointmentSms` | v1.0, beta | Delegated | Delegated |  | Send-MgUserOnlineMeetingVirtualAppointmentSm, Send-MgBetaUserOnlineMeetingVirtualAppointmentSm |
| POST | `/users/{id}/onlineMeetings/{id}/sendVirtualAppointmentReminderSms` | v1.0, beta | Delegated | Delegated |  | Send-MgUserOnlineMeetingVirtualAppointmentReminderSm, Send-MgBetaUserOnlineMeetingVirtualAppointmentReminderSm |
| POST | `/users/{id}/onlineMeetings/{id}/sendVirtualAppointmentSms` | v1.0, beta | Delegated | Delegated |  | Send-MgUserOnlineMeetingVirtualAppointmentSm, Send-MgBetaUserOnlineMeetingVirtualAppointmentSm |

## Data it exposes

- [attendeeNotificationInfo](https://learn.microsoft.com/graph/api/resources/attendeenotificationinfo?view=graph-rest-1.0)
- [remindbeforetimeinminutestype](https://learn.microsoft.com/graph/api/resources/remindbeforetimeinminutestype?view=graph-rest-1.0)
- [virtualappointmentmessagetype](https://learn.microsoft.com/graph/api/resources/virtualappointmentmessagetype?view=graph-rest-1.0)
