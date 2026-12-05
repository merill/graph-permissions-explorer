# VirtualAppointment.Read.All

> Allows the application to read virtual appointments for all users, without a signed-in user. The app must also be authorized to access an individual user’s data by the online meetings application access policy.

Source: https://graphpermissions.merill.net/permission/VirtualAppointment.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read all virtual appointments for users, as authorized by online meetings application access policy
- Description: Allows the application to read virtual appointments for all users, without a signed-in user. The app must also be authorized to access an individual user’s data by the online meetings application access policy.
- ID: d4f67ec2-59b5-4bdc-b4af-d78f6f9c1954
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/users/{id}/onlinemeetings/{id}/getvirtualappointmentjoinweburl` | v1.0, beta | Application | Application |  | Get-MgUserOnlineMeetingVirtualAppointmentJoinWebUrl, Get-MgBetaUserOnlineMeetingVirtualAppointmentJoinWebUrl |
| GET | `/users/{id}/onlinemeetings/{id}/virtualappointment` | v1.0, beta | Application | Application |  |  |
