# VirtualAppointment.ReadWrite.All

> Allows the application to read and write virtual appointments for all users, without a signed-in user. The app must also be authorized to access an individual user’s data by the online meetings application access policy.

Source: https://graphpermissions.merill.net/permission/VirtualAppointment.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read-write all virtual appointments for users, as authorized by online meetings app access policy
- Description: Allows the application to read and write virtual appointments for all users, without a signed-in user. The app must also be authorized to access an individual user’s data by the online meetings application access policy.
- ID: bf46a256-f47d-448f-ab78-f226fff08d40
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/users/{id}/onlinemeetings/{id}/getvirtualappointmentjoinweburl` | v1.0, beta | Application |  | VirtualAppointment.Read.All (Application) | Get-MgUserOnlineMeetingVirtualAppointmentJoinWebUrl, Get-MgBetaUserOnlineMeetingVirtualAppointmentJoinWebUrl |
